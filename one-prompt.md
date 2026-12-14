# One prompt, end to end

Part of [His Grandma Was Our QA Team](README.md). This is the "Path" layer from part 1, drawn out, and the routing check from part 7, worked through.

Everything on this page that describes a provider comes from that provider's public documentation, read on December 12, 2026. Those pages change. Check the current ones before you rely on any of it.

## Every layer one prompt passes through

![One prompt, end to end: the five stages a prompt passes through](images/one-prompt.svg)

Read left to right. The two dashed arrows are loops: tool results and subagents each send a request round the whole chain again. Stage 4 is the general shape, not any one vendor's documented pipeline.

Stage 3 says "one of these." The rest of this page zooms in on one of the four: Microsoft Foundry on Azure.

## Zoom in on stage 3: routing types at one provider

On Azure, the deployment type you pick decides where a prompt can be processed. For every type, data stored at rest stays in your Azure geography. What changes is where inference happens. With Global Standard and Data Zone Standard, an interruption in the primary region affects all traffic first routed there.

| Routing type | Where prompts and responses are processed | How you pay, and what to know |
|---|---|---|
| Global Standard | Any Azure region where the model is deployed | Pay per token. Microsoft's suggested starting point. New models arrive here first |
| Data Zone Standard | Anywhere inside the US, EU or Asia Pacific data zone | Pay per token. Microsoft can add regions to the EU or APAC zone without prior notice |
| Standard (regional) | Inside the Azure geography you chose. May move between its regions | Pay per token |
| Global Provisioned | Any Azure region where the model is deployed | Reserved capacity, for steady high volume |
| Data Zone Provisioned | Anywhere inside the US, EU or Asia Pacific data zone | Reserved capacity |
| Regional Provisioned | Inside the Azure geography you chose | Reserved capacity, where supported |
| Global Batch | Any Azure region where the model is deployed | Asynchronous jobs at a discount, with its own quota |
| Data Zone Batch | Anywhere inside the data zone | Asynchronous jobs at a discount, where supported |
| Developer | Any Azure region. No data-residency guarantee | For evaluating fine-tuned models. 24-hour lifetime, no SLA |

Source: [Deployment types for Microsoft Foundry Models](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/deployment-types), Microsoft Learn, read December 12, 2026.

## Zoom in again: the model you pick can pick the routing for you

Knowing the model name still doesn't tell you the route. Microsoft's documentation says not all models support all deployment types, and one model family can sit behind the same service name on two different clouds.

| Same service, two hosts | Hosted on Azure | Hosted on Anthropic infrastructure |
|---|---|---|
| Where prompts are processed | On Azure infrastructure, end to end | Outside Azure, and possibly outside your Azure geography |
| Routing types offered | Global Standard and Data Zone Standard (US only) | Global Standard only |
| Models offered | Opus, Sonnet and Haiku versions, all generally available | Those lines plus Fable, Mythos and older versions, some in preview |
| Seller and data processor | Anthropic | Anthropic |

What that means in practice:

- **Want the newest model?** New models and features reach Global deployments first, so choosing the model can choose the routing.
- **Want prompts kept in a data zone?** Only the models offered there qualify. For Claude that is the Azure-hosted versions, in the US zone only.
- **Want it inside Azure?** The Fable and Mythos lines are listed as Anthropic-hosted only, so those prompts are processed outside Azure.

Sources: [Claude models in Microsoft Foundry](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/claude-models) and [Compare hosting options for Claude models](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/claude-models-hosting-comparison), Microsoft Learn, read December 12, 2026.

## Worked example: checking a vendor's claim from the outside

![Three steps: an invented sub-processor row, the public record on December 12, 2026, and the mismatch](images/vendor-claim-check.svg)

The sub-processor row is invented. It isn't any real vendor's. The mismatch is in that invented row, not in Microsoft's documentation.

**Limits.** A mismatch shows the two claims conflict, not which one is wrong. A match proves nothing. The tables change, so every check carries its date.

Microsoft and Anthropic publish this, and that transparency is a good thing. It's also what makes the check possible.
