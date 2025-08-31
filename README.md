# BrickLink Proxy (Vercel)

Secure proxy for BrickLink Store API (OAuth 1.0a). Keeps your keys server-side.

## Deploy
1. Create a Vercel project from this folder.
2. Add env vars: BL_CONSUMER_KEY, BL_CONSUMER_SECRET, BL_TOKEN_VALUE, BL_TOKEN_SECRET
3. Deploy.
4. Test: https://<your-app>.vercel.app/api/bricklink/colors

## Use from Client
- Host `client/index.html` in the same Vercel project (place under `public/`), or
- Change `BL_COLORS_ENDPOINT` in `index.html` to your full Vercel URL.
