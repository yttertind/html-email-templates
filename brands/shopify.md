# Shopify emails: which ones they send, when, and how they look

Online shops for businesses. 8 emails described. The same facts for code: [`shopify.json`](shopify.json).

<table><tr><td valign="top" width="170"><a href="#your-shop-is-ready"><img src="sketches/shopify/trial-start.svg" width="150" alt="Sketch: Your shop is ready"></a><br>Your shop is ready</td><td valign="top" width="170"><a href="#trial-is-over"><img src="sketches/shopify/trial-extend.svg" width="150" alt="Sketch: Trial is over"></a><br>Trial is over</td><td valign="top" width="170"><a href="#after-you-open"><img src="sketches/shopify/after-launch.svg" width="150" alt="Sketch: After you open"></a><br>After you open</td><td valign="top" width="170"><a href="#start-your-business"><img src="sketches/shopify/build-business.svg" width="150" alt="Sketch: Start your business"></a><br>Start your business</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Your shop is ready](#your-shop-is-ready) | Someone starts a trial | Right after signing up | Our guess |
| [Trial is over](#trial-is-over) | The free days are used up | After the trial | Our guess |
| [After you open](#after-you-open) | The shop is open | In the first weeks | Our guess |
| [Start your business](#start-your-business) | Someone looked and did not start | Not known | Our guess |
| [Order confirmed, to a customer](#order-confirmed-to-a-customer) | A customer pays in a shop | At once | Brand's help pages |
| [Order sent, to a customer](#order-sent-to-a-customer) | The shop marks the order as sent. Later also when the tracking changes and when it is out for delivery | At each step | Brand's help pages |
| [Order delivered, to a customer](#order-delivered-to-a-customer) | The parcel is delivered | At once | Brand's help pages |
| [Left checkout, to a customer](#left-checkout-to-a-customer) | A customer gives an address in the checkout and leaves | The checkout counts as left after 10 minutes. The shop picks how long to wait | Brand's help pages |

## How they look

| | |
|---|---|
| **Width** | 650 px |
| **Behind the email** | `#f4f6f8` |
| **The email itself** | `#ffffff` |
| **Text** | `#212b35` |
| **Small print** | `#454f5b` |
| **Accent** | `#008060` |
| **Font** | Shopify Sans, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 24/31 px, weight 700, `#212b35`, center |
| **Body text** | 16/24 px, `#212b35` |
| **Button** | `#008060` with `#ffffff` words, 58 px high, corners 5 px, 16 px words |
| **Logo** | The bag with the word, centered. |
| **Pictures** | Photos of real shop owners. |
| **Dark** | The email after a trial is black with thin letters of 44 pixels. |

What makes an email look like Shopify:

- Green (#008060) is for the button and nothing else.
- The emails that shops send to their own customers are a second set. They carry the shop’s logo and color.

## The emails

### Your shop is ready

<table><tr><td width="230" valign="top"><img src="sketches/shopify/trial-start.svg" width="210" alt="Sketch of Shopify&#x27;s email: Your shop is ready"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone starts a trial

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Say hello to your store

**From top to bottom:** logo, heading, 2 paragraphs, button, 3 list items (first steps), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/say-hello-to-your-store), 30 August 2022

**Start from:** [our welcome & first steps template](../templates/welcome.html)

</td></tr></table>

### Trial is over

<table><tr><td width="230" valign="top"><img src="sketches/shopify/trial-extend.svg" width="210" alt="Sketch of Shopify&#x27;s email: Trial is over"></td><td valign="top">

**Kind:** [Trial ending](by-type.md#trial-ending)

**Sent when:** The free days are used up

**Timing:** After the trial<br><sub>Our guess from the words of the email</sub>

**Subject:** Extend your trial for just $1

**Differs from the brand's usual look:** behind the email `#000000`, the email `#000000`, text `#ffffff`, button `#ffffff`, words on the button `#000000`

**From top to bottom:** background turns `#000000`, logo, heading of 44 px, 2 paragraphs, outlined button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/extend-your-trial-for-just-1), 14 November 2025

**Start from:** [our subscription renewal template](../templates/subscription-renewal.html)

</td></tr></table>

### After you open

<table><tr><td width="230" valign="top"><img src="sketches/shopify/after-launch.svg" width="210" alt="Sketch of Shopify&#x27;s email: After you open"></td><td valign="top">

**Kind:** [Getting started](by-type.md#getting-started)

**Sent when:** The shop is open

**Timing:** In the first weeks<br><sub>Our guess from the words of the email</sub>

**Subject:** What to do after launching your store

**From top to bottom:** logo, heading, 2 paragraphs, full-width picture, 300 px high, 4 list items, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/what-to-do-after-launching-your-store), 4 July 2023

**Start from:** [our welcome & first steps template](../templates/welcome.html)

</td></tr></table>

### Start your business

<table><tr><td width="230" valign="top"><img src="sketches/shopify/build-business.svg" width="210" alt="Sketch of Shopify&#x27;s email: Start your business"></td><td valign="top">

**Kind:** [Win-back](by-type.md#win-back)

**Sent when:** Someone looked and did not start

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** Build your dream business

**From top to bottom:** logo, heading of 60 px, 2 paragraphs, button, full-width picture, 360 px high, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/build-your-dream-business-with-shopify), 10 July 2023

**Start from:** [our win-back campaign template](../templates/win-back.html)

</td></tr></table>

### Order confirmed, to a customer

**Kind:** [Order confirmation](by-type.md#order-confirmation)

**Sent when:** A customer pays in a shop

**Timing:** At once<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://help.shopify.com/en/manual/fulfillment/setup/notifications/customer-notifications), read 27 December 2026

**Start from:** [our order confirmation template](../templates/order-confirmation.html)

### Order sent, to a customer

**Kind:** [Order shipped](by-type.md#order-shipped)

**Sent when:** The shop marks the order as sent. Later also when the tracking changes and when it is out for delivery

**Timing:** At each step<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://help.shopify.com/en/manual/fulfillment/setup/notifications/customer-notifications), read 27 December 2026

**Start from:** [our shipping notification template](../templates/shipping-notification.html)

### Order delivered, to a customer

**Kind:** [Order delivered](by-type.md#order-delivered)

**Sent when:** The parcel is delivered

**Timing:** At once<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://help.shopify.com/en/manual/fulfillment/setup/notifications/customer-notifications), read 27 December 2026

**Start from:** [our shipping notification template](../templates/shipping-notification.html)

### Left checkout, to a customer

**Kind:** [Abandoned cart](by-type.md#abandoned-cart)

**Sent when:** A customer gives an address in the checkout and leaves

**Timing:** The checkout counts as left after 10 minutes. The shop picks how long to wait<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/abandoned-checkouts), read 27 December 2026

**Start from:** [our abandoned cart template](../templates/abandoned-cart.html)

---

Not connected to Shopify. The sketches are simplified and show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
