# Learning log

## Phase 0: Setup
- **Problem:** n8n's OpenAI credential test failed with "403 Forbidden".
- **Cause:** The API key had restricted permissions without access to list models.
- **Fix:** Added Models: Read (+ the exact permissions that worked).
- **Lesson:** "Forbidden" means the key is valid but not allowed to do this. "Unauthorized" means the key itself is wrong.