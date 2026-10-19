# Alexa+ MCP Tools

Wick's family surface is an MCP server: spec **2025-11-25**, Streamable HTTP, its own OAuth 2.1 authorization server. It exposes **25 tools**. The Alexa+ add-on surface is partner-only ([FL-001](Friction-Log)), so a simulated Alexa+ app, the family app, calls the real server. The add-on manifest, `addon-package/addon.json`, is complete and checked by `npm run addon:check`.

## How a question travels

```mermaid
sequenceDiagram
    participant Sarah
    participant App as Family app
    participant Asst as Assistant, Claude Sonnet 4.5
    participant MCP as MCP server
    participant DB as DynamoDB

    Sarah->>App: "How has Mum been this week?"
    App->>Asst: the question
    Asst-->>App: call get_week_narrative
    App->>MCP: tools/call with Sarah's token
    MCP->>MCP: household from token, allowance check
    MCP->>DB: one GetItem
    MCP->>MCP: Guardian reads every string
    MCP-->>App: structured answer
    App->>Asst: the tool's result
    Asst-->>App: reply, checked again
    App-->>Sarah: the week as a card
```

## The rules every tool follows

- **The household comes from the token**, never from a request. No tool takes a household id.
- **She is asked again on every call.** A membership starts pending, and only her press on her own television makes it allowed.
- **Every answer passes the Guardian**, string by string, before it leaves.
- **Every tool declares an output schema.**
- **A write sent twice acts once.**
- **No tool calls a model.** The assistant words what a tool returned and nothing else.
- **A neighbour may use only the door and ring tools.**

## The 25 tools

| Area | Tool | What it does |
|---|---|---|
| **The week and today** | `get_week_narrative` | The week's narrative, told from counts |
| | `get_today` | A day's events |
| | `get_resident_shared_view` | What the resident shares with family |
| | `get_whats_different` | What the resident asked to be told |
| | `get_light` | The light in the window |
| **Visitors** | `did_visitor_come` | Did a visitor come |
| | `get_visits` | Visits by regular visitors, and whether the resident confirmed them |
| | `list_regular_visitors` | Who visits regularly |
| | `add_regular_visitor` | Add a regular visitor |
| | `expect_visit` | Say when you will visit |
| **Visit errands** | `arrange_visit` | Arrange a visit |
| | `get_errands` | Visits you arranged |
| | `cancel_errand` | Call off a visit you arranged |
| **Notes** | `send_note_to_tv` | Send a note to the television |
| | `get_replies` | Replies from the television |
| **The door** | `get_door_request` | A question from the front door |
| | `answer_door_request` | Answer a question from the front door |
| **Being asked to ring** | `get_reach_request` | A request to ring, from the television |
| | `answer_reach_request` | Answer a request to ring |
| **Watching together** | `invite_to_watch` | Ask to watch a film together |
| | `get_watch_together` | Watching a film together |
| | `answer_watch_together` | Say what you thought of the film |
| | `join_watch_together` | Sit down to watch together |
| | `withdraw_watch_invitation` | Take a film invitation back, or call the film off |
| **Pictures** | `get_pictures` | Pictures sent to the television |

## Performance

| Measurement | Result |
|---|---|
| MCP server's own work | 18 ms p95 |
| A call on an open connection | 230 to 241 ms p95, against Alexa+'s 500 ms target |
| A call on a new connection | Slower, because App Runner closes idle connections ([issue 47](https://github.com/rogerjeasy/wick/issues/47)) |

## The assistant

Behind the family app is an agent on Bedrock AgentCore that calls these same tools, as an MCP client, with the member's own token, and pauses for their yes before every write. Its conversations live in AgentCore Memory, using session storage for Strands TypeScript that Wick contributed upstream ([aws/bedrock-agentcore-sdk-typescript#287](https://github.com/aws/bedrock-agentcore-sdk-typescript/pull/287)). If the runtime cannot answer, the server's earlier assistant takes over. Either way it only words what a tool returned.

Details are in [sections 7.3 and 18 of the technical document](https://github.com/rogerjeasy/wick/blob/main/docs/WICK-TECHNICAL.md).
