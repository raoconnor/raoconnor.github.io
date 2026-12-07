
# "How Nutanix Agent Gateway helps improve availability for applications relying on AI"

*06 December 2026 · 3 min read*




![import-model](https://raoconnor.github.io/docs/assets/images/nai-gw.png)

An application that calls a public AI API can stop replying when that API goes away, even though nothing inside your own data center has failed. Nutanix Agent Gateway closes that gap: it puts one endpoint in front of several models and falls back from public providers to a private model when they fail. My fellow Nutanix Multicloud Expert [Marco Fabbri](https://marcofabbri.com/) has recorded a clear, hands-on demo of exactly this, and it is worth ten minutes of your time.

## AI is now a dependency like any other

More and more internal tools, assistants and agents rely on a large language model to do their job. Most of them start out calling a public API directly: one provider, one key, one address hard-coded into the application.

That works until it doesn't. The provider throttles you because you hit your quota. Someone changes a firewall rule and outbound internet access stops. The provider has an outage. In each case the application fails, and the infrastructure team gets the ticket.

We would never design a database or a storage tier with a single point of failure like that. AI endpoints deserve the same thinking.

## What Agent Gateway does

Nutanix Agent Gateway is part of [Nutanix Enterprise AI](https://www.nutanix.com/library/datasheets/nutanix-enterprise-ai) (NAI). It gives developers one API that reaches both public frontier models and private, self-hosted models. It became generally available in NAI 2.7, where it grew out of the earlier AI Gateway and its Unified Endpoints.

For availability, the key idea is the unified endpoint:

- **One address and one key for the application.** The application never holds a provider's API key.
- **Several targets behind it.** Public providers such as Anthropic, Google Gemini, OpenAI, Azure or Bedrock, plus models you run yourself on NAI.
- **A routing strategy.** With *Fallback Order*, requests go to the first target. If it fails they go to the second, then the third.

The application keeps calling the same endpoint. The gateway decides who answers.

## What Marco's demo shows

Marco builds a unified endpoint with three targets in order: Claude, then Gemini, then private fallback based on Qwen 2.5 (0.5B), running on CPU under vLLM at about 5 tokens per second. 

He then breaks things on purpose:

 What broke -> Who answered -> What the application saw 

Provider quota | Put first an Anthropic key limited to 3 requests a minute | Claude for three questions, Gemini for the fourth | No error. Calling Anthropic directly with that key returned a 429. |
No internet | Blocked outbound traffic from the node with a firewall rule | The local private model | Answers kept coming, a few seconds slower, because the gateway tried both cloud providers first |
Recovery | Reopened outbound traffic | Claude again, on the very next request | Nothing. No restart of the gateway or the application. |

Limits on the Provider quota 
Blocked traffic to the API of the external AI providers


The application needed no changes for any of this.

## The detail that matters: refusals versus limits

The part of the demo I liked most is subtle. Agent Gateway treats two kinds of "no" differently.

- **A provider refuses the request** (quota exceeded, unreachable, failing). The gateway falls back to the next target.
- **The operator's own limit is reached.** Marco gives an application its own key with a token limit (80 tokens a minute in the demo, a tech preview feature). When that application goes over, the gateway returns a 429 and does *not* fall back. Other applications with their own keys keep working.

This matters. Without it, fallback would become a way around the budgets you set. An application could burn through its allowance and simply spill over to the next model. With it, availability and cost control work together instead of against each other.

## What to take into production


1. **Put a gateway between applications and models.** One endpoint and one key per application, and no provider keys inside application code.
2. **Order your fallback deliberately.** Public providers first for quality and cost, then perhaps a private model on your own infrastructure as the last line of dependancy.
3. **Size the private fallback for the load it must carry.** If it has to serve real users during an outage, it needs real capacity, which usually means GPUs.
4. **Plan for the extra latency.** While cloud providers are unreachable, each request first waits for them to fail. Applications with tight timeouts need to allow for that.
5. **Keep per-application limits.** They stop fallback from becoming a hole in your budget.

For anyone running Nutanix today, this is a practical first step toward hybrid AI: keep the convenience of public models, and own the path that keeps answering when they are not there.

## Watch and read Marco's demo

Marco walks through the whole setup in the console: allowing models, adding cloud providers, building the unified endpoint, issuing keys and running each failure test live. The video is about 11 minutes, with English subtitles, and the post covers every step in detail.

**Read the post and watch the video:** [AI That Keeps Answering, by Marco Fabbri](https://marcofabbri.com/nai-gateway-fallback/)

While you are there, have a look around [marcofabbri.com](https://marcofabbri.com/). Marco writes regularly about Nutanix Enterprise AI, NKP and running Nutanix as a platform, always from real lab work.

## Sources

- [AI That Keeps Answering, Marco Fabbri](https://marcofabbri.com/nai-gateway-fallback/)
- [Nutanix Enterprise AI datasheet](https://www.nutanix.com/library/datasheets/nutanix-enterprise-ai)
- [Nutanix Enterprise AI 2.7 is now available, Nutanix Community](https://next.nutanix.com/nutanix-agentic-ai-180/nutanix-enterprise-ai-nai-2-7-is-now-available-45620)
- [Introducing Nutanix Agent Gateway, Nutanix blog](https://www.nutanix.com/blog/introducing-nutanix-agent-gateway)

tags: [Nutanix Enterprise AI, NAI, Agent Gateway, high availability, hybrid AI]
