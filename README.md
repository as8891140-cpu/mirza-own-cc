# Mirza Own CC — Personal AI Video Studio

A mobile-friendly, static web interface for text-to-video and image-to-video workflows.

## Run it
Open `index.html` in a browser, or publish the repository with GitHub Pages.

## Publish with GitHub Pages
1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**, then Save.
5. Wait for GitHub Pages to provide the site URL.
 
## Connect a video provider
Open the app's Provider settings and enter a compatible HTTPS API endpoint and (if required) API key. The app sends a JSON POST body with:
- `task`: `text` or `image`
- `prompt`
- `image_data_url`: image data URL for image-to-video, otherwise null
- `duration_seconds`
- `aspect_ratio`

The endpoint must allow browser CORS requests and return JSON containing `video_url`, `output_url`, or `url` for immediate playback. Providers that return asynchronous job IDs need their own status/result polling integration.

## Important limitations
- This repository contains the frontend only; it does not include a video-generation model or hosted inference server.
- No paid provider, API credits, or subscription are bundled. A genuinely free generation service cannot be guaranteed; provider quotas, access, and costs are controlled by that provider.
- Provider keys are saved in this browser's local storage. Use this only on a trusted personal device. Do not publish secrets in source code.
- Realistic avatar creation, voice generation, and chat are not implemented in this frontend yet.

## Files
- `index.html` — complete responsive app interface and provider connection UI.
