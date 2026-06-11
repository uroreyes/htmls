# HTML Utility & Maintenance Pages

A collection of standalone, self-contained HTML pages for site maintenance, errors, and temporary placeholders. These files are designed to be lightweight and easy to deploy quickly.

---

## 📂 Included Pages

| File Name | Purpose | Description |
| :--- | :--- | :--- |
| `maintenance.html` | Scheduled Maintenance | Inform users that the site is temporarily down for upgrades. Returns a `503 Service Unavailable` status if configured on the server. |
| `404.html` | Page Not Found | A friendly error page directing users back to the main site when a broken link is accessed. |
| `coming-soon.html` | Pre-launch Placeholder | A landing page for upcoming projects or features, optionally featuring a countdown or newsletter signup. |
| `under-construction.html`| Site Building | Used during the initial setup phase of a website or a major redesign. |

---

## 🚀 How to Use

### 1. Direct Deployment
Because these files are written in pure HTML/CSS (and minimal vanilla JS where applicable), they have **zero dependencies**. You can drop them directly into your web server's root directory (`public_html`, `www`, or `dist`).
