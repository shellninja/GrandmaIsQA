# His Grandma Was Our QA Team

## A vendor review built for AI

BSides Birmingham 2026 · [davidhawthorne.com](https://davidhawthorne.com)
Repository: [github.com/shellninja/GrandmaIsQA](https://github.com/shellninja/GrandmaIsQA)

Questions to add to the vendor review you already run. Security here works like a lifeguard, not the police. The point isn't to keep anyone out of the water. It's to know what you're protecting and to notice trouble early.

Every question has three levels:

- **In plain words** says what the question is about. No background needed.
- **Start here** is something anyone can ask or do in their first week on the job.
- **Go deeper** is for the people who run the review.

You don't have to reach the deep end to be useful. A good "start here" question, asked out loud, finds real problems.

## Part 1: Seven questions about the vendor

### 1. What can change without a release, and how would I notice?

**In plain words:** Ordinary software changes when you install an update. An AI tool can behave differently tomorrow with no update on your side, because most of it runs on the vendor's computers.

**Start here:** Ask, "If this tool acted differently tomorrow, who here would notice, and how?" If nobody has an answer, that is your first finding.

**Go deeper:**

- An AI tool has three layers: the weights (what it learned), the instructions (what it's told) and the path (how the request reaches it). Each can change without a new version number.
- Ask the vendor which layers it can change server-side, and whether it publishes a changelog for each.
- Then watch for yourself. Track the vendor's public pages (terms, sub-processors, pricing, model retirements) with scheduled snapshots in a repo or a page-change monitor. Record or hash what your tool actually sends. Run a small canary test against behavior: a fixed request with a known good answer, repeated on a schedule.
- Route all three signals to one queue, with an owner and a cadence, in the ticket system you already use. A change nobody is assigned to notice is a change nobody notices.

### 2. Where does my data really go, and does anyone train on it?

**In plain words:** Whatever you type or paste into an AI tool leaves your company. It can pass through several other companies (called sub-processors), sit in storage for a while, and in some cases be used to train future models.

**Start here:** Before you paste something in, ask, "Would I email this to someone outside the company?" Then open the tool's settings and terms and look for two words: "training" and "retention."

**Go deeper:**

Get these in writing:

- [ ] Sub-processors
- [ ] Region
- [ ] Retention
- [ ] Training

If the vendor says "we use a cloud provider for our API calls," keep going. Which model? What is the routing configuration? Hosted on whose cloud? Then verify it.

Knowing the model's name doesn't tell you the route. The same model can sit behind one service name on different clouds, and the routing type decides whether a prompt is processed in one region, in one zone, or anywhere the provider runs it. Ask which hosting option and which routing type the vendor uses.

Then check the answer against the provider's public documentation. If a sub-processor list gives a location and the provider doesn't offer that model there, ask whether the location means where data is stored or where prompts are processed. A mismatch is a question for the vendor, not a verdict. The provider's tables change, so put a date on your check.

A DPA tells you where your data goes and who touches it, not what's going to happen. (A DPA is a data processing agreement: the contract that covers how a vendor handles your data.)

### 3. Is my backup really a different vendor?

**In plain words:** If the AI tool goes down, what do you use instead? Many "backups" are the same AI model sold through a different company, so one problem can take out both.

**Start here:** Ask, "If this tool were gone for a day, what would we do?" Doing the work by hand is a legitimate answer, as long as someone has tried it.

**Go deeper:**

- A backup can be the same model through a second cloud, a different vendor's model, a model you host, or graceful degradation: queue the work, fall back to a smaller model, or run without the AI feature.
- The same model on a second cloud is two hosts, not two providers.
- A gateway that routes between providers holds every provider's key and sees every prompt. It is a supplier in its own right. Review it like one.
- Ask whether the fallback has been tested, not just configured.
- Ask whether you actually have quota on the backup: for that model, in that region, at the volume you would send it. (Quota is the amount of use a provider has agreed to give you.) A fallback with no capacity behind it isn't a fallback.

### 4. What could it refuse, or quietly do differently?

**In plain words:** An AI tool can decline a request, or answer it differently than it did last week, and still report success. Nothing looks broken.

**Start here:** Save a handful of real requests the tool handles well today, with its answers. Run them again every so often and compare.

**Go deeper:**

- A refusal can arrive as a successful response, not an error. When it does, failover doesn't fire, and the dashboard stays green. Check how your vendor reports one.
- Failover covers outages. It doesn't cover behavior.
- Ask how a refusal or a behavior change would surface in your monitoring, and whether the AI feature has a circuit breaker (automated) or a kill switch (a manual cutover).

### 5. If the vendor changes the deal, what do I still own?

**In plain words:** The vendor can raise the price, rewrite the terms or change the product. What would you still have afterward?

**Start here:** Ask, "What is our plan if this doubles in price or shuts off?" and "Can we get our data and settings back out?"

**Go deeper:**

- If the vendor changes price, terms or behavior tomorrow, whatever still works is your real fallback. Know what it costs to maintain.
- Owning hardware is a one-time capital cost; renting is an ongoing operating cost. Rent what you need on demand, and own what runs all the time.
- The goal of owning is control, not parity with the hosted model. A DR (disaster recovery) site doesn't have to match production. It just has to keep you running in a degraded state.

### 6. Can I pin the model version, and for how long?

**In plain words:** AI vendors retire old model versions on a schedule. When yours is retired, requests to it can simply stop working, and whatever you move to may behave differently. "Pinning" means staying on one exact version.

**Start here:** Find out exactly which model version you use today, and write it down with the date. Then find the vendor's retirement schedule for it.

**Go deeper:**

- A hosted model retires on the vendor's schedule. A model you host yourself is the only version you can pin for as long as you choose.
- Write it into the contract: change notice, a deprecation notice period and exit terms.

### 7. Where did this model file come from?

**In plain words:** A model you download and run yourself is a file from the internet, like any other software download. It can be altered, and it can be mislabeled.

**Start here:** Ask, "Who published this file, and how do we know it's the one they published?"

**Go deeper:**

- A model file is software in your supply chain. Know the publisher and the base model.
- Pin the hash, not the tag. The hash is the file's fingerprint; the tag is a label. Tags can be moved. Hashes can't.
- Prefer file formats that can't execute code, and read the chat template: the text bundled with the model that shapes every conversation.
- Ask whether the publisher signs its models. A signature lets you check that the files are the ones the publisher released and that nothing was altered since. The open standard for this is OpenSSF Model Signing. Find out whether your download tool checks the signature or whether that is a step you run yourself.
- A signature tells you who published the file. It doesn't tell you how the model behaves. You still test it.
- A model's refusals can be removed from the weights (the research term is abliteration). A file that looks like the approved model may not behave like it.

## Part 2: Five questions about your own use

The seven above are about the vendor. These five are about what you do with the tool once it's in the building.

### A. What is this tool allowed to do on its own?

**In plain words:** Some AI tools only write text. Others can send email, change files, run code or spend money. The more a tool can do without a person approving it, the more one mistake costs.

**Start here:** List what the tool can touch. Then ask, "What is the worst thing it could do by accident?"

**Go deeper:**

- Give the tool the least access that gets the job done, and its own credentials, not a person's.
- Require a person's approval for anything that can't be undone.
- Keep a log of what the tool did, separate from what it says it did.
- Walk through two cases with your team. An agent running as an administrator reads an API key and uses it somewhere nobody approved. Code that an AI wrote runs, and now there is data in a country it isn't supposed to be in. In both, the tool acted with a person's authority and nothing reported an error. More in [`agent-authority.md`](agent-authority.md).

### B. What happens when it reads something written by a stranger?

**In plain words:** An AI tool can't reliably tell content from instructions. A web page, an email or a document can contain text the tool obeys as if you had typed it. This is called prompt injection.

**Start here:** Ask, "Does this tool read anything from outside the company: web pages, inbound email, uploaded files?"

**Go deeper:**

- Treat everything the tool reads as untrusted input, the same way you treat a form field.
- Keep a tool that reads outside content away from sensitive data and from actions with consequences, or put a person between them.
- Filters lower the risk. They don't remove it. Design for the case where one gets through.
- Test it yourself: plant an instruction in a document and see what the tool does.

### C. What happens when it's wrong?

**In plain words:** AI tools produce wrong answers that sound confident. That isn't a defect waiting for a fix. It comes with how they work.

**Start here:** Ask, "Who checks the output before it matters?" and "How would we find out it was wrong?"

**Go deeper:**

- Decide which outputs need a person's review by what a wrong answer would cost.
- Treat AI output like the work of a new junior developer: useful, and reviewed.
- Validate output before another system acts on it.
- Keep a record of corrections, so you can see whether the error rate moves.

### D. Who owns the outcome?

**In plain words:** When an AI tool's mistake reaches a customer, the tool isn't accountable. A person or a team is.

**Start here:** Ask, "Who decided we would use this tool, and who do I tell if it does something strange?"

**Go deeper:**

- Every AI tool has a named owner.
- Strange AI behavior gets reported through the incident process you already have, not a new one.
- Draft the customer notice before you need it.

### E. Do we know what AI we're actually using?

**In plain words:** AI enters a company through more doors than purchasing: free accounts, browser extensions, and new features that vendors turn on inside tools you already own.

**Start here:** Ask your team which AI tools they used this week. Ask without blame. You want a true list, and people stop answering honestly the moment the question sounds like an accusation.

**Go deeper:**

- Keep an inventory: the tool, its owner, what data it sees and what it can do.
- A vendor's name on an invoice isn't an inventory. For AI inside the tools you buy, record the model, the version and where it's hosted. If the vendor can't tell you, record that.
- Check the vendors you already have for newly added AI features. Each one reopens Question 2.
- Offer an approved option. A ban with no alternative gives you a list you can't see.

## Test the behavior you depend on

**In plain words:** Decide what the tool must keep doing for you, write that down as a test, and re-run it whenever something changes.

- Write a test for the behavior you depend on, and run it every time the supplier changes something.
- Test the behavior, not the product.
- Hard checks with a right answer come first. A person makes the promote-or-roll-back decision. This is acceptance testing for a supplier change.

---

I'm not bringing out a spreadsheet. You're welcome. Your risk team can turn this into a heat map.
