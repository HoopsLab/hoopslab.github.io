# hoopslab.github.io

The public landing site for [HoopsLab](https://github.com/HoopsLab) —
served at **https://hoopslab.github.io/**.

A single self-contained `index.html`: no build step, no framework, no
external requests. Fonts are vendored (SIL OFL) and the mark is inline
SVG, so the page renders identically offline and leaks no third-party
requests from visitors.

## What may appear on this page

This is the only public-facing description of the product, so it carries
a hard rule:

- **No customer, partner or athlete is named**, and no footage, handle or
  likeness appears, without their written consent for that specific use.
- **No statistic derived from anyone's footage.** The example readout is
  illustrative and labelled as such by context — it describes the shape
  of the output, not a real person's session.
- **No claim the product cannot currently support.** The status line says
  in development because that is what is true.

If a change would break any of those, it does not ship here.

## Editing

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

Design tokens, logo geometry and voice rules come from
[HoopsLab/brand](https://github.com/HoopsLab/brand); keep them in sync
rather than diverging.
