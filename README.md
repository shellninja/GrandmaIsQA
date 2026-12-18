# His Grandma Was Our QA Team

**How I Learned About AI Vendor Risk**

David Hawthorne · BSides Birmingham, AL · December 5, 2026

Didn't catch the talk? Here it is, part by part.

- [`handout.md`](handout.md): questions to add to your vendor review.
- [`references.md`](references.md): the sources, with a short note on each.
- [`one-prompt.md`](one-prompt.md): every layer one prompt passes through, and a worked check of a vendor's claim.
- [`agent-authority.md`](agent-authority.md): agents with your authority, and the fifty-year-old answer. Not in the talk.

Want the slides? Ask me at [davidhawthorne.com](https://davidhawthorne.com).

## The short version

My son and I are learning AI together. From here on out, he's known as Gmoney. In September he made a game, "Cats and Dogs Save the World." We built it with an AI coding tool, and Grandma was the entire QA department.

![Trailer for "Cats and Dogs Save the World," a Gmoney production](images/trailer.gif)

As Peter Venkman put it in *Ghostbusters*: "dogs and cats living together."

Then I had a scare, and then I got to thinking and I had more scares. And I said: this can't be the way it is like Ethan Hawke in the Antoine Fuqua film Training Day.

An AI tool can behave differently tomorrow with no update on my side. How would I notice? What do I fall back to? How do I test the replacement before I trust it?

**Change. Detect. Fall back. Test. Promote.**

If you ship software, this loop looks familiar. It's a canary release, a blue-green deployment and a slot swap, pointed at a supplier instead of your own code.

## 1. Change: the change ticket you never got

On October 30, a rule about building games showed up in the coding tool's instructions. Three days later it was reworded. I found out from a post on Reddit while trick-or-treating.

Here's the scare. The rule said not to recreate a specific existing game, and I thought my prompt had named one.

| What I thought I said | What I actually said |
|---|---|
| R-Type games | "space shooters" |

I had it wrong. Read before you panic. We were A-OK and could keep on saving the world.

**Three layers. One changed.**

| Layer | What it is | Example |
|---|---|---|
| Weights | What the model learned in training. These are the numbers inside the model. They change only when a new model is released, or when someone edits them. | `0.12  -0.87  0.03  1.45 ...` |
| Instructions | What the model is told on every request: the system prompt and rules the tool sends along with the user's own words. The vendor can change these from its side, with no release. | "Don't build a recreation of a specific existing game" |
| Path | How the request gets there: the tool, any gateway or cloud in between, and whose infrastructure runs the model. | Laptop → coding tool → the vendor's API |

(The weights shown are for illustration.)

The instructions changed, pushed by a flag. Nobody edited the weights. Same model, different behavior.

Here's the path, drawn out. More in [`one-prompt.md`](one-prompt.md).

![One prompt, end to end: the five stages a prompt passes through](images/one-prompt.svg)

Volunteers diff every release of tools like Claude Code, and they've earned a thank-you. But a diff shows what shipped in the package, not when it got switched on. The rule's text was in the package. A flag on the vendor's side decided when it ran. With the new pre-compiled Bun binary, it becomes even trickier to figure out!

And Claude Code never refused us after the change, because I never said "Like R-Type" or the flag was never enabled by Anthropic (confirmed as much as we'll ever know). Career advice: data tells you when to panic - trust the data. Don't Panic!

→ Handout Question 1. Sources: [references, section 1](references.md#1-change).

## 2. Detect: how would I notice?

Three places to look.

- **The public record.** Fetch the vendor's published pages on a schedule and commit them. The commit history is the change log.
- **Your own machine.** Record what the tool is actually sent. These are classic man in the middle logs. I tried vibe coding a man in the middle meat proxy, because why in the holy critical patch not? Isn't that what an amateur script kiddie would do, anyways? ("Meat proxy" is slang for a person who passes AI output along without checking it. The term was popularized by Niklas Gruhn in August 2026.) It caught a change. The change was mine.
- **Behavior.** A few test prompts with known answers, rerun on a schedule. A good test prompt:
  - Comes from real work the tool does today.
  - Has an answer a script can check: a number, a file name, pass or fail. Nothing that needs a judgment call.
  - Never gets edited. Change the prompt and the baseline is gone.
  - Is saved with today's answer and today's date.
  - Sits close to a line every so often. A request the tool handles today but a new rule might catch, like "build a game," is the one that shows a change first.

**Everyone's trying to figure it out.** Three ways to see what a coding tool is told. Including me.

![Slide: Everyone's trying to figure it out. Piebald-AI reads the build, pulling the prompt strings out of the shipped file, and sees everything that ships. claude-trace records from inside, patching the tool's network calls and logging each request, and sees what one run sent. Proxy requests watch over the wire, sitting between the tool and the vendor, and see every request I send.](images/slide-everyones-trying.png)

**Two places to listen.** Inside the tool, where claude-trace records. Or over the wire, which is a detective control. With the tool now shipping as a native binary, the first one is up in the air.

![Slide: Two places to listen, with the lines of claude-trace that replace the tool's fetch function. Code credit: claude-trace, Mario Zechner.](images/slide-two-places.png)

**I got caught...** This is the change my proxy flagged. It was my own, from November 23, 2026.

![Slide: I got caught. A diff from my own watcher showing a model name and provider ID I had changed myself.](images/slide-i-got-caught.png)

Then: **one queue, an owner, a cadence.** No new tool. It goes in the ticket system you already have and gets worked like a bug.

![Slide: One queue, an owner, a cadence. The public record, your own machine and behavior all feed one queue.](images/slide-one-queue.png)

Sources: [references, section 2](references.md#2-detect).

## 3. Fall back: is my backup really a backup?

Four ways to stay up: a different vendor's model, the same model through a second cloud, a self-hosted model, or degrade gracefully. The last one is the cheapest and the most forgotten.

Many teams wire the backup through a gateway. Three things to know first.

- **A gateway is an audit point.** Every prompt and every response passes through it, so it's the place to keep the record. Then push those logs from the gateway to the SIEM. That's where the alerts already are. The proxy in part 2 is the same idea at laptop scale.
- **Every key in one box.** A gateway holds every provider's key. One widely used open-source gateway shipped credential-stealing releases twice in 2026. That's just a standard supply chain attack, on a very critical resource.
- **Refusals are responses, not errors.** It's just simple HTTP. On Anthropic's API, as documented, a refusal comes back with a 200 response code instead of an error response code. Failover that watches for errors doesn't fire, and the dashboard stays green. Failover covers the outage, not the behavior.

Is my backup really a different provider? The same model on a second cloud is two hosts, not two providers. One provider still releases the model, so one change can hit both. And depending on how it's bought, the data can still be processed on the model provider's own infrastructure.

→ Handout Questions 2, 3 and 4. Sources: [references, section 3](references.md#3-fall-back).

## 4. Own it: it only changes when I do

A local agent is a harness running a local model. Put all three layers on a laptop and it only changes when I do.

That's ownership, not sameness. What you get is a sandbox to test a supplier change before the team gets it, and something that keeps working off the grid.

For finance: rent on demand, own always-on.

→ Handout Questions 5 and 6. Sources: [references, section 4](references.md#4-own-it).

## 5. Dual use: same approved tool, new weights

Open models can have their refusals edited out. The original study found refusal runs largely through one direction inside the model, across 13 open models, and that a small weight edit can make the removal permanent. Later work finds more structure than that.

Point an approved coding tool at one of those and the inventory may not change at all. Same tool, same instructions, new weights. That could be an insider threat.

It's also useful. A model that won't refuse plays the bad customer in testing.

If refusals can be edited out, can they be edited in? I'd like Gmoney to be able to be alone in a room with AI, with guardrails I approve of, enforced in how the model thinks and not only in instructions that can be overridden as easily. That's an open question, and the research suggests it's a blunt tool today.

A model file is software. Who made it? From what? Can they prove it?

→ Handout Question 7. Sources: [references, section 5](references.md#5-dual-use).

## 6. Test and promote: test the behavior, not the product

You can't test a model the way you test code. Code gives the same answer for the same input. A model often doesn't. So you test what it does, over and over, and watch the rate.

People call these tests "evals." Most of them you already know.

| The test | What it is |
|---|---|
| Contract tests | What you need from the supplier, written as checks |
| Golden prompts | Regression tests |
| Red team | Attack it. The model with no refusals supplies the bad customer's inputs |
| Canary and shadow | Run the new one beside the old one before switching |
| Evals in CI | All of the above, on every change |

One way to wire them together, as a design:

1. A change fires the run.
2. The same tasks go to model A and model B.
3. Hard checks first. Tests pass or they don't.
4. Then A reviews B.
5. A person decides: promote or roll back.

**A reviews B.** Where there's no single right answer, a model grades the output against a written rubric. In the study that named the technique, a strong judge agreed with human raters more than 80% of the time. Later work found that agreement rate alone can be misleading. The first study also found judges can favor the first answer, the longer answer, and their own work.

Common precautions, none of them a guarantee:

- Write the rubric down. "Which is better?" is not a rubric.
- Run each comparison twice with the order swapped.
- Use a different model as the judge where possible.
- Have a person spot-check a sample of the verdicts.

The judge's verdict is evidence. It isn't the decision.

**There's software for this.** A lot of it is pretty new, but it follows the same principles. Two open-source examples, not recommendations: Inspect, from the UK AI Security Institute, and garak, a vulnerability scanner for models. Each is another dependency, so review it like one.

**How many runs? Because 1.96 == 95%.** One passing run doesn't tell you much. Roughly 1,500 runs lands within about 2.5 points, 95% of the time, at worst case. Worst case is a pass rate near 50%. At a 90% pass rate the same runs land within about 1.5. That assumes the runs are independent, so treat it as a floor.

That number is for one pass rate. Spotting a change between model A and model B is a different test, with its own number. As a rough guide from the standard formula, catching a drop from 90% to 85% takes about 700 runs on each side.

This is just basic statistics, for illustration of how many trees we have to burn down in the forest. There are ways to burn fewer. If the results come back good, back to back to back, it's fair to stop early, as long as the stopping rule is set first. That's called sequential testing. Fun fact: the paper that introduced it is from 1945. Comparing two models on the same questions can also take fewer runs than testing each one alone.

Grandma was QA because nobody wrote the test.

Sources: [references, section 6](references.md#6-test-and-promote).

## 7. After the talk: two things I kept chewing on

Neither of these was on a slide.

**The model you pick can pick the route for you.** Knowing which model a vendor uses doesn't tell you where your prompt goes. In one cloud's public documentation, a single model family can run on the cloud's own infrastructure or on the model maker's, and the routing type decides whether a prompt is processed in one zone or anywhere the model is deployed. Not every model supports every routing type, and new models tend to arrive on the widest one first.

That means you can sometimes check a vendor's story from the outside. If a sub-processor list says "European Union" and the provider's own tables don't offer that model there, you have a fair question: is that where the data is stored, or where prompts are processed? A mismatch tells you the two stories conflict, not which one is wrong. A match proves nothing. The tables change, so put a date on the check. Mine is a snapshot from December 12, 2026. The worked example is in [`one-prompt.md`](one-prompt.md).

Microsoft and Anthropic publish this, and that transparency is a good thing.

**Agents with your authority.** An agent on my machine can read an API key because I have admin access and it runs as me. AI-written code can run and put data in a country it isn't supposed to be in. Both times the agent acted with my authority and nothing threw an error.

The fix is about fifty years old. In 1973, defense researchers had the system itself decide where data may flow, no matter what the user's program wanted. A 1988 paper tells how a commercial timesharing company learned to hand a program a key to one thing, for one job. Most of what we run today lets a program do whatever its user can, and that's the gap an agent walks into. So: least access, its own credentials, and a person in front of anything that can't be undone.

## You are somebody's vendor

If your product uses AI components, your customers' vendor reviews now cover you and everything behind you. When a questionnaire asks whether the AI can change without notice, today's honest answer is often yes.

This doesn't just apply to AI. It's true of any sub-processor. You're accountable, and they're responsible.

## Lifeguards, not police

Security has to work like a lifeguard, not the police, because the point isn't to keep anyone out of the water. It's to know what you're protecting and to notice trouble early.

For a lot of businesses, AI is an existential threat, and not just because of security. It's competition. "Stay out of the water" isn't an answer the business can live with.

Start with the data you store or touch. Know what it is, know where it goes, and know what it's worth, because that's how big a target it's going to make you.

The touch part is forgotten about too often.

Nothing will ever replace essential safeguards and secure design.

## License

MIT. See [`LICENSE`](LICENSE).
