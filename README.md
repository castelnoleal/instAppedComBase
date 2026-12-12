# instApped Community Data

Private encrypted data repository for instApped Community.

## Rules
- Keep this repository **Private**.
- Never publish, mirror, or make a public fork of this repository.
- Do not commit plaintext personal data, passwords, API tokens, or encryption keys.
- Records are written by the Cloudflare Worker as individually AES-256-GCM-encrypted JSON files.
- Do not manually edit encrypted record files. Use the Worker API.
- GitHub commit history provides version history, but maintain separate backups.

## Data collections
- `data/profiles/`
- `data/apps/`
- `data/test_requests/`
- `data/feedback/`
- `data/app_comments/`
- `data/notifications/`

The Cloudflare Worker is the only intended application client. Browser clients must never access this repository directly.
