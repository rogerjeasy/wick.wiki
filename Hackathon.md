# Hackathon

Wick is a submission to **Build, Ship, Shape: Amazon Developer Hackathon**.

| | |
|---|---|
| **Track** | Fire TV |
| **Mini challenges** | AWS Builder and Open Source |
| **Licence** | MIT |
| **Repository** | [github.com/rogerjeasy/wick](https://github.com/rogerjeasy/wick) |
| **Try it, no account or hardware** | [Television in a browser tab, for quick testing](https://d2sbabcft8sm3m.cloudfront.net/tv.html) and [family app](https://dmaz25jvryojp.cloudfront.net/) |
| **The demo video** | [3:04 on YouTube](https://youtu.be/hekdQBD0KDU) |
| **Product feedback** | Every tool, and 15 feature requests: [PRODUCT-FEEDBACK.md](https://github.com/rogerjeasy/wick/blob/main/docs/PRODUCT-FEEDBACK.md) |
| **Friction log** | 45 entries: [Friction Log](Friction-Log) |

## Against the four criteria

| Criterion | Where to look |
|---|---|
| **Technical implementation** | A real stack, not a prototype: 26 Lambdas, IoT Core and a WebSocket fallback, three Strands agents on Bedrock AgentCore, Step Functions errands that run for days, an MCP server with OAuth 2.1, all in Terraform and deployed over OIDC. More than 6,700 tests, property tests on the two rules that matter most, and a build that fails if a mock can reach the running product. See [Architecture](Architecture), [Testing](Testing) and [Security Model](Security-Model). |
| **Design** | A television designed for someone who will not learn anything: one button, three things at most, type never below 32 pt, contrast of at least 7:1, no red, no beeps. A note never talks over a scene, and the break points are measured, not guessed. See [Features](Features) and [The Idea](The-Idea). |
| **Potential impact** | Ageing at home is a large and growing problem, and the products for it serve the worried, not the person. Wick serves her, and the family who pays. There is a second market in home-care agencies, and a business model in [`docs/WICK.md`](https://github.com/rogerjeasy/wick/blob/main/docs/WICK.md). See [The Idea](The-Idea). |
| **Quality of the idea** | Turn the product around: the resident is the user and the family is the customer. Consent is a press on her own remote, "keep it to myself" looks exactly like nothing happened, and only Amazon has the screen, the doorbell and the assistant. See [Privacy and Trust](Privacy-and-Trust). |

## The mini challenges

**AWS Builder.** Wick uses a wide range of AWS services for jobs each is good at: IoT Core for the television's channel, AgentCore and Bedrock for agents and models, Step Functions for a task that runs for days, Scheduler for a three-minute wait, App Runner for the server, and Rekognition, Polly, Translate and Transcribe for the senses. The full map is on [Amazon Services](Amazon-Services).

**Open Source.** Two pieces are extracted and published:

- [`vega-calm-ui`](https://github.com/rogerjeasy/vega-calm-ui), an accessible 10-foot component set for Vega, on npm.
- A session store that lets Strands TypeScript agents keep their conversations in AgentCore Memory, offered to Amazon as [aws/bedrock-agentcore-sdk-typescript#287](https://github.com/aws/bedrock-agentcore-sdk-typescript/pull/287).

## Built on the simulators, then run on a real Fire TV

Wick was built on Amazon's simulators, which the hackathon allows, and then run on a real Fire TV Stick 4K Select. This wiki says plainly what is real and what stands in: see [Status and Honesty](Status-and-Honesty).
