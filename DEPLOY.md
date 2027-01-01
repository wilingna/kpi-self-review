# Put it on your own site

It's one HTML file. No server. Everyone uses their own API key, and the browser talks to the AI provider directly.

## GitHub Pages

1. Fork this repo
2. Go to **Settings → Pages**, choose `Deploy from a branch`, then `main` and `/ (root)`
3. Wait a minute or two, then open `https://your-name.github.io/kpi-self-review/`

## Change the model

Edit `OPENROUTER_MODEL` or `ANTHROPIC_MODEL` in `index.html`.

## If you used the old Cloudflare Worker

Early versions came with a relay server that had no login. Anyone who found the address could spend your key. If you deployed it, turn it off and replace the key.
