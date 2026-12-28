I'm a software engineer in New York. I mostly work on backend systems, and on the parts of AI products that break after the demo: permissions, retries, cost, and knowing whether a change actually helped.

I've worked on the AI platform at Posh, risk and collateral systems at Bank of America, and bug triage tooling as an intern at Apple.

### If you only open one file

Four of the projects pinned below deal with one question: what does an AI agent need around it before you'd let it touch anything real?

- **agent-hub**, [`relay/service.py`](https://github.com/asquitt/agent-hub/blob/main/src/relay/service.py): checks an agent's permission again just before its call goes out, in case it was revoked while the call was waiting.
- **synth-arena**, [`regression.ts`](https://github.com/asquitt/synth-arena/blob/main/packages/replay/src/regression.ts): fails a run when a task that used to pass never does anymore, even if the average went up.
- **agent-trace**, [`context.py`](https://github.com/asquitt/agent-trace/blob/main/src/tracing/context.py): keeps one trace going through async code and background jobs.
- **agent-guard**, [`pipeline.py`](https://github.com/asquitt/agent-guard/blob/main/agentguard-backend/backend/app/services/detection/pipeline.py): turns a dozen checks on one request into a single decision. Archived.

The fifth, [**cove**](https://github.com/asquitt/cove), is an iPhone planner for adults with ADHD.

None of these are finished products. Each README says what doesn't work yet.

[Portfolio](https://demario-portfolio.demarioasquitt.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/demario-asquitt/) · [Email](mailto:demarioasquitt@gmail.com)
