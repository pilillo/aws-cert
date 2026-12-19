# Agent memory, sessions and versions

**Why it matters:** models remember nothing between calls. Where the state lives decides whether an agent is safe, personal and easy to roll back.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="A conversation is saved as short-term events; strategies extract lasting facts into long-term memory that later sessions can search."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Conversation</text><text x="22" y="45" class="m">events</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">Short-term</text><text x="184" y="45" class="ty">this session</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="136" height="46"/><text x="345" y="27">Extract</text><text x="345" y="45" class="m">strategies</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="y" x="494" y="8" width="136" height="46"/><text x="506" y="27" class="ty">Long-term</text><text x="506" y="45" class="ty">later sessions</text></svg></div>

## Kinds of state
| State | Where | Example |
|---|---|---|
| Current conversation | **AgentCore Memory, short-term** | "it" refers to the order above |
| Lasting knowledge | **AgentCore Memory, long-term** | "prefers aisle seats" |
| Business data | your database (**DynamoDB**) | order status |
| Workflow progress | **Step Functions** or checkpoints | step 3 of 5 finished |

Long-term memory is filled by **strategies** that run in the background: **semantic** (facts), **user preference**, **summary** and **episodic** (past experiences). Without a strategy, nothing is extracted to long-term memory.

Keep memory separated by user ID, and don't store secrets or more personal data than needed.

**Context grows** with every turn, and so does cost. Send a summary plus the latest turns, not the full history.

## Sessions in AgentCore Runtime
- Each session gets its **own microVM**, with separate CPU, memory and files. Nothing leaks to other users, and it's wiped at the end.
- Send the **same session ID** to continue a conversation.
- An idle session ends after **15 minutes** by default; on microVMs a session can last **up to 8 hours**.
- **Long jobs**: answer at once, continue in the background, and report the status `HealthyBusy` so the session isn't closed as idle.

Anything that must survive the session belongs in Memory or a database.

## Versions and endpoints
Every update of an AgentCore Runtime creates a new **immutable version**. **Endpoints** point to versions:
- `DEFAULT` always follows the **latest** version.
- Create a `prod` endpoint pinned to a tested version, and move it on purpose. **Rollback** = point it back.

## Deployment pipeline for agents
Commit → build the container → run unit tests for each tool → run agent evaluations on a golden set → deploy a new version → test on a `staging` endpoint → approve → move `prod`.

Version everything that changes behaviour: code, prompts, tool definitions, model ID and guardrail version.

## Exam traps
- Production clients calling `DEFAULT` get untested versions at once. Pin an endpoint.
- "Remember the customer's preference next month" → long-term memory, not a longer prompt.
- Agent loses its work after a pause → state was only inside the session.

## Recap
- Short-term for the conversation, long-term for lasting facts, database for business data.
- One isolated microVM per session.
- Immutable versions, pinned endpoints, rollback by moving the pointer.
