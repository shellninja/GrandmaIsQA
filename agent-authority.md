# Agents with your authority

Part of [His Grandma Was Our QA Team](README.md). This wasn't in the talk. It came up afterward, and it's here because the idea turns out to be older than most of the people worrying about it.

## Two things that worry me

- An agent on my machine reads an API key. It can, because I have admin access and it runs as me. Then it plugs that key into something else.
- AI writes some code. The code runs on my machine or in the cloud, and now there's data in a country it isn't supposed to be in.

Same shape both times. The agent acted with my authority, and nothing threw an error.

My first thought was that the government must have solved this a long time ago. That's about half right.

## The half that's right: 1973

In 1973, D. Elliott Bell and Leonard La Padula, working at MITRE on a project the US Air Force started, wrote down rules for computers that hold classified data. One of them works like this: a program that has high-level data open asks to open a lower-level file for writing, and the request is denied. It's usually called "no write-down."

The rule itself isn't the interesting part. Who enforces it is. The system does. It denies the request, so information can't flow from high to low. It doesn't watch every transfer and hope to catch a bad one.

Most of what we run doesn't work that way. A program can do whatever its user can do. That's the gap an agent walks into.

## The other half: 1988, and it isn't a defense story

Norm Hardy's paper "The Confused Deputy" tells a story from Tymshare, a commercial timesharing company. A compiler had permission to write in its own directory so it could save usage statistics. The billing file lived in that directory too. A user asked for debugging output and gave the billing file's name. The system saw that the compiler was allowed to write there, and the billing data was overwritten.

Hardy's diagnosis was that the compiler "serves two masters and carries some authority from each," with no way to keep the two apart. His fix was capabilities: a key that names one thing and grants access to that one thing, handed over for the job at hand. He argued access lists don't solve it.

Here's how I map that onto agents, and the mapping is mine, not Hardy's. An agent that can do everything I can do isn't a confused deputy yet. That's just too much authority sitting around. It becomes a confused deputy when something it reads, like a web page, an email or a file, steers it into using my authority for somebody else.

## It isn't solved, and people are working on it

The old ideas are being rebuilt for agents now.

- **CaMeL** (Debenedetti and co-authors, 2025) wraps the model in a layer that tracks where each piece of data came from and who may read it, and checks that before any tool runs. On the AgentDojo benchmark it completed 77% of tasks with provable security, against 84% for an undefended system. That gap is the price of the control, measured.
- **Fides** (Microsoft Research) is a planner that tracks confidentiality and integrity labels and enforces security policies deterministically, evaluated on the same benchmark.

Both say out loud that they borrow from decades-old security work. Neither claims to be finished.

## What the 1973 model doesn't cover

Fair criticism, so nobody thinks I'm selling a silver bullet. These come from Bell's own look back at the model in 2005.

- The rule is about information leaking downward. Bell says integrity and sabotage weren't taken up until the last modeling report.
- "Trusted subjects" are exempt from the rule. They had to be, because parts of the system, like the scheduler, need to read and write across levels. Somebody still has to decide who's trusted.
- The authors were told to leave out changing a file's classification while the system runs.
- Bell notes that some of the system's own bookkeeping data can be read as half of a covert channel. That's a leak the rule doesn't close.

## What I'd do with this

- Give the agent the least access that does the job.
- Give it its own credentials, not mine.
- Put a person in front of anything that can't be undone.

None of that is new. That's the point.

## Sources

All links accessed December 2026.

**David Elliott Bell, "Looking Back at the Bell-La Padula Model," Proceedings of the 21st Annual Computer Security Applications Conference (ACSAC), 2005, pp. 337-351.**
https://www.acsac.org/2005/papers/Bell.pdf
One of the two authors, looking back thirty years later. The account of the 1973 rule and all four limitations above come from this paper. The original reports are MITRE MTR-2547, Volumes I and II, 1973.

**Norm Hardy, "The Confused Deputy (or why capabilities might have been invented)," Operating Systems Review 22(4), 1988.**
https://crypto.stanford.edu/cs155old/cs155-spring09/papers/ConfusedDeputy.html
The Tymshare story, the "two masters" diagnosis, and the case for capabilities. Hardy says the events happened about eleven years before he wrote. The mapping to AI agents in this write-up is mine.

**Debenedetti, Shumailov, Fan, Hayes, Carlini, Fabian, Kern, Shi, Terzis and Tramèr, "Defeating Prompt Injections by Design," arXiv:2503.18813, 2025.**
https://arxiv.org/abs/2503.18813
The CaMeL paper. The 77% and 84% figures are from its abstract. It names information flow control and access control as the traditional ideas it builds on.

**Costa, Köpf, Kolluri, Paverd, Russinovich, Salem, Tople, Wutschitz and Zanella-Béguelin, "Securing AI Agents with Information-Flow Control," Microsoft Research.**
https://www.microsoft.com/en-us/research/publication/securing-ai-agents-with-information-flow-control/
The Fides paper, first posted as arXiv:2505.23643 in May 2025. Microsoft's page lists it for NeurIPS, December 2026. The page gives a qualitative result only: the approach broadens the range of tasks that can be completed securely.
