# PerkCommons Branding

Canonical brand assets and design tokens for PerkCommons. The identity should
communicate public trust, clarity, openness, and community stewardship. It should
not resemble a coupon marketplace, affiliate blog, crypto project, or corporate
SaaS dashboard.

## Assets

- `assets/mark.svg`: full-detail circular monument mark (`256 × 256` view box)
- `assets/wordmark.svg`: horizontal mark and name (`1211 × 244` view box)
- `tokens/tokens.json`: platform-neutral color and shape values
- `tokens/tokens.css`: CSS custom properties

Both logo files are path-based SVGs with transparent backgrounds and no embedded
raster images. The wordmark canvas has controlled clear space around the actual
artwork and should be scaled proportionally without cropping. Use the standalone
mark only where the full wordmark is too wide, such as an avatar or favicon.

Do not recolor, distort, rotate, outline, or place text over the mark. Use neutral
surfaces, clear borders, and readable text for the rest of the interface. Do not
use the mark as a verification or status badge, and do not imply that a provider
endorses PerkCommons.

## Accessibility

Never place body text in the gradient. Use `ink` on light surfaces and `paper` on
dark surfaces. Status must be conveyed by text as well as color. Maintain WCAG AA
contrast and preserve the transparent clear space already included in the SVG
view boxes.
