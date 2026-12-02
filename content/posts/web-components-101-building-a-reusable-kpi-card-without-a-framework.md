---
title: "Web Components 101: Building a Reusable KPI Card Without a Framework"
date: "2026-12-02"
tags: ["web-development", "javascript", "beginner"]
excerpt: "A native browser feature lets you build a reusable stat tile with its own encapsulated styling, no React or build step required."
---

Every data dashboard needs the same small widget over and over: a stat tile showing a number, a label, and maybe a trend arrow. Reaching for React to get a reusable component is one option, but the browser already has a native way to do this — Web Components — and it works in a plain HTML file with no framework and no build step.

**1. A custom element is just a class that extends `HTMLElement`.** You register it with a hyphenated tag name (required, so the browser can tell it apart from a real HTML tag), and from then on `<kpi-card>` is a real element you can drop anywhere in your markup.
```javascript
class KpiCard extends HTMLElement {
  connectedCallback() {
    const value = this.getAttribute("value");
    const label = this.getAttribute("label");
    this.innerHTML = `
      <div class="kpi-card">
        <div class="kpi-value">${value}</div>
        <div class="kpi-label">${label}</div>
      </div>
    `;
  }
}
customElements.define("kpi-card", KpiCard);
```

**2. `connectedCallback` runs when the element is actually inserted into the page.** It's the Web Components equivalent of a React component's render — this is where you read attributes and build the element's content, rather than in the constructor, which runs too early to safely touch the DOM.

**3. Attributes are how you pass data in, the same way props work in React.** Anything you set in HTML is readable with `getAttribute`, which means a KPI card is reusable just by changing the markup — no JavaScript call required per instance.
```html
<kpi-card value="$482K" label="Revenue This Month"></kpi-card>
<kpi-card value="12.4%" label="Churn Rate"></kpi-card>
```

**4. Shadow DOM gives you real style encapsulation, which is the actual advantage over a plain HTML template.** Attaching a shadow root means CSS you write inside the component can't leak out and clash with the rest of your page's styles, and the page's global CSS can't accidentally override your component either.
```javascript
connectedCallback() {
  const shadow = this.attachShadow({ mode: "open" });
  shadow.innerHTML = `
    <style>
      .kpi-value { font-size: 2rem; font-weight: 700; }
      .kpi-label { color: #666; font-size: 0.875rem; }
    </style>
    <div class="kpi-value">${this.getAttribute("value")}</div>
    <div class="kpi-label">${this.getAttribute("label")}</div>
  `;
}
```

**5. `attributeChangedCallback` keeps the card live if the underlying number updates.** List the attributes you care about in a static `observedAttributes` getter, and the callback fires automatically whenever one changes — useful if a card's value refreshes on a polling interval or after a filter changes.
```javascript
static get observedAttributes() { return ["value"]; }
attributeChangedCallback(name, oldValue, newValue) {
  if (name === "value") this.render();
}
```

**6. This isn't an either/or against React.** A custom element works inside a React app, a plain HTML page, or a static site generator just as easily, because it's a real DOM element rather than something that needs a specific framework's runtime to interpret it. That portability is the main reason to reach for one: a KPI card built this way can be copy-pasted into any future project, framework included or not.

For a handful of small, self-contained widgets — stat tiles, badges, a simple tooltip — Web Components get you most of what a component library gives you, using only what the browser already ships.
