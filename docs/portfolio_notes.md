# Portfolio presentation notes

## One-line pitch

I built an observable incident-triage copilot that combines supervised learning, retrieval-augmented generation, safety controls, and end-to-end evaluation.

## Interview talking points

### What I owned

- Designed the modular architecture and provider interfaces
- Generated privacy-safe synthetic incident data
- Trained and evaluated the incident classifier
- Implemented retrieval, citations, guardrails, API endpoints, and dashboard
- Added quality gates and CI tests

### Main engineering tradeoff

A fully managed Bedrock workflow is convenient, but it can hide intermediate evidence and requires cloud access. I separated retrieval, generation, and guardrail stages and added local implementations so every component can be tested independently.

### What to improve next

- Replace synthetic incidents with an anonymized public help-desk dataset
- Add severity prediction as a trained model
- Add reranking and hybrid retrieval
- Track experiments and traces in MLflow
- Add PostgreSQL audit storage and role-based access
- Deploy with AWS App Runner or ECS and infrastructure as code
