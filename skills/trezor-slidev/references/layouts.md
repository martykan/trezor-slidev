# Slide Layout Templates

Copy-pasteable HTML+CSS templates for each slide layout type. Adapt content and class names as needed.

## Table of Contents
1. [Cover](#1-cover)
2. [Chat Bubbles](#2-chat-bubbles)
3. [Code Block + Bullets](#3-code-block--bullets)
4. [Icon Grid (2x2)](#4-icon-grid-2x2)
5. [Two-Column (text + image)](#5-two-column-text--image)
6. [Pros/Cons List](#6-proscons-list)
7. [Comparison (Today → Tomorrow)](#7-comparison-today--tomorrow)
8. [Spectrum Visualization](#8-spectrum-visualization)
9. [Architecture Diagram](#9-architecture-diagram)
10. [Vertical Stack](#10-vertical-stack)
11. [Closing](#11-closing)

---

## 1. Cover

Full-width hero with logo, large multi-line title, metadata row, and decorative illustration.

```html
<div class="cover">
  <div class="cover-content">
    <img src="/brand-assets/trezor-main-logo-white-rgb.svg" class="logo" />
    <h1>LINE ONE<br/>LINE TWO<br/>LINE <span class="green">THREE</span></h1>
    <div class="cover-meta">
      <span>EVENT NAME 2026</span>
      <span class="sep">/</span>
      <span>SPEAKER NAME</span>
    </div>
  </div>
  <div class="cover-illo">
    <img src="/illo/Trezor_Illustration_General_01.svg" />
  </div>
</div>

<style>
.cover {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 100%;
  padding-left: 3rem;
  padding-right: 2rem;
}
.cover-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.cover .logo { width: 160px; margin-bottom: 2.5rem; }
.cover h1 {
  font-size: 4rem !important;
  font-weight: 900 !important;
  line-height: 0.95 !important;
  letter-spacing: -0.04em !important;
  color: #fff !important;
  text-transform: uppercase !important;
  margin: 0 !important;
}
.cover .green { color: #60e198; }
.cover-meta {
  margin-top: 2rem;
  display: flex;
  gap: 0.8rem;
  font-size: 0.85rem;
  font-weight: 700;
  color: rgba(255,255,255,0.5);
  letter-spacing: 0.1em;
  text-transform: uppercase;
}
.cover-meta .sep { color: #60e198; }
.cover-illo {
  position: absolute;
  right: 2rem;
  top: 50%;
  transform: translateY(-50%);
  width: 420px;
  opacity: 0.8;
}
.cover-illo img { width: 100%; }
</style>
```

---

## 2. Chat Bubbles

Conversational layout with user and agent message bubbles. Good for storytelling openers.

```html
<div class="chat-slide">
  <div class="chat-bubbles">
    <div class="chat-msg user-bubble">
      <span class="chat-text">User message goes here.</span>
    </div>
    <div v-click class="chat-msg agent-bubble">
      <span class="chat-text">Agent response goes here.</span>
    </div>
    <v-click>
    <div class="chat-msg user-bubble">
      <span class="chat-text">Follow-up message.</span>
    </div>
    </v-click>
  </div>
</div>

<style>
.chat-slide {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  padding: 0 2rem;
}
.chat-bubbles {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 600px;
  width: 100%;
}
.chat-msg { display: flex; }
.user-bubble { justify-content: flex-start; }
.agent-bubble { justify-content: flex-end; }
.user-bubble .chat-text {
  background: #1a1a1a;
  color: rgba(255,255,255,0.85);
  padding: 0.9rem 1.3rem;
  border-radius: 18px 18px 18px 4px;
  font-size: 1.15rem;
  max-width: 85%;
  line-height: 1.5;
}
.agent-bubble .chat-text {
  background: rgba(96, 225, 152, 0.15);
  color: rgba(255,255,255,0.85);
  padding: 0.9rem 1.3rem;
  border-radius: 18px 18px 4px 18px;
  font-size: 1.15rem;
  max-width: 85%;
  line-height: 1.5;
}
</style>
```

---

## 3. Code Block + Bullets

Shows a code/config file with an arrow, callout box, and bullet points.

```html
# Slide title<br/>goes here

<div class="env-row">
  <div class="env-block">
    <div class="env-bar">.env</div>
    <div class="env-code">
      <span class="k">VARIABLE</span><span class="eq">=</span><span class="v">value...</span>
    </div>
  </div>
  <img v-click="1" src="/illo/ht_arrow_long_01.svg" class="env-arrow" />
</div>

<div v-click="1" class="callout">
  Main insight or observation about the code above.
</div>

<v-clicks>

- First bullet point with **emphasis**
- Second bullet point
- Third bullet point

</v-clicks>

<style>
.env-block {
  background: #0a0a0a;
  border-radius: 12px;
  overflow: hidden;
  max-width: 520px;
  font-family: 'SF Mono', 'Fira Code', monospace !important;
}
.env-bar {
  background: #1a1a1a;
  padding: 0.5rem 1.2rem;
  font-size: 0.75rem;
  color: rgba(255,255,255,0.4);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.env-code { padding: 1rem 1.2rem; font-size: 0.9rem; line-height: 1.8; }
.env-code .k { color: #60e198; font-weight: 700; }
.env-code .eq { color: rgba(255,255,255,0.3); }
.env-code .v { color: rgba(255,255,255,0.6); }
.env-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin: 1.2rem 0;
}
.env-arrow {
  width: 200px;
  opacity: 0.45;
  transform: rotate(120deg);
  flex-shrink: 0;
}
.callout {
  background: rgba(96, 225, 152, 0.1);
  border-radius: 12px;
  padding: 1rem 1.5rem;
  margin: 1rem 0;
  font-size: 0.95rem;
}
</style>
```

---

## 4. Icon Grid (2x2)

Grid of cards with icons and descriptions. Good for listing threats, features, or categories.

```html
# Slide title<br/>goes here

<div class="grid">
  <div v-click class="grid-card">
    <img src="/brand-assets/Icons/Fill/Siren.svg" class="grid-icon" />
    <div>
      <div class="grid-label">Card Title</div>
      <div class="grid-desc">Description text explaining this item.</div>
    </div>
  </div>
  <!-- Repeat for each card -->
</div>

<v-click>
<div class="callout-bold">
  Bottom callout with <strong>key takeaway</strong>.
</div>
</v-click>

<style>
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.7rem;
  margin-top: 1rem;
}
.grid-card {
  background: #1a1a1a;
  border-radius: 12px;
  padding: 1rem 1.2rem;
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
}
.grid-icon {
  width: 28px;
  height: 28px;
  flex-shrink: 0;
  margin-top: 0.1rem;
  filter: invert(82%) sepia(28%) saturate(618%) hue-rotate(93deg) brightness(97%) contrast(91%);
}
.grid-label {
  font-weight: 800;
  font-size: 1rem;
  color: #fff;
  margin-bottom: 0.3rem;
  text-transform: uppercase;
  letter-spacing: 0.02em;
}
.grid-desc {
  color: rgba(255,255,255,0.5);
  font-size: 0.85rem;
  line-height: 1.4;
}
.callout-bold {
  background: rgba(96, 225, 152, 0.1);
  border-radius: 12px;
  padding: 1rem 1.5rem;
  text-align: center;
  margin-top: 1rem;
  font-size: 1.05rem;
}
</style>
```

---

## 5. Two-Column (text + image)

Left column with icon+text rows, right column with device image or illustration.

```html
# Slide title<br/>goes here

<div class="two-col">
  <div class="col-left">
    <div v-click class="point">
      <img src="/brand-assets/Icons/Fill/Shield.svg" class="point-icon" />
      <div>
        <div class="point-title">Point Title</div>
        <div class="point-desc">Description of this point.</div>
      </div>
    </div>
    <!-- Repeat for each point -->
  </div>
  <div class="col-right">
    <img src="/brand-assets/ts7_render_3.png" class="device" />
  </div>
</div>

<style>
.two-col {
  display: flex;
  gap: 2rem;
  margin-top: 0.5rem;
  align-items: center;
}
.col-left { flex: 1; display: flex; flex-direction: column; gap: 0.6rem; }
.col-right { width: 360px; flex-shrink: 0; }
.device { width: 100%; }
.point {
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
  background: #1a1a1a;
  border-radius: 12px;
  padding: 0.8rem 1rem;
}
.point-icon {
  width: 26px;
  height: 26px;
  flex-shrink: 0;
  margin-top: 0.1rem;
  filter: invert(82%) sepia(28%) saturate(618%) hue-rotate(93deg) brightness(97%) contrast(91%);
}
.point-title {
  font-weight: 800;
  font-size: 0.95rem;
  color: #fff;
  text-transform: uppercase;
  letter-spacing: 0.02em;
}
.point-desc {
  color: rgba(255,255,255,0.5);
  font-size: 0.8rem;
  line-height: 1.4;
  margin-top: 0.15rem;
}
</style>
```

---

## 6. Pros/Cons List

Checklist with green pros and gray cons, plus a side illustration and bottom callout.

```html
# Slide title<br/>goes here

<div class="pc-layout">
  <div class="pc-text">
    <h2>Question or statement?</h2>
    <v-clicks>
      <div class="pro">Pro item description</div>
      <div class="pro">Another pro</div>
      <div class="con">Con item description</div>
      <div class="con">Another con</div>
    </v-clicks>
  </div>
  <div class="pc-illo">
    <img src="/illo/Trezor_Illustration_General_07.svg" />
  </div>
</div>

<v-click>
<div class="callout">
  <strong>Key insight</strong> — summary statement about the tradeoff.
</div>
</v-click>

<style>
.pc-layout { display: flex; align-items: center; gap: 2rem; margin-top: 0.3rem; }
.pc-text { flex: 1; }
.pc-illo { width: 300px; flex-shrink: 0; opacity: 0.7; }
.pc-illo img { width: 100%; }
.pc-text h2 { font-size: 1.3rem !important; margin-bottom: 1rem; line-height: 1.2; }
.pro, .con { padding: 0.3rem 0; font-size: 0.95rem; }
.pro::before { content: "✓  "; color: #60e198; font-weight: 900; }
.con::before { content: "✗  "; color: rgba(255,255,255,0.4); font-weight: 900; }
.con { color: rgba(255,255,255,0.6); }
.callout {
  background: rgba(96, 225, 152, 0.1);
  border-radius: 12px;
  padding: 1rem 1.5rem;
  margin: 1rem 0;
  font-size: 0.95rem;
}
</style>
```

---

## 7. Comparison (Today → Tomorrow)

Side-by-side cards with a decorative arrow between them.

```html
# Slide title<br/>goes here

<div class="compare">
  <div v-click class="compare-col">
    <div class="compare-label">TODAY</div>
    <div class="compare-card">
      <div class="compare-item">Current state item 1</div>
      <div class="compare-item">Current state item 2</div>
    </div>
  </div>
  <div v-click class="compare-arrow">
    <img src="/illo/ht_arrow_long_08.svg" class="arrow-img" />
  </div>
  <div v-click class="compare-col">
    <div class="compare-label tomorrow">TOMORROW</div>
    <div class="compare-card highlight">
      <div class="compare-item"><strong>Future state item 1</strong></div>
      <div class="compare-item">Future state item 2</div>
    </div>
  </div>
</div>

<style>
.compare { display: flex; align-items: center; gap: 1rem; margin-top: 1.5rem; }
.compare-col { flex: 1; }
.compare-label {
  font-weight: 900;
  font-size: 0.8rem;
  color: rgba(255,255,255,0.4);
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 0.6rem;
}
.compare-label.tomorrow { color: #60e198; }
.compare-card { background: #1a1a1a; border-radius: 12px; padding: 1.2rem; }
.compare-card.highlight { background: rgba(96, 225, 152, 0.1); }
.compare-item {
  font-size: 0.95rem;
  color: rgba(255,255,255,0.6);
  padding: 0.35rem 0;
  line-height: 1.4;
}
.compare-card.highlight .compare-item { color: rgba(255,255,255,0.75); }
.compare-arrow { width: 120px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; }
.arrow-img { width: 100%; opacity: 0.6; }
</style>
```

---

## 8. Spectrum Visualization

Gradient bar with labeled endpoints and a highlighted center sweet spot.

```html
# Slide title<br/>goes here

<div class="spectrum">
  <div class="spectrum-ends">
    <div class="s-end">
      <img src="/brand-assets/Icons/Fill/Key.svg" class="s-icon" />
      <div class="s-label">Left extreme</div>
      <div class="s-sub">Maximum risk</div>
    </div>
    <div class="s-center">
      <div class="s-sweet">SWEET<br/>SPOT</div>
      <img src="/illo/ht_underline_long_03.svg" class="s-underline" />
    </div>
    <div class="s-end">
      <img src="/brand-assets/Icons/Fill/Fingerprint.svg" class="s-icon" />
      <div class="s-label">Right extreme</div>
      <div class="s-sub">Maximum friction</div>
    </div>
  </div>
  <div class="gradient-bar">
    <div class="gradient-dot"></div>
  </div>
</div>

<v-click>
<div class="insight">
  Explanation of the sweet spot and why it matters.
</div>
</v-click>

<style>
.spectrum { margin: 2.5rem auto 0; max-width: 700px; }
.spectrum-ends { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.2rem; }
.s-end { text-align: center; width: 160px; }
.s-icon { width: 36px; height: 36px; margin: 0 auto 0.3rem; display: block; filter: invert(1); }
.s-label { font-weight: 700; font-size: 0.9rem; color: #fff; }
.s-sub { font-size: 0.75rem; color: rgba(255,255,255,0.4); text-transform: uppercase; letter-spacing: 0.08em; margin-top: 0.2rem; }
.s-center { text-align: center; }
.s-underline { width: 240px; height: 30px; margin-top: 0.1rem; opacity: 0.55; }
.s-sweet {
  font-size: 1.6rem;
  font-weight: 900;
  color: #60e198;
  line-height: 1.1;
  letter-spacing: -0.02em;
  text-shadow: 0 0 30px rgba(96, 225, 152, 0.2);
}
.gradient-bar {
  height: 6px;
  border-radius: 3px;
  background: linear-gradient(to right, rgba(255,255,255,0.6), #60e198 50%, rgba(255,255,255,0.2));
  position: relative;
}
.gradient-dot {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #60e198;
  box-shadow: 0 0 20px rgba(96, 225, 152, 0.6);
}
.insight {
  background: rgba(96, 225, 152, 0.1);
  border-radius: 12px;
  padding: 1.2rem 2rem;
  text-align: center;
  margin-top: 2.5rem;
  font-size: 1.15rem;
}
</style>
```

---

## 9. Architecture Diagram

Horizontal flow of connected nodes with info below each.

```html
# Architecture

<div class="dia">
  <div v-click class="dia-col">
    <div class="dia-node bordered">
      <span class="dia-node-label"><img src="/brand-assets/trezor-symbol-white-rgb.svg" class="dia-sym" />Node 1</span>
    </div>
    <div class="dia-info">
      <div class="dia-info-head">Info heading</div>
      <div class="dia-info-item">Detail item 1</div>
      <div class="dia-info-item">Detail item 2</div>
    </div>
  </div>
  <div v-click class="dia-conn">
    <div class="dia-line"></div>
    <div class="dia-conn-label">Connection<br/>label</div>
  </div>
  <div v-click class="dia-col">
    <div class="dia-node highlighted">
      <div class="dia-title green">Node 2</div>
      <div class="dia-sub">Subtitle text</div>
    </div>
    <div class="dia-info">
      <div class="dia-info-head green">Info heading</div>
      <div class="dia-info-item">Detail item</div>
    </div>
  </div>
  <!-- Add more columns and connections as needed -->
</div>

<style>
.dia { display: flex; align-items: flex-start; justify-content: center; margin-top: 3rem; }
.dia-col { display: flex; flex-direction: column; align-items: center; text-align: center; width: 220px; }
.dia-node {
  border-radius: 14px;
  padding: 1.2rem 1.5rem;
  text-align: center;
  width: 100%;
  box-sizing: border-box;
  min-height: 90px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.dia-node.bordered { background: #1a1a1a; border: 2px solid rgba(96,225,152,0.4); }
.dia-node.highlighted { background: rgba(96,225,152,0.1); border: 2px solid rgba(96,225,152,0.5); }
.dia-node.muted { background: #1a1a1a; border: 2px solid rgba(255,255,255,0.15); }
.dia-node-label {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 1.05rem;
  font-weight: 800;
  color: #fff;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.dia-sym { width: 24px; height: 24px; }
.dia-title { font-size: 1.05rem; font-weight: 800; color: #fff; text-transform: uppercase; letter-spacing: 0.04em; }
.dia-title.green { color: #60e198; }
.dia-sub { font-size: 0.6rem; color: rgba(255,255,255,0.3); font-weight: 600; margin-top: 0.2rem; letter-spacing: 0.06em; }
.dia-conn { display: flex; flex-direction: column; align-items: center; width: 80px; flex-shrink: 0; margin-top: 2.2rem; }
.dia-line { width: 100%; height: 2px; background: rgba(96,225,152,0.4); }
.dia-conn-label { font-size: 0.55rem; color: rgba(255,255,255,0.3); font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; margin-top: 0.35rem; line-height: 1.3; text-align: center; }
.dia-info { margin-top: 1.5rem; text-align: center; }
.dia-info-head { font-weight: 800; font-size: 0.85rem; color: rgba(255,255,255,0.7); text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 0.5rem; }
.dia-info-head.green { color: #60e198; }
.dia-info-item { font-size: 0.75rem; color: rgba(255,255,255,0.35); padding: 0.15rem 0; }
</style>
```

---

## 10. Vertical Stack

Stacked layers with colored badges and descriptions. Good for listing standards, protocols, or steps.

```html
# Slide title<br/>goes here

<div class="stack">
  <div v-click class="layer">
    <div class="badge">LABEL-1</div>
    <div>
      <div class="layer-title">Layer Title</div>
      <div class="layer-desc">Description of what this layer does.</div>
    </div>
  </div>
  <!-- Repeat for each layer -->
</div>

<style>
.stack { display: flex; flex-direction: column; gap: 0.6rem; margin-top: 0.8rem; }
.layer {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  padding: 0.8rem 1.2rem;
  background: #1a1a1a;
  border-radius: 12px;
}
.badge {
  background: #60e198;
  color: #062d16;
  font-weight: 900;
  font-size: 0.8rem;
  padding: 0.4rem 0.8rem;
  border-radius: 8px;
  white-space: nowrap;
  min-width: 95px;
  text-align: center;
  letter-spacing: 0.02em;
}
.layer-title { font-weight: 800; font-size: 1rem; color: #fff; }
.layer-desc { font-size: 0.85rem; color: rgba(255,255,255,0.5); margin-top: 0.1rem; }
</style>
```

---

## 11. Closing

Similar to cover but with a call-to-action and contact info.

```html
<div class="closing">
  <div class="closing-content">
    <img src="/brand-assets/trezor-main-logo-white-rgb.svg" class="logo" />
    <h1>CLOSING<br/><span class="green">STATEMENT</span><br/>GOES HERE.</h1>
    <div class="closing-cta">THANK YOU — QUESTIONS?</div>
    <div class="closing-contact">
      <div class="contact-name">Speaker Name</div>
      <div class="contact-line">email@example.com</div>
      <div class="contact-line">Telegram: @handle</div>
    </div>
  </div>
  <div class="closing-illo">
    <img src="/illo/Trezor_Illustration_General_45.svg" />
  </div>
</div>

<style>
.closing {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 100%;
  padding-left: 3rem;
  padding-right: 2rem;
}
.closing-content { display: flex; flex-direction: column; justify-content: center; }
.closing .logo { width: 140px; margin-bottom: 2rem; }
.closing h1 {
  font-size: 2.6rem !important;
  font-weight: 900 !important;
  line-height: 0.95 !important;
  letter-spacing: -0.04em !important;
  color: #fff !important;
  margin: 0 !important;
}
.closing .green { color: #60e198; }
.closing-cta {
  margin-top: 1.5rem;
  font-size: 1.1rem;
  font-weight: 900;
  color: #60e198;
  letter-spacing: 0.06em;
}
.closing-contact { margin-top: 1.2rem; }
.contact-name { font-weight: 800; font-size: 0.95rem; color: #fff; }
.contact-line { font-size: 0.8rem; color: rgba(255,255,255,0.7); margin-top: 0.2rem; }
.closing-illo { width: 320px; flex-shrink: 0; opacity: 0.75; }
.closing-illo img { width: 100%; }
</style>
```
