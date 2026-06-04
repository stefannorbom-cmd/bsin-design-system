# BSIN Design System

**Big Sky Industrial Inc. (Nasdaq: BSIN) — Brand Assets & Design System for IR Website**

Prepared by Elevate IR for Notified. Source: Corporate site hand-off from Dan Wilson (June 4, 2026).

## 📋 Contents

This repository contains comprehensive design system documentation, brand assets, and guidelines for consistent implementation across all BSIN digital properties.

### 📁 Directory Structure

```
bsin-design-system/
├── README.md                          # This file
├── DESIGN_SYSTEM.md                   # Full design system guide
├── BRAND_SPEC.md                      # Brand specification reference
├── /logos                             # SVG logo files
│   ├── BSIN-LOGO-HORIZONTAL-WHITE.svg
│   ├── BSIN-LOGO-VERTICAL-WHITE.svg
│   └── BSIN-LOGO-LETTERMARK-BLUE.svg
├── /fonts                             # Archivo typeface files
│   ├── OFL.txt                        # Font license
│   └── README.txt                     # Font documentation
├── /tokens                            # Design tokens (JSON)
│   ├── colors.json
│   ├── typography.json
│   └── spacing.json
└── /powerpoint-sections               # Ready-to-use PowerPoint sections
    ├── 01-Cover.md
    ├── 02-Brand-Overview.md
    ├── 03-Logo-System.md
    ├── 04-Color-Palette.md
    ├── 05-Typography.md
    ├── 06-Spacing-Grid.md
    ├── 07-Components.md
    ├── 08-UI-Patterns.md
    ├── 09-Do-Dont.md
    └── 10-Contacts.md
```

## 🎨 Quick Reference

### Brand Colors

| Name | HEX | RGB | Usage |
|------|-----|-----|-------|
| **Cobalt** | #116AF8 | 17, 106, 248 | Primary actions, accents, links |
| **Royal** | #0030AE | 0, 48, 174 | Backgrounds, depth, hover states |
| **White** | #F5F5F5 | 245, 245, 245 | Text on dark, light backgrounds |
| **Black** | #000000 | 0, 0, 0 | Body text, dark backgrounds |

### Typography

**Typeface:** Archivo (Google Fonts, SIL Open Font License)

| Level | Size | Weight | Use |
|-------|------|--------|-----|
| H1 | 64px / 4rem | Bold (700) | Page titles, hero headlines |
| H2 | 48px / 3rem | SemiBold (600) | Section headers |
| Body | 20px / 1.25rem | Regular (400) | Paragraphs, body text |

### Logo Usage

- **Horizontal Lockup** — Primary, headers, dark backgrounds
- **Vertical Lockup** — Sidebars, compact spaces, dark backgrounds
- **Lettermark (B)** — Favicon, social, small UI elements, blue backgrounds

⚠️ **Note:** Request dark/black logo variants from Dan Wilson for light backgrounds.

## 📊 Sections for PowerPoint

All content has been organized into 10 modular PowerPoint sections (see `/powerpoint-sections/`):

1. **Cover Page** — Title slide with BSIN branding
2. **Brand Overview** — Identity, mission, design principles
3. **Logo System** — Lockups, usage, clear space, sizing
4. **Color Palette** — Primary, neutrals, extended palette, contrast
5. **Typography** — Archivo font, type scale, weights
6. **Spacing & Grid** — 8px base unit, responsive grids, containers
7. **Component Library** — Buttons, cards, forms, navigation, alerts
8. **UI Patterns** — Layouts, interactions, animations, modals
9. **Do's & Don'ts** — Best practices checklist
10. **Contacts & Resources** — Stakeholders, references, tools

## 🚀 How to Use

### For PowerPoint Creation:
1. Open each file in `/powerpoint-sections/`
2. Copy content into PowerPoint slides
3. Add visual elements (color swatches, logo placement, component screenshots)
4. Use Royal Blue (#0030AE) or Cobalt (#116AF8) for backgrounds
5. Maintain Archivo typography throughout

### For Web Implementation:
1. Reference `/tokens/` for design token values
2. Use logo files from `/logos/` (SVG format)
3. Follow component specs in `DESIGN_SYSTEM.md`

### For Designers (Figma):
1. Import Archivo from Google Fonts
2. Create color styles using palette hex values
3. Build component library from specs
4. Use design tokens for consistency

## 📞 Key Contacts

- **Dan Wilson** (Design Lead) — danwilson00@outlook.com
- **Julian Sung Kim** (Typography) — mail@juliansungkim.com
- **Jordan Grindrod, The Market Link** — jordan.grindrod@themarketlink.com

## 🔗 References

- **Live Homepage:** https://bigskyindustrialinc.com (Access: BSIN123)
- **Font:** [Archivo on Google Fonts](https://fonts.google.com/specimen/Archivo)
- **Font License:** SIL Open Font License (OFL)

## ✅ Version History

| Version | Date | Status |
|---------|------|--------|
| 1.0 | June 4, 2026 | Initial release |
| 1.1 | TBD | Add dark logo variants, code examples |
| 2.0 | TBD | Figma library, component library launch |

---

**Last Updated:** June 4, 2026  
**Status:** 🟢 Active — Ready for Production