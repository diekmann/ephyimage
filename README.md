# EphyImage

Simple privacy-aware image generation.

Similar to:
https://openrouter.ai/microsoft/mai-image-2.7-flash?output_modalities=image

OpenRouter accepts CORS requests from the browser, so everything stays in the browser.

Zero-Data-Retention is explicitly enabled in the request and the image is never uploaded, but ephemerally sent to us as base64.
If you also enabled ZDR in your OpenRouter account, only few compatible models show up.

API Key is provided via the browser.

One-shot vibe-coded with GLM 5.4.