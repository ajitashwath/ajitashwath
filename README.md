# i build.
mostly backend systems, ml infrastructure, and inference systems.

| project | what it does | tech stack |
|---|---|---|
| [`callmind`](https://github.com/ajitashwath/callmind) | voice agent platform that handles phone calls end-to-end, routes across llms, and streams real-time transcription | python, fastapi, websockets, llm apis |
| [`speculative-decoding`](https://github.com/ajitashwath/speculative-decoding) | adaptive speculative decoding with dynamic k-scaling and confidence-based early rejection for faster llm inference | python, pytorch, cuda |
| [`autonomous-ml`](https://github.com/ajitashwath/autonomous-ml) | mlops platform that monitors production models, detects drift, and automatically retrains deployments | python, mlflow, docker, kubernetes |
| [`kernel-suite`](https://github.com/ajitashwath/kernel-suite) | custom cuda kernels for deep learning operations | cuda, c++, pytorch |
| [`prompt-compression`](https://github.com/ajitashwath/prompt-compression) | compresses llm prompts by up to 70% using textrank + bart while tracking token savings across providers | python, huggingface transformers, bart |
| [`search-ranking`](https://github.com/ajitashwath/search-ranking) | pairwise learning-to-rank search engine served over http in go | go, ranknet, http api |
| [`model-distillation`](https://github.com/ajitashwath/model-distillation) | knowledge distillation pipeline producing a 43x smaller vision model with 4.3x faster inference | python, pytorch, onnx |
| [`researcher`](https://github.com/ajitashwath/researcher) | multi-agent research system with analyst, writer, and reviewer agents generating complete reports | python, llm agents |
| [`smart-notes`](https://github.com/ajitashwath/smart-notes/) | local nlp pipeline generating summaries, key concepts, and exam questions from documents | python, nlp, huggingface |
| [`ai-devtools`](https://github.com/ajitashwath/ai-devtools) | local-first tracing/debugging platform for ai agents — spans, replay, model arena, and a react dashboard | python, fastapi, sqlite, typescript |
| [`datapilot`](https://github.com/ajitashwath/datapilot) | ai data analyst for csvs — nl questions turned into real sql/python execution, charts, and anomaly detection | python, fastapi, duckdb, next.js, pandas |
| [`prompt-optimization`](https://github.com/ajitashwath/prompt-optimization) | closed-loop system that evolves an llm's system prompt via calibrated judges and bayesian/genetic optimizers | python, optuna, fastapi, sqlite, litellm |
| [`repo-explainer`](https://github.com/ajitashwath/repo-explainer) | turns a github repo into an architecture briefing, file map, and grounded follow-up chat | next.js, react, express, typescript, groq |
| [`mini-vllm`](https://github.com/ajitashwath/mini-vllm) | lightweight llm inference engine with continuous batching, kv caching, and prefix caching | python, pytorch, fastapi, asyncio |
| [`spk`](https://github.com/ajitashwath/spk) | system-level security tool that scores and kills suspicious processes via heuristic threat detection | c++, winapi, bcrypt, cmake |

**ml** &nbsp;`pytorch` `tensorflow` `jax` `huggingface`
**backend** &nbsp;`python` `go` `fastapi` `express`
**data** &nbsp;`postgresql` `mongodb` `redis` `duckdb`
**infra** &nbsp;`docker` `kubernetes` `cuda` `linux`
