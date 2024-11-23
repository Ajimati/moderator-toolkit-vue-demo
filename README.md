# Forum Moderator Toolkit

A toolkit page for moderators handling sock puppets and scam accounts.

## Quick start

1. `npm install`
2. Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
3. `npm run dev`

```bash
npm run dev
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- With SSR (Nuxt) wrap the component in `<ClientOnly>`.

## The embed

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Elsewhere

Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## License

MIT
