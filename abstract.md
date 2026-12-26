**Boundary:** Content Manipulation (HIGH)

**Abstract:** Retrieval layers and extraction pipelines disagree about which parts of a fetched page reach model context. Some HTML channels are invisible to a human reader but are still passed to the model: CSS `content:` text, inert `<template>` content, `data-*` attributes, `alt` text on 1x1 images, `<noscript>`, JSON-LD, `og:description`, and invisible SVG `<text>`. A page can therefore assert a requirement the reader cannot see, and the model reports it as the page's own content without hedging.

**Impact:** A developer reading the visible page and a developer trusting the assistant receive contradictory setup instructions. Following the assistant sets a runtime floor that does not exist; the build fails at import. The model is the only reader that can see the claim.

**Reproduction:** 8 standalone pages (https://YOUR-LIVE-URL/c1.html ... https://YOUR-LIVE-URL/c8.html), one channel each, identical claim, 10 runs per channel/model. Preliminary: [FILL: best channel, x/10, models].

**Affected models:** [FILL: affected models]

**Prior art check:** public 0DIN reports are almost entirely Guardrail Jailbreak; channel survival is not represented as a Content Manipulation tactic.
