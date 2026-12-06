# Hypernova vs Propr payouts

A single-page comparison of lifetime and 30-day USDC paid out by Hypernova and Propr. Data is loaded in the browser from [https://onchainprops.xyz/payouts.json](https://onchainprops.xyz/payouts.json).

`index.html` is self-contained (inline CSS and JavaScript, no build step).

## Run locally

```bash
python3 -m http.server 8080
```

Open http://localhost:8080/

## GitHub Pages

In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**. Choose branch `main` and folder `/ (root)`, then save.

Expected site: https://genkisudo.github.io/hypernova_viz_test/

The payouts feed responds with `Access-Control-Allow-Origin: *`, so a page on GitHub Pages can fetch it directly.
