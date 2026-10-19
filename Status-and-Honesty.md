# Status and Honesty

Wick was built without hardware, which the hackathon allows. This page says exactly what is real and what stands in for something.

> **Note on timing.** These pages describe the project as it will stand when pull requests [#136](https://github.com/rogerjeasy/wick/pull/136) (Fire OS release signing), [#138](https://github.com/rogerjeasy/wick/pull/138) (Guardian and other scripts) and [#139](https://github.com/rogerjeasy/wick/pull/139) (durable spend budgets) are merged. Until then, the code on `main` lags the text in those three places.

## What is real, and what is simulated

| | In this submission |
|---|---|
| **Television** | The Vega Virtual Device and the Fire OS build on the Android TV emulator. A browser version runs the same cards and break rules for judges without either. |
| **Doorbell** | Ring's Developer Playground, behind Ring's real API. It sends no webhooks and has no chime, so demo homes use a clearly labelled stand-in doorbell with made-up visitors ([FL-027](Friction-Log)). |
| **Alexa+** | A simulated surface that signs in with OAuth and calls the real MCP server ([FL-001](Friction-Log)). The Alexa+ add-on surface is partner-only. |
| **Household** | A demo home with six weeks of simulated history, marked as simulated everywhere. |
| **Films** | Blender Foundation's open films. |

Everything between those ends is real and deployed: the AWS stack, the MCP server, the agents and models, the Guardian, accounts and pairing.

## Not seen on real hardware

- A Fire TV.
- A Ring doorbell.
- A spoken "Alexa, pause".

Legibility at three metres, a real panel's contrast and sound have not been checked either.

## Measured against the deployed stack

| Measurement | Result |
|---|---|
| Doorbell to door card | 2.3 s median, on the stand-in doorbell (Ring's own webhook hop is extra) |
| Launch to fully drawn, Vega | 722 ms mean, 632 to 807 ms, over 10 cold starts on the Vega Virtual Device |
| Memory on her home screen, Vega | 64 MiB PSS, steady over a minute, on the Vega Virtual Device |
| MCP server's own work | 18 ms p95 |
| MCP call on an open connection | 230 to 241 ms p95, against Alexa+'s 500 ms target |

New connections are slower because App Runner closes idle connections ([issue 47](https://github.com/rogerjeasy/wick/issues/47)).

## Known limits

- **No long-lived credential reaches the television**, but the Vega simulator cannot keep a secret on disk. It is therefore only ever paired to demo homes, and the repository says so ([INV-1 in AGENTS.md](https://github.com/rogerjeasy/wick/blob/main/AGENTS.md)).
- **Amazon's Content Personalization** is told what she watches, as the platform asks. Nothing on a television shows its effect, so Wick does not claim one.
- **The Guardian reads English.** Text in another script is not cleared, except the names of the household's own people. It cannot catch what its lexicon does not list.
- **Lambda concurrency in the AWS account is limited to 10**, so the Ring webhook reservation cannot be set until AWS raises the quota. The webhook has its own throttle meanwhile.
- **Wick is not a medical device** and makes no clinical claims.
