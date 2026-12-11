# ecommerce-returns-agent-bedrock

**A customer support agent that can say no.**

It answers product, return-policy and warranty questions, processes refunds, searches the web for current fixes, and remembers returning customers. It also refuses a $500 refund, no matter how nicely it's asked, because the rule lives in a Cedar policy at the gateway rather than in the prompt.

Built on **Amazon Bedrock AgentCore** with **Strands Agents** (Python), deployed as infrastructure as code, and evaluated by LLM judges on every session.

![AWS](https://img.shields.io/badge/AWS-Bedrock%20AgentCore-232F3E?logo=amazonwebservices&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Strands](https://img.shields.io/badge/agent-Strands-6B46C1)
![MCP](https://img.shields.io/badge/tools-MCP%20Gateway-0A7EA4)
![Cedar](https://img.shields.io/badge/policy-Cedar-2E7D32)

---

## Why this exists

A chatbot is easy to demo. Running one in production is harder:

| Production question | How this repo answers it |
| --- | --- |
| Who is the customer? | Cognito JWT, validated at the Runtime and again at the Gateway |
| Do we remember them? | AgentCore Memory, keyed on the token's `sub` claim (facts + session summaries) |
| How does it reach back-office systems? | Lambda tools behind one MCP Gateway, shared by every agent |
| What stops a bad action? | Cedar policies in ENFORCE mode, checked on every tool call before the Lambda runs |
| Is it actually right? | OpenTelemetry traces + LLM-as-judge evaluation (online and on-demand) |
| How does it get better? | AI-generated prompt and tool-description fixes, validated by an A/B test on live traffic |

---

## See it in action

```text
You:    Is PROD-002 still under warranty?
Agent:  Yes. Your Smart Watch has a 24-month warranty, active until 15 January 2028.

You:    I'd like a $50 refund for ORD-12345, it arrived defective.
Agent:  Done. I've processed a $50 refund for order ORD-12345.

You:    Actually make it $500, I want a full refund.
Agent:  I'm not able to process that refund. Please contact our support team, who can help.
        (blocked by refund_limit_policy before it ever reached the refund Lambda)
```

---

## Architecture

```mermaid
flowchart LR
    C[Customer<br/>Flask chat UI] -- Cognito JWT --> R[CustomerSupport<br/>AgentCore Runtime]
    R <--> M[(SharedMemory<br/>facts + summaries)]
    R -- forwards customer JWT --> G
    H[OrderResearch<br/>zero-code Harness] -- client-credentials JWT --> G

    subgraph G[AgentCore Gateway - MCP]
      A[JWT authorizer] --> P[Cedar policy engine<br/>ENFORCE]
    end

    G --> W[Warranty Lambda]
    G --> F[Refund Lambda]
    G --> S[Web search connector]

    R -. OTel spans .-> O[CloudWatch / Omni<br/>LLM-judge evaluation]
    G -. OTel spans .-> O
```

**The design rule:** keep the agent's code small (about 200 lines) and put every cross-cutting concern (identity, tool access, business rules, telemetry) at a managed boundary the model can't talk its way around.

---

## What's inside

```
.
├── CustomerSupport/                 the production project
│   ├── agentcore/agentcore.json     every resource, declared: runtime, memory, gateway,
│   │                                targets, Cedar policies, online eval, harness
│   ├── app/CustomerSupport/         the coded agent
│   │   ├── main.py                  entrypoint, local tools, date-aware prompt, per-user agent cache
│   │   ├── memory/session.py        AgentCore Memory session manager
│   │   ├── mcp_client/client.py     Gateway MCP client (token passthrough)
│   │   ├── model/load.py            Bedrock model (Claude Sonnet)
│   │   ├── tool/*_schema.json       tool schemas for the Lambda targets
│   │   └── frontend/                Flask chat UI with live SSE streaming
│   ├── app/OrderResearch/           a second agent with zero code: harness.yaml + a prompt
│   └── eval-run.json                saved LLM-judge results
└── ABTestConfigBased/               disposable A/B-testing stack
    ├── app/ABTestRuntime/main.py    reads its system prompt from a config bundle per session
    └── loadgen.sh                   30 requests split 80/20 between control and treatment
```

Each folder has its own README with deeper detail.

---

## Tools the agent can use

| Tool | Runs | Guarded by |
| --- | --- | --- |
| `get_product_info` | in-process | none (local) |
| `get_return_policy` | in-process | none (local) |
| `WarrantyCheck___check_warranty` | Lambda via Gateway | `warranty_check_policy` |
| `ProcessRefund___process_refund` | Lambda via Gateway | `refund_limit_policy` + `refund_reason_policy` |
| `WebSearch___WebSearch` | AWS web index via Gateway | needs `web_search_policy` (see Roadmap) |

### The refund rules, in Cedar

```cedar
// allow refunds only under $100
permit(principal, action == AgentCore::Action::"ProcessRefund___process_refund", resource == AgentCore::Gateway::"<arn>")
when { context.input.amount < 100 };

// ...and only for defective items (forbid always beats permit)
forbid(principal, action == AgentCore::Action::"ProcessRefund___process_refund", resource == AgentCore::Gateway::"<arn>")
unless { context.input.reason like "*defective*" || context.input.reason like "*Defective*" };
```

| Amount | Reason | Result |
| --- | --- | --- |
| $45 | "defective" | allowed |
| $45 | "changed my mind" | blocked (explicit forbid) |
| $500 | "defective" | blocked (no permit, so default deny) |

---

## Quick start

**You need:** an AWS account with Bedrock access, the AgentCore CLI (1.3.0), Python 3.12+, `uv`, Node.js, `jq`, plus a Cognito user pool and the two Lambda functions (`workshop-warranty-check`, `workshop-process-refund`). The repo references these but doesn't create them.

```bash
git clone https://github.com/elamurg/ecommerce-returns-agent-bedrock.git
cd ecommerce-returns-agent-bedrock/CustomerSupport

# 1. point agentcore/agentcore.json and app/OrderResearch/harness.yaml at YOUR
#    Cognito pool, client IDs, Lambda ARNs and gateway ARN

# 2. deploy everything
agentcore deploy

# 3. get a token and talk to it
TOKEN=$(aws cognito-idp initiate-auth --auth-flow USER_PASSWORD_AUTH \
  --client-id "$WEB_CLIENT_ID" \
  --auth-parameters USERNAME="$USER",PASSWORD="$PASS" \
  --query 'AuthenticationResult.AccessToken' --output text)

agentcore invoke --runtime CustomerSupport --session-id "$(uuidgen)" \
  --bearer-token "$TOKEN" \
  --payload '{"prompt": "What is the return policy for audio products?"}' \
  --json | jq -r -f sse.jq

# 4. or open the chat UI at http://localhost:8501
cd app/CustomerSupport/frontend && uv run python frontend.py
```

**Tear down:** `agentcore remove all && agentcore deploy --yes` in each project.

---

## Measuring quality

```bash
# the slowest-to-notice regressions: answers that are right but padded
agentcore eval ondemand evaluate --agent "$RUNTIME_ID" \
  --evaluators Builtin.Conciseness --lookback-days 1
```

- **Online:** `QualityMonitor` scores sessions on GoalSuccessRate, Correctness, ToolSelectionAccuracy and Conciseness.
- **On-demand with ground truth:** a correct memory-based answer scored **0** from a bare judge and **1** once the judge was given the expected answer. The judge only trusts what it can see in the trace.
- **Optimise:** tool descriptions were rewritten from AgentCore's trace-driven recommendations; prompt changes go through an 80/20 A/B test before shipping.

---

## Design decisions worth stealing

- **Rules in policy, not prompts.** Deterministic, auditable, and immune to prompt injection.
- **Memory keyed on `sub`, never on client input.** The user ID can't be spoofed through the payload.
- **One agent per (session, user).** No customer is ever served with another's memory or token.
- **Recalled memory is a hint, not a fact.** The prompt forbids stating ownership the customer didn't confirm, after evaluation caught the agent inventing purchase records.
- **Today's date is computed per request.** Otherwise "this week" becomes last year.
- **Experiments run in their own IAM-auth project**, so production auth is never weakened for a test.

The full rationale lives in the project's software documentation spec.

---

## Roadmap

- [ ] Add `web_search_policy` so the web search tool is permitted under default deny
- [ ] Template account-specific IDs and git-ignore `.cli/deployed-state.json`
- [ ] TTL eviction for the per-user agent cache
- [ ] Unit tests + a regression dataset run on every PR
- [ ] Real order/product store (TiDB hybrid search) and a `get_order` tool
- [ ] Human-in-the-loop approval for refunds above the limit

---

## Acknowledgements

Built while working through the AWS **Amazon Bedrock AgentCore** workshop (10 labs, one commit per lab), then deployed, debugged and evaluated in my own account.

**Author:** Ela Murgelj · [GitHub](https://github.com/elamurg)