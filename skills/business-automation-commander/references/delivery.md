# Delivery guidance

Adapt these checks to the system and its agreed scope. Document its owner, triggers, inputs, decisions, outputs, integrations, access boundaries, failure handling, observability, cost assumptions, and support contacts. Record versions and the deployment and rollback procedure where applicable.

For inbound webhooks, follow the provider's current signature requirements; verify original payloads where required and account for replays and duplicate events. Document which actions require human review. Choose client isolation and hosting based on the threat model; separate projects on a shared privileged host are not a complete security boundary.

For systems needing backups, cover databases, uploads, configuration, and keys. Record the actual backup format, encryption, retention, restoration prerequisites, and a test result. Do not promise recovery time or claim a backup is restorable without evidence. Sanitize workflow exports and example configuration before handover.
