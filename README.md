# Skhawa Shop

**[Explore the live demo](https://stellular-cocada-521bd8.netlify.app/)** · [Order flow](#order-flow) · [Mobile layout](#mobile-layout)

I built a French-language storefront to learn how to connect a responsive shopping cart to a spreadsheet. The site displays prices in Moroccan dirhams and sends checkout details to Google Sheets through Google Apps Script.

> **Personal prototype.** The store never launched commercially. Ratings and customer counts are sample content. Please explore without placing an order or entering personal information.

![Desktop home page with the main product and links to the catalog and checkout](screenshots/home.webp)

## From catalog to checkout

| Browse products | Review an order |
| --- | --- |
| [![Three product cards showing sizes and prices in DH](screenshots/catalog.webp)](screenshots/catalog.webp) | [![Empty contact and delivery form beside a one-item order summary](screenshots/checkout.webp)](screenshots/checkout.webp) |
| Compare pack sizes and prices, then select a product. | Check quantity, delivery cost and total before submitting the form. |

## Order flow

```mermaid
flowchart TD
    A["Product selection"] --> B["Shopping cart"]
    B --> C["Checkout form and order summary"]
    C --> D["JavaScript submits the order"]
    D --> E["Google Apps Script"]
    E --> F[("Google Sheets")]
```

I used **HTML, CSS and vanilla JavaScript** for the storefront and deployed it on **Netlify**. Google Apps Script receives the checkout submission and records it in a spreadsheet. This kept the first version simple enough to review orders manually. Automatic confirmation emails are still on the roadmap.

## Mobile layout

On smaller screens, the cart and order button stay in the header. The product image moves below the introductory text and actions.

<p align="center">
  <img src="screenshots/mobile-home.webp" width="37%" alt="Mobile header, cart and introductory text">
  &nbsp;&nbsp;
  <img src="screenshots/mobile-product.webp" width="37%" alt="Mobile order and catalog buttons above the product photo">
</p>

## What I would improve next

- Give the floating WhatsApp button and Netlify badge separate space on small screens.
- Add order IDs and use n8n to send one confirmation per order when an email address is available.
- Create a Power BI dashboard with synthetic orders to compare units ordered by product and city.

## Repository scope

This repository contains the project walkthrough and screenshots. I keep the implementation and integration settings in a separate private repository.

**[Youssef Rattaa](https://github.com/youssef-rattaa)** · Informatique Décisionnelle et Intelligence Artificielle (IDIA) · EST Oujda
