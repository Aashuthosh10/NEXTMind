<!-- dda4315e-6880-4b64-ba78-aebab7994dea 8bf355e3-3099-4bf7-8369-ecc2ec01df03 -->
# Plan: Gemini 2.5 Flash Integration (Server-proxied)

- Goal: Use your provided API key with Gemini 2.5 Flash for the AI tab (and floating widget), while preserving the current local FAQ fallback if the API fails. No API key in browser.

### Steps

1. Configure API Key and Model

- Add `GEMINI_API_KEY` to the Nextcloud container env (not committed): set to the key you provided.
- In `final_nextmind/next_cloud/my-nextcloud-app/lib/Controller/ChatController.php`, default model to `gemini-2.5-flash` (from current request param or default) and read the key strictly from env.
- Keep existing fallback answer path when API is down or returns an error.

2. Harden Server Proxy

- In `ChatController::gemini`:
- Ensure request body parsing and content-type headers are correct.
- Keep `generationConfig` sane defaults (temperature ~0.6, topK 40, topP 0.95, maxOutputTokens 1024).
- Tighten error handling: catch curl errors, non-2xx, and empty candidates; return `{ ok: true, data: { text: <fallback> } }` instead of hard errors.
- Add small rate-limit backoff (single retry on 429) to reduce transient failures.

3. Keep UI Fallback (unchanged behavior)

- In `final_nextmind/next_cloud/my-nextcloud-app/js/components/AiChat.vue`:
- Continue posting to `/index.php/apps/my-nextcloud-app/ai/gemini`.
- On error/non-OK, show the existing FAQ/local fallback answer (already present); ensure the error path triggers it.
- Keep alignment/layout styles as currently fixed.

4. Floating Widget Integration

- In `final_nextmind/next_cloud/next-_cloud/src/dashboard.js` (or the floating AI entry file used):
- Call the same proxy endpoint (`/index.php/apps/my-nextcloud-app/ai/gemini`) when AI tab/send is used, mirroring `AiChat.vue` behavior.
- Reuse the same error→fallback logic and minimal typing indicator.

5. Tests / Verification

- Health-check endpoint: `GET /index.php/apps/my-nextcloud-app/ai/ping` returns `{ ok: true }`.
- cURL test (host): `curl -s -X POST -H 'Content-Type: application/json' http://localhost:8080/index.php/apps/my-nextcloud-app/ai/gemini -d '{"q":"Say hello"}'` → returns `{ ok: true, data: { text: "..." } }`.
- UI test: AI tab answers arbitrary prompts (general knowledge + Nextcloud queries). With network disabled to Google, confirm the FAQ fallback still shows.

6. Build & Restart

- Rebuild frontend bundles for `my-nextcloud-app` and `next-_cloud`.
- Restart Nextcloud container (to load the env var) and validate logs are clean (no PHP/curl errors).

### Notes

- The API key will be read from the environment only (not committed). If desired, we can create a small app config page in Nextcloud to store it securely, but that’s out of scope for this pass.
- The plan avoids exposing the key in any JS bundle and keeps browser calls authenticated to your server only.

### To-dos

- [ ] Set GEMINI_API_KEY in Nextcloud container and restart
- [ ] Update ChatController::gemini to default model=gemini-2.5-flash and harden error handling
- [ ] Ensure AiChat.vue keeps FAQ fallback on proxy failure
- [ ] Wire floating widget AI send to the same /ai/gemini endpoint with fallback
- [ ] Build bundles and restart containers; verify logs are clean
- [ ] Run ping, curl test, and UI tests for arbitrary prompts