# Agents: tools, protocols and AgentCore

**Why it matters:** agents are the biggest addition in MLA-C02. Learn which AgentCore building block solves which problem.

<div class="dia"><svg viewBox="0 0 640 78" role="img" aria-label="The agent loop: the model plans, calls a tool, reads the result and repeats until it can answer."><rect class="b" x="10" y="8" width="136" height="34"/><text x="22" y="30">Goal</text><line class="ln" x1="146" y1="25" x2="172" y2="25"/><path class="f" d="M164 21L172 25L164 29z"/><rect class="y" x="172" y="8" width="136" height="34"/><text x="184" y="30" class="ty">Model plans</text><line class="ln" x1="307" y1="25" x2="333" y2="25"/><path class="f" d="M326 21L333 25L326 29z"/><rect class="b" x="333" y="8" width="136" height="34"/><text x="345" y="30">Calls a tool</text><line class="ln" x1="468" y1="25" x2="494" y2="25"/><path class="f" d="M488 21L494 25L488 29z"/><rect class="b" x="494" y="8" width="136" height="34"/><text x="506" y="30">Reads result</text><text x="10" y="68" class="m">Repeats until done, then returns the answer</text></svg></div>

## What an agent is
An **agent** is a loop around a model: plan, call a **tool** (an API, a search, code), look at the result, decide the next step. If the steps are always the same, you don't need one: a **Step Functions** workflow or **Bedrock Flow** is cheaper and more predictable.

**Tool use** (function calling): you describe tools with a name, description and JSON schema. The model only **asks** for a call; your code or a managed service runs it.

## AgentCore building blocks
| Part | Job |
|---|---|
| **Harness** | a managed agent loop: give model, instructions and tools, no orchestration code |
| **Runtime** | hosts **your own** agent code in any framework, serverless, isolated per session |
| **Gateway** | one secure entry point; turns APIs and **Lambda** functions into **MCP** tools |
| **Memory** | short-term and long-term memory |
| **Identity** | who may call the agent, and credentials for the services it calls |
| **Code Interpreter** | runs generated code in a **sandbox** |
| **Browser** | an isolated browser for web tasks |
| **Policy** | hard rules on tool calls, checked outside the model |
| **Observability**, **Evaluations** | traces, metrics and quality scores |

Each part can be used alone, with any framework (LangGraph, CrewAI, Strands Agents) and any model.

**Harness or Runtime?** Start with the harness. Choose Runtime when you must own the loop: existing agent code or unusual orchestration.

## Protocols
- **MCP (Model Context Protocol)**: how an agent finds and calls **tools**.
- **A2A (Agent-to-Agent)**: how **agents talk to other agents**, also across frameworks.

AgentCore Runtime can host both MCP and A2A servers.

## Several agents
A **supervisor** agent splits the work and calls specialists. Use this when one agent has too many tools or the domains are very different. More agents cost more tokens and add failure points.

## What changed
**Amazon Bedrock Agents is now "Agents Classic"** and closed to new customers since 30 July 2026. Its words still appear in study material: **action groups** (tools backed by Lambda or an API schema), **aliases**, **supervisor**. AWS recommends AgentCore for new work.

## Exam traps
- Expose existing Lambda functions to agents as tools → **Gateway**.
- Agent must run untrusted generated code → **Code Interpreter**, not your server.
- A fixed sequence of steps → workflow, not an agent.

## Recap
- Agent = model + tools + loop.
- MCP connects tools, A2A connects agents.
- Harness for a managed loop, Runtime for your own code, Gateway for tools.
