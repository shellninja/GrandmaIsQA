# References

Sources for "His Grandma Was Our QA Team" (BSides Birmingham, December 5, 2026), in the same order as the [write-up](README.md). All links accessed December 2026.

## 1. Change

For [part 1](README.md#1-change-the-change-ticket-you-never-got).

**Claude Code 2.1.314 and 2.1.317, npm registry.**
This is the games rule itself. The text is in the published packages: 2.1.314 on October 30, 2026 and, reworded, 2.1.317 on November 2. Text in a package shows it shipped. It doesn't show when it was switched on.

**XDA Developers, "Anthropic seems to be testing a potential crackdown on vibe-coded ports of existing games," October 30, 2026.**
https://www.xda-developers.com/anthropic-testing-potential-crackdown-on-vibe-coded-ports-of-existing-games/
The source for "pushed by a flag." XDA reported the instruction was delivered remotely through a configuration field, and found the same text in the 2.1.314 binary.

**GameSpot, "Claude Code Just Got A New Rule: Stop Copying Other People's Games," November 2, 2026.**
https://www.gamespot.com/articles/claude-code-just-got-a-new-rule-stop-copying-other-people-games/
Reports a server-side update with no user setting to turn it off, first spotted by a user on X.

**Tom's Hardware, "Anthropic loosens Claude's game cloning ban," November 5, 2026.**
https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-loosens-game-restrictions-claude-will-now-offer-to-build-original-game-in-same-genre-if-asked-to-copy
Covers the rewording in 2.1.317, which Anthropic staff announced publicly.

**marckrenn/claude-code-changelog.**
https://github.com/marckrenn/claude-code-changelog
The volunteer tracker that diffs the tool's prompts and feature flags release by release. It's unofficial, by its own description, and that's the point. Volunteers do this because nobody else publishes it.

**Simon Willison, "Claude's new system prompt really doesn't want to reproduce song lyrics," September 2, 2026.**
https://simonwillison.net/2026/Sep/2/claudes-new-system-prompt/
Notes that Anthropic publishes system prompts for its consumer apps and not for its coding tool.

## 2. Detect

For [part 2](README.md#2-detect-how-would-i-notice).

**Simon Willison, "Git scraping: track changes over time by scraping to a Git repository," October 9, 2020.**
https://simonwillison.net/2020/Oct/9/git-scraping/
The technique behind watching the public record: fetch a page on a schedule, commit it, and the history is the change log. It only sees what a vendor publishes.

**changedetection.io.**
https://github.com/dgtlmoon/changedetection.io
An open-source, self-hostable page-change monitor, for anyone who'd rather not build the scraper. Its AI summary feature sends page content to a model provider, which is a Question 2 of its own.

**Piebald-AI, claude-code-system-prompts.**
https://github.com/Piebald-AI/claude-code-system-prompts
"Read the build." The project pulls the prompt strings out of each npm release of Claude Code with a script and publishes them with a changelog. It comes from the team behind a commercial product, Piebald.

**claude-trace, Mario Zechner. Described in Simon Willison, "claude-trace," June 2, 2025.**
https://simonwillison.net/2025/Jun/2/claude-trace/
"Record from inside." It works by patching the tool's fetch function and Node's HTTP library, then logging each request and response. The code on the "Two places to listen" slide is from this project, in the badlogic/lemmy repository.

**Niklas Gruhn, "Don't be a meat proxy," August 3, 2026.**
https://gruhn.me/blog/2026-08-03/
The post behind "meat proxy": someone who pastes AI output into a chat or a pull request without reading or checking it.

**"don't be a meat proxy."**
https://dontbeameatproxy.com/
An illustrated page that says it was inspired by Gruhn's post. It doesn't name its author.

## 3. Fall back

For [part 3](README.md#3-fall-back-is-my-backup-really-a-backup).

**Anthropic, "Handle streaming refusals," Claude Platform documentation.**
https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals
The source for "Refusals are responses, not errors." A refusal arrives as a successful HTTP 200 with a refusal stop reason, so error-rate monitoring won't see it. This is Anthropic's documented behavior. Check your own provider's.

**Cloudflare, "Fallbacks," AI Gateway documentation.**
https://developers.cloudflare.com/ai-gateway/configuration/fallbacks/
The documented fallback triggers are a request error and a timeout. Nothing on the page triggers on what a response says. Read it next to the entry above.

**JFrog Security Research, "Popular litellm Python package is the latest victim of TeamPCP's ongoing supply chain attack," March 24, 2026.**
https://research.jfrog.com/post/litellm-compromised-teampcp/
The first "every key in one box" incident. litellm 1.82.7 and 1.82.8 were backdoored after a compromised scanner in the build pipeline leaked publishing credentials. The project's own account: https://github.com/BerriAI/litellm/issues/24518.

**StepSecurity, "litellm 1.107.0 Compromised on PyPI and Docker," October 21, 2026.**
https://www.stepsecurity.io/blog/litellm-1-107-0-compromised-pypi-backdoored-wheels-credential-stealer
The second incident. The root cause was a master key committed to a public repository in May and never revoked.

**The Hacker News, "HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack," December 8, 2026.**
https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html
The same kind of attack on another very critical resource. On December 5, 2026, attackers used two of HashiCorp's own automation accounts to run credential-stealing code in 12 repositories, including Vault. HashiCorp reported no evidence that any published release was tampered with. Its bulletin is HCSEC-2026-64.

**Microsoft, "Compare hosting options for Claude models in Microsoft Foundry."**
https://learn.microsoft.com/en-us/Azure/foundry/foundry-models/concepts/claude-models-hosting-comparison
Behind "Is my backup really a different provider?" The same model through the same cloud can run on the cloud's infrastructure or the model provider's, and the second can process data outside the chosen region. This page changes, so read the current one.

**Microsoft, "AI gateway in Azure API Management."**
https://learn.microsoft.com/azure/api-management/genai-gateway-capabilities
An example of a gateway as an audit point: it can log prompts and completions to the platform's monitoring service and track token use per consumer. The logging has to be turned on.

## 4. Own it

For [part 4](README.md#4-own-it-it-only-changes-when-i-do).

**Anthropic, "Model deprecations."**
https://platform.claude.com/docs/en/about-claude/model-deprecations
At least 60 days' notice before a public model is retired. After that, requests to it fail. Some cloud platforms set their own retirement schedules. This is the background for handout Question 6.

## 5. Dual use

For [part 5](README.md#5-dual-use-same-approved-tool-new-weights).

**Arditi, Obeso, Syed, Paleka, Panickssery, Gurnee and Nanda, "Refusal in Language Models Is Mediated by a Single Direction," NeurIPS 2024.**
https://proceedings.neurips.cc/paper_files/paper/2024/hash/f545448535dfde4f9786555403ab7c49-Abstract.html
The study behind editing refusals out. Across 13 open-source chat models, removing one direction stops the model refusing, adding it makes the model refuse harmless requests, and a rank-one weight edit makes the removal permanent. "Abliteration" is the community's name for it, not the paper's.

**Wollschläger et al., "The Geometry of Refusal in Large Language Models: Concept Cones and Representational Independence," arXiv:2502.17420.**
https://arxiv.org/abs/2502.17420
Why the write-up says "largely" one direction. This paper finds several independent refusal directions and multi-dimensional cones.

**Joad et al., "There Is More to Refusal in Large Language Models than a Single Direction," arXiv:2602.02132.**
https://arxiv.org/abs/2602.02132
Also finds the single-direction account incomplete. It reports that steering along any refusal direction acts like one shared control knob, which is why editing refusals in is a blunt tool today.

**Cloud Security Alliance AI Safety Initiative, "Model Poisoning: Credential Exfiltration in Self-Hosted LLM Deployments," March 31, 2026.**
https://labs.cloudsecurityalliance.org/research/csa-research-note-model-poisoning-self-hosted-llm-stealer-20/
Behind "A model file is software." Some model file formats can run code when loaded, one was designed so it can't, and another carries a chat template that can run code if the runtime doesn't sandbox it. It's an industry research note, not a peer-reviewed study.

**OpenSSF Model Signing (OMS) specification.**
https://github.com/ossf/model-signing-spec
An open standard for signing model files, so a downloader can check who published one and that it hasn't changed. A signature says who published a file. It says nothing about how the model behaves.

## 6. Test and promote

For [part 6](README.md#6-test-and-promote-test-the-behavior-not-the-product).

**Evan Miller, "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations," arXiv:2411.00640.**
Summary: https://www.anthropic.com/research/statistical-approach-to-model-evals
Where "Because 1.96 == 95%" comes from: a 95% confidence interval is the mean plus or minus 1.96 standard errors. The same paper shows that related questions aren't independent, and correcting for that can make error bars more than three times wider. It also covers comparing two models on the same questions.

**Bowyer, Aitchison and Ivanova, "Position: Don't Use the CLT in LLM Evals With Fewer Than a Few Hundred Datapoints," arXiv:2503.01747.**
https://arxiv.org/abs/2503.01747
Why the run count is a floor. On small test sets, the standard method usually understates the uncertainty.

**Abraham Wald, "Sequential Tests of Statistical Hypotheses," The Annals of Mathematical Statistics 16(2), 117-186, June 1945.**
https://projecteuclid.org/euclid.aoms/1177731118
The 1945 paper behind stopping early. In sequential testing the number of runs isn't fixed in advance, and a test can stop once the results are clear enough. Wald and Wolfowitz later showed that, for the same error rates, it needs the fewest observations on average (https://www.projecteuclid.org/euclid.aoms/1177730197). The stopping rule is set before the test starts.

**Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena," NeurIPS 2023 Datasets and Benchmarks.**
https://arxiv.org/abs/2306.05685
The study behind "A reviews B." A strong model used as a judge agreed with human preferences over 80% of the time. The same paper names position bias, verbosity bias and self-enhancement bias, which is why hard checks come first.

**Thakur, Choudhary, Ramayapally, Vaidyanathan and Hupkes, "Judging the Judges: Evaluating Alignment and Vulnerabilities in LLMs-as-Judges," GEM workshop at ACL 2025.**
https://aclanthology.org/2025.gem-1.33/
A newer, peer-reviewed check on "A reviews B." Thirteen judge models graded answers from nine other models, on trivia questions where human raters mostly agree. Only the best and largest judges lined up reasonably well with humans, and even they could be up to 5 points off a human's score. A judge with high percent agreement can still give very different scores, so agreement alone isn't enough. Judges were also sensitive to the length and complexity of the prompt, and tended to be lenient.

**Inspect, UK AI Security Institute.**
https://inspect.aisi.org.uk/
An open-source evaluation framework, first released in May 2024. It runs sets of prompts through a model and scores the output, including with a model as grader. By default the model being tested grades its own answers unless a separate grader is set.

**garak.**
https://github.com/NVIDIA/garak
An open-source (Apache-2.0) vulnerability scanner that probes models for prompt injection, jailbreaks, data leakage and similar weaknesses.

## 7. After the talk

For [part 7](README.md#7-after-the-talk-two-things-i-kept-chewing-on). The sources for the agent write-up are listed in [`agent-authority.md`](agent-authority.md#sources).

**Microsoft, "Deployment types for Microsoft Foundry Models."**
https://learn.microsoft.com/azure/foundry/foundry-models/concepts/deployment-types
Behind "the routing type decides." Global types can process a prompt in any Azure region where the model is deployed, data zone types keep processing inside a named zone, and standard and regional types keep it inside the chosen geography. The page states that not all models support all deployment types, and that global deployments receive new models first. Read as a snapshot on December 12, 2026. This page changes.

**Microsoft, "Claude models in Microsoft Foundry."**
https://learn.microsoft.com/azure/foundry/foundry-models/concepts/claude-models
Behind the "European Union" example in part 7. On December 12, 2026 it listed every Claude model under the global type, and the data zone type for the US zone only, on the Azure-hosted versions. Read it with the hosting comparison in section 3. That example is made up for illustration. It isn't any real vendor's.

**OpenSSF, "Launch of Model Signing v1.0," April 4, 2025, and NVIDIA, "Bringing Verifiable Trust to AI Models: Model Signing in NGC," July 28, 2025.**
https://openssf.org/?p=8118
https://developer.nvidia.com/blog/bringing-verifiable-trust-to-ai-models-model-signing-in-ngc
Background for the model signing lines under handout Question 7. The first announces the tooling. The second is one publisher's account of signing the models it releases. NVIDIA's documentation describes checking a signature as a separate step the user runs. Whether other model hubs and local runtimes check signatures on download was not confirmed.
