# Trezor Brand Assets Catalog

All assets are bundled in the skill's `assets/` directory. Copy them into each new project (see SKILL.md setup step 1).

## Bundled Asset Structure

### `assets/brand-assets/` - copy to project
```
brand-assets/
├── trezor-main-logo-white-rgb.svg      # Full wordmark, white (for dark backgrounds)
├── trezor-main-logo-black-rgb.svg      # Full wordmark, black (for light backgrounds)
├── trezor-symbol-white-rgb.svg         # T symbol only, white
├── trezor-symbol-black-rgb.svg         # T symbol only, black
├── ts7_render_3.png                    # Trezor Safe 7 device photo (front angle)
├── ts7_render_8.png                    # Trezor Safe 7 device photo (alt angle)
├── Icons/
│   ├── Fill/                           # 1,149 filled SVGs (Phosphor icon set)
│   └── Outline/                        # 1,304 outline SVGs
├── Illustrations/
│   ├── General/                        # 155 general-purpose SVGs (01-155)
│   ├── Coins/                          # Crypto coin illustrations (BTC, ETH, LTC, ADA, XRP)
│   ├── Arrows/                         # 3D arrow illustrations + stroke arrows
│   ├── Human Touch/                    # Hand-drawn decorative elements
│   └── Products/                       # Device product illustrations
│       └── Trezor Safe 5/             # Safe 5 SVGs (front, angled, lock, check)
└── Numbers & Glyphs/                   # PNG numerals 0-9, checkmarks, question marks
```

### `assets/illo/` → copy to project
Curated illustrations with short filenames:
```
illo/
├── Trezor_Illustration_General_*.svg   # General illustrations
├── ht_arrow_long_*.svg                 # Hand-drawn arrows
├── ht_underline_long_*.svg             # Hand-drawn underlines
└── ht_boldstroke_*.svg                 # Bold stroke accents
```

## Commonly Used Icons (Fill)

These icons have been used in Trezor presentations. All are SVGs in `/brand-assets/Icons/Fill/`:

| Icon | File | Typical usage |
|------|------|---------------|
| Siren | `Siren.svg` | Alerts, warnings, prompt injection |
| Target | `Target.svg` | Targeting, phishing, precision |
| Bug | `Bug.svg` | Vulnerabilities, exploits |
| ShieldWarning | `ShieldWarning.svg` | Security threats, unbounded authority |
| Shield | `Shield.svg` | Security, protection |
| Eye | `Eye.svg` | Trusted display, visibility |
| Fingerprint | `Fingerprint.svg` | Physical confirmation, biometrics |
| Key | `Key.svg` | Keys, access, authentication |
| Lock | `Lock.svg` | Encryption, security |
| Lightning | `Lightning.svg` | Speed, instant |
| Globe | `Globe.svg` | Web, network, global |
| Wallet | `Wallet.svg` | Wallet functionality |
| CurrencyBtc | `CurrencyBtc.svg` | Bitcoin |
| CurrencyEth | `CurrencyEth.svg` | Ethereum |
| Robot | `Robot.svg` | AI, agents, automation |
| Brain | `Brain.svg` | AI, intelligence |
| Plugs | `Plugs.svg` | Connectivity, integration |
| GitBranch | `GitBranch.svg` | Open source, branching |
| Code | `Code.svg` | Development, code |
| CheckCircle | `CheckCircle.svg` | Success, verification |

### Icon styling
Icons are black SVGs. Apply CSS filter to color them:
```css
/* Green (brand accent) */
filter: invert(82%) sepia(28%) saturate(618%) hue-rotate(93deg) brightness(97%) contrast(91%);

/* White */
filter: invert(1);
```

Standard sizes: `width: 26-36px; height: 26-36px;`

## Illustrations

### General (155 files)
Files: `Trezor_Illustration_General_01.svg` through `_155.svg`

These are abstract, colorful Trezor-branded illustrations. Browse them to find appropriate visuals — they cover a wide range of themes. Used at 300-420px width, 0.7-0.8 opacity as decorative side elements.

### Human Touch Decorations
Hand-drawn decorative elements for visual emphasis:

| Type | Files | Usage |
|------|-------|-------|
| Arrows (long) | `..._Arrows_Long_01.svg` to `_08.svg` | Transition arrows between sections |
| Bold strokes | `..._BoldStroke_1.svg`, `_1-1.svg` | Heavy emphasis marks |
| Circles (long) | `..._Circles_Long_01.svg`, `_02.svg` | Circling/highlighting elements |
| Circles (short) | `..._Circles_Short_01.svg` to `_03.svg` | Smaller circle highlights |
| Strikethroughs (long) | `..._Strikethroughs_Long_03.svg` to `_05.svg` | Crossing out text |
| Strikethroughs (short) | `..._Strikethroughs_Short_01.svg` to `_10.svg` | Smaller strikethroughs |
| Underlines (long) | `..._Underline_Long_01.svg`, `_02.svg` | Emphasizing text with underline |

Used at 0.45-0.6 opacity as decorative accents under or around text.

### Coins
Crypto coin illustrations in SVG:
- BTC, ETH, LTC, ADA, XRP
- Each has: `_Front.svg`, `_Angled_1.svg`, `_Angled_2.svg`
- Also: `Coin_Empty_Front/Angled` for generic coins

### 3D Arrows
Directional arrow illustrations:
- Directions: Up, Down, Left, Right
- Variants: `_Front.svg`, `_Angled.svg`, `_Circle_Front.svg`, `_Circle_Angled.svg`, `_Expanded.svg`
- Also stroke arrows: `Arrow_Stroke_01.svg` to `_09.svg`

### Product Illustrations
- Trezor Safe 5: `_Front.svg`, `_Angled_Left.svg`, `_Angled_Right.svg`, `_Lock.svg`, `_Check.svg`
- Located in `/brand-assets/Illustrations/Products/Trezor Safe 5/`

### Device Renders (Photos)
- `ts7_render_3.png` — Trezor Safe 7, front-facing angle
- `ts7_render_8.png` — Trezor Safe 7, alternative angle
- Located at `/brand-assets/` root level
