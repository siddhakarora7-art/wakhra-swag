# Wakhra Swag — Fashion E-commerce Website (Academic Prototype)

**Student:** Siddhak Arora · **Roll No:** 26121230 · Web Development Final Project

## Overview
A brand website, storefront and demo admin dashboard for **Wakhra Swag**, a real imported-fashion store on VIP Road, Zirakpur, Punjab. The website was built with the owner's permission. The visual identity (wordmark, colours, the tagline "Wear your identity.") is a **proposal** and is not the store's existing branding.

## Objectives
- Give the store an online presence aimed at Gen Z and Instagram shoppers
- Let customers browse products with their prices, sizes and stock
- Support ordering through WhatsApp (to the business number), plus a simulated checkout
- Let the business manage products, inventory and orders from a dashboard

## Features
- **Storefront:** Home, Shop (search, category, size, price and stock filters, sorting), Product details, Quick view, Wishlist, Bag, 5-step Checkout, About, Contact, Policies
- **WhatsApp ordering** for a single product or the whole bag, with a pre-filled order message
- **Admin (`#/admin`):** Overview stats and chart, product create/edit/delete, stock by size, order status updates, analytics charts (Chart.js), settings, and a reset of the demo data
- Responsive layout (CSS Grid/Flexbox), animations, support for reduced motion, keyboard focus states, and alt text on images

## Technology
HTML5, CSS3, vanilla JavaScript (ES6), LocalStorage, Google Fonts, and Chart.js loaded from a CDN. No frameworks are used.

## Run locally
```
python3 -m http.server 8000
# open http://localhost:8000
```
You can also open `index.html` directly in a browser.

## Architecture
All the code is in `index.html`: the CSS goes in `<style>` and the JavaScript in `<script>`. The script is split into labelled sections:
- **A:** business config (`DEFAULT_SETTINGS`). Edit real details here.
- **B:** demo product array (`DEFAULT_PRODUCTS`, each item has `isDemo: true`)
- **C:** LocalStorage helpers
- **D:** utilities
- **E:** cart and wishlist
- **F:** WhatsApp
- **G:** product card
- **H:** hash router (`#/shop`, `#/product/WS001`, …)
- **I:** pages
- **J:** admin
- **K:** start-up

## LocalStorage
The keys are `ws_products`, `ws_cart`, `ws_wishlist`, `ws_orders` and `ws_settings`. The data stays on **this browser only**: it isn't shared between devices and isn't a real database. If the stored data is corrupted, the app falls back to the demo defaults.

## Demo limitations (honest)
- The products, images, prices, stock and sales are **fictional demo data** until the owner supplies the real catalogue.
- The checkout and payments are **simulated**. No money is charged and no card or UPI details are collected.
- The contact form and newsletter only validate the input. Nothing is sent.
- The admin page has **no real login** and is not secure.
- The shipping, returns, privacy and terms text is a sample and still needs the business's approval.
- The real data supplied by the business is the store name, the phone/WhatsApp number (+91 85060 34677), the location, the opening hours and the Instagram link.

## Testing
I tested this with Playwright at widths of 375, 430, 768, 1024 and 1440 px, with no horizontal overflow at any width. The checks covered:
- filters, search and sort
- size and stock validation
- cart persistence after a refresh
- checkout validation and order creation
- the WhatsApp message
- product CRUD, order status changes and settings persistence
- reset

## Future improvements
- A real backend and database
- Real payment gateway (e.g. Razorpay)
- Admin login
- Real product photos
- Order emails
