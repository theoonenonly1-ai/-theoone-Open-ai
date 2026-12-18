# Teleschnecke AI Backend – Betreiberzugang

## Access policy

Teleschnecke's paid image-generation endpoint is **not a public service**. Only the owner/operator may use it during development. Public customer access, self-registration, shared app-wide secrets, and anonymous generation are disabled.

The endpoint now fails closed:
- If `TELESCHNECKE_API_TOKEN` is missing, requests receive HTTP 503 and no image generation is performed.
- If the supplied operator token does not match, requests receive HTTP 401.
- `OPENAI_API_KEY` stays server-side only and is never shipped in the app.

## Required server environment variables

- `TELESCHNECKE_API_TOKEN` — temporary private operator gate. Do not embed this token in a publicly distributed mobile app; mobile binaries can be inspected. Replace this temporary gate with owner login and short-lived signed sessions before installing the app on other people's devices.
- `OPENAI_API_KEY` — OpenAI key stored only in Vercel.

## Endpoint

POST `/api/generate-avatar`

JSON body:

```json
{
  "imageDataUrl": "data:image/jpeg;base64,...",
  "style": "klassisch",
  "expression": "freundlich",
  "eyes": "klassisch",
  "accessory": "keins",
  "shellColor": "#3569B8",
  "bodyColor": "#E7B889",
  "customPrompt": ""
}
```

The server sends the selected photo to OpenAI's image editing endpoint and returns a generated image data URL only after successful authorization.

## Commercial rollout

Later customer accounts must be explicitly provisioned by the operator. No public sign-up, anonymous use, or unlimited customer API access. Add per-account quotas, billing/subscription checks, rate limits, audit logs and a kill switch before commercial launch.

## Privacy

This is a cloud-AI feature. When generation is explicitly requested, the selected photo is transmitted to the backend and OpenAI. Update privacy disclosures and retention/deletion handling before public release.
