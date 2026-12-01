# Feather 2.9.1 — unofficial experimental build

Based on upstream PR #726, commit `98af5e83bc2f26c763e86f8dcf932f6d9405dd3b` (self-signed localhost TLS). This is not an official release or a verified mobile-data/iOS 27.2 fix. No additional networking changes are claimed. Local root CA trust may be required: only trust the locally generated certificate if you understand its implications; remove it when no longer needed. Build artifacts need your own valid iOS signing credentials. Never upload signing secrets to this repository.
