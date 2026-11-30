# IPIP Big-Five assessment for Ghost

`ipip-embed.html` is a self-contained, 50-item Big-Five personality assessment
(IPIP Big-Five Factor Markers, Goldberg 1992; public-domain items from https://ipip.ori.org/),
styled to match the BUS ADM 742 title card (black, pink rules, heavy white type).

## Add it to a Ghost post or page

1. In the Ghost editor, type `/html` (or click **+** → **HTML**) to insert an HTML card.
2. Paste the **entire** contents of `ipip-embed.html` into the card.
3. Publish. Preview the live page; the editor preview does not run scripts.

Everything is scoped under `#ipip-app`, so your Ghost theme's styles won't break it,
and it won't restyle the rest of your site. Use it **once per page**.

### Alternative: iframe

If you host this repo on GitHub Pages, you can embed it instead with:

```html
<iframe src="https://YOUR-PAGES-URL/ipip/ipip-embed.html" style="width:100%;height:900px;border:0" loading="lazy"></iframe>
```

## Customising

- **Colours/fonts:** edit the `--ipip-*` variables at the top of the `<style>` block.
- **Copy:** the trait descriptions live in the `TRAITS` array and the marketing styles in the `MARKETING` array in the script.
- **Capturing results:** when someone finishes, the widget fires an `ipip:complete` DOM event
  with `{ traits: [{ trait, score, raw, band }], marketing: [{ style, strength }] }` (marketing ranked strongest first). You can listen for it to send results to
  analytics or a form, e.g.
  `document.addEventListener('ipip:complete', e => console.log(e.detail))`.

## Scoring

Each trait has 10 items answered 1–5 (reverse-keyed items flipped), giving 10–50 raw.
The displayed 0–100 score is `(raw − 10) / 40 × 100`; under 40 = Low, over 60 = High.
These are **not** population percentiles. Answers are saved only in the visitor's browser
(localStorage) so they can resume; nothing is sent to a server.
