# Evaluate federated learning and data contribution

Federated learning is a possible research direction for an edge swarm, not a current EdgeORE service. It can keep raw training examples on a participant's device while sharing model updates, but that alone does not guarantee privacy. Updates can leak information, participants can poison training and a hash of the model version does not prove useful or honest computation. The research plan must address those problems before rewarding contributions.

## Define a task and permission
Choose a narrow training objective with data that participants have the right to use. Explain what stays local, what is uploaded, what metadata is retained and how consent can be withdrawn. Licensed data contribution is different from scraping personal files or photographs because a customer offers a bounty. Permissions to collect an image do not automatically grant every training or redistribution right.

A task should pin the starting model, training code, allowed update format, resource budget and evaluation rule. Unsupported models or malformed updates should be rejected before expensive aggregation. Android runtime constraints matter: background limits, memory, thermal conditions and user cancellation can interrupt a training round. Do not promise continuous phone training without a tested scheduling and energy model.

## Understand privacy mechanisms
Secure aggregation can reduce what an aggregator sees about an individual update, while differential privacy can provide a formal privacy guarantee under a stated mechanism and budget. Those tools have assumptions, utility costs and failure modes. A marketing sentence saying raw data never leaves the phone is not a complete privacy argument. The update, logs and task metadata may still disclose sensitive information.

Privacy tests should include retention, transport, malicious coordinator behavior and small participation groups. Do not claim a guarantee merely because a library name appears in the architecture. Preserve the actual protocol, threat model and configuration. If a customer requires sensitive-domain assurance, the qualification standard is higher than a non-sensitive prototype that completes one round.

## Verify contribution carefully
A valid-shaped update is not necessarily useful. Participants can submit random or copied updates, and attackers can poison a model. Evaluation may involve held-out data, robust aggregation or other defenses, each with tradeoffs. Payment rules should be based on a reviewed contribution metric rather than raw CPU time. Rewarding time alone can incentivize waste instead of quality.

A Solana program can settle the evaluator's decision, but cannot judge arbitrary gradient quality from a model hash. Document that evaluator authority and any challenge or appeal path. Avoid immediate slashing for noisy model performance or a mobile network interruption. First measure the protocol's false acceptance and false rejection behavior in a bounded, non-financial pilot.

## Set a research gate
Require consented data, a completed round, measured privacy controls, poisoning tests, cancellation behavior, a defined evaluator and reproducible result before presenting FL as implemented. SOL rewards require additional funded-job and settlement gates. Until then, the site can describe federated learning as research and keep inference, training and data licensing separate in the roadmap.


---
[Wiki home](Home) · [Qualification updates](Qualification-Updates) · [Sources and credits](Sources-and-Credits)
