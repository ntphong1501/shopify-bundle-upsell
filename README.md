# 🛍️ Dynamic Product Bundle Upsell — Shopify Section

A production-ready, fully configurable Shopify section that enables merchants to create **"Buy Together & Save"** product bundles, boosting Average Order Value (AOV) through strategic cross-sell upselling.

![Shopify](https://img.shields.io/badge/Platform-Shopify-96bf48?logo=shopify&logoColor=white)
![Liquid](https://img.shields.io/badge/Template-Liquid-blue)
![Vanilla JS](https://img.shields.io/badge/JS-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Design-Responsive-purple)

---

## ✨ Features

| Feature | Description |
|---|---|
| **Theme Editor Config** | Heading, subheading, discount slider (1–50%), and 3 colour pickers — no code needed |
| **Up to 3 Products** | Merchants select products via blocks; variant dropdowns auto-generated |
| **Real-time Pricing** | Original total, discounted price, and savings recalculated on every variant change |
| **AJAX Add to Cart** | Single-click adds all bundle items via Shopify `/cart/add.js` API |
| **Error Handling** | Sold-out variants disabled & guarded; network errors surfaced via toast |
| **Responsive Layout** | Mobile-first: 1 col → 2 col (640 px) → 3 col + "+" separators (960 px) |
| **Accessible** | Semantic HTML, `aria-live`, `aria-labelledby`, focus states |
| **Theme Editor Live Preview** | Responds to `shopify:section:load` for instant preview |

---

## 📸 Preview

> Add your screenshots here after deploying the section.

---

## 🚀 Installation

1. In your Shopify Admin, go to **Online Store → Themes → Edit code**
2. Under **Sections**, click **Add a new section**
3. Name it `bundle-upsell` and paste the contents of [`sections/bundle-upsell.liquid`](sections/bundle-upsell.liquid)
4. Save, then go to the **Theme Editor** and click **Add section → Bundle Upsell**
5. Configure your heading, discount %, colours, and select up to 3 products

---

## ⚙️ Theme Editor Settings

| Setting | Type | Default |
|---|---|---|
| Heading | Text | `Buy Together & Save` |
| Subheading | Textarea | _(pre-filled)_ |
| Discount Percentage | Range (1–50%) | `15%` |
| Background Color | Color picker | `#f8f7ff` |
| Button / Accent Color | Color picker | `#6c5ce7` |
| Button Text Color | Color picker | `#ffffff` |

---

## 🗂️ Project Structure

```
shopify-bundle-upsell/
├── sections/
│   └── bundle-upsell.liquid   # Complete section (HTML, CSS, JS, Schema)
└── README.md
```

---

## 🛠️ Tech Stack

- **Shopify Liquid** — templating & schema
- **HTML5** — semantic, accessible markup
- **Vanilla CSS** — scoped styles with CSS custom properties, mobile-first
- **Vanilla JavaScript (ES5+)** — dynamic pricing & AJAX cart integration
- **Shopify AJAX Cart API** — `/cart/add.js`

---

## 📝 Notes

- The displayed bundle discount is **cosmetic**. To apply the discount at checkout, create a matching [Shopify automatic discount](https://help.shopify.com/en/manual/discounts/discount-types) or use a Shopify Function.
- Compatible with **Shopify Online Store 2.0** themes.
- No external dependencies — zero framework overhead.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
