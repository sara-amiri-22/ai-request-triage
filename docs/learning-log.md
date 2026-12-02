# Learning log

## Phase 0: Setup
- **Problem 1:** n8n's OpenAI credential test failed with "403 Forbidden".
- **Cause:** The API key had restricted permissions without access to list models.
- **Fix:** Added Models: Read (+ the exact permissions that worked).
- **Lesson:** "Forbidden" means the key is valid but not allowed to do this. "Unauthorized" means the key itself is wrong.

- **Problem 2:** `git push` asked for an SSH passphrase I'd forgotten.
- **Cause:** The repo was connected over SSH with an old passphrase-protected key.
- **Fix:** Switched to HTTPS with `git remote set-url` and `gh auth setup-git`.
- **Lesson:** A forgotten SSH passphrase can't be recovered, so use a different way to connect.