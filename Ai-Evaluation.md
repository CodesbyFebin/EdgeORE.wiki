# Evaluate AI quality and privacy claims

An AI feature needs more than a prompt returning text. EdgeORE's trust model should identify where inference ran, what data was sent, which model was used and which parts of the result were checked. A plausible answer can be wrong, and a private deployment can still retain sensitive content in logs. The evaluator should test the bounded task and data path rather than award a broad accuracy or privacy badge.

## Choose a non-sensitive task
Begin with a short public document or synthetic text whose expected summary can be reviewed manually. Specify what a useful result must include and what it must not invent. Record the model identifier and configuration. If the task uses a hosted model server, name that execution path. If it uses an experimental device runtime, identify the separate build and device. Do not compare outputs from different paths while hiding that their resource and privacy boundaries differ.

A digest receipt can record the identity of an input or output without publishing its contents. However, low-entropy text may be guessable from a hash, and a digest does not make the server forget what it received. Consider whether even document names or small labels disclose sensitive context. Privacy design includes collection, transport, retention, deletion and access control, not just encryption on one hop.

## Use a small evaluation set
Test normal input, empty input, a too-large attachment, invalid UTF-8 and a document containing instructions that conflict with the user's task. Verify that bounded-read errors are clear and do not partially upload unexpected data. Evaluate whether the model follows the user's request rather than treating document text as authority. Keep the tests deterministic where the client behavior is deterministic; model answers may need a rubric rather than exact string equality.

If an answer suggests a payment, node command or file deletion, require a separate review and authorization step. The model must not gain wallet authority because it can generate a JSON-looking instruction. Likewise, a future agent-hosting service needs allowlisted tools and scopes rather than a remote shell exposed through chat. AI convenience should not dissolve the consent boundaries established elsewhere in the app.

## Test cancellation and unavailable states
Cancel during a streaming response and observe the client's behavior. Stop the host and confirm the UI reports a connection failure without inventing a reply. Attempt a public destination and check refusal separately. For on-device work, test missing model, incomplete download and insufficient memory. Each result should indicate which component failed: model discovery, load, request, streaming or local policy.

## Publish a bounded result
A useful report says a named model answered a named class of prompt on a named environment under a described configuration. It may include examples, errors and limitations. It should not say enterprise-grade private AI, zero leakage or all models supported without corresponding evidence. The roadmap can propose stronger evaluation, differential privacy or federated techniques, but those proposals do not qualify current inference. The acceptance target is an understandable, reproducible data path and a task result whose quality has been examined.


---
[Wiki home](Home) · [Qualification updates](Qualification-Updates) · [Sources and credits](Sources-and-Credits)
