# Teleschnecke AI Endpoint

The production backend is deployed at:

`https://teleschnecke-api.vercel.app`

The Expo app reads `EXPO_PUBLIC_TELESCHNECKE_API_URL` at build time. The EAS preview and production profiles are configured with this URL.

Endpoint:
`POST https://teleschnecke-api.vercel.app/api/generate-avatar`

Required server environment variable:
`OPENAI_API_KEY` — must be added to the Vercel project. The API key is not stored in the mobile app.

The endpoint is deployed, but image generation remains unavailable until `OPENAI_API_KEY` is configured. Do not enable unrestricted public use before adding suitable authentication, rate limiting, and cost controls.
