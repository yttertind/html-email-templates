# DoorDash emails: which ones they send, when, and how they look

Food delivery. 6 emails described. The same facts for code: [`doordash.json`](doordash.json).

<table><tr><td valign="top" width="170"><a href="#order-confirmed"><img src="sketches/doordash/order-confirmed.svg" width="150" alt="Sketch: Order confirmed"></a><br>Order confirmed</td><td valign="top" width="170"><a href="#final-receipt"><img src="sketches/doordash/final-receipt.svg" width="150" alt="Sketch: Final receipt"></a><br>Final receipt</td><td valign="top" width="170"><a href="#ready-for-pickup"><img src="sketches/doordash/pickup-ready.svg" width="150" alt="Sketch: Ready for pickup"></a><br>Ready for pickup</td><td valign="top" width="170"><a href="#new-login"><img src="sketches/doordash/new-login.svg" width="150" alt="Sketch: New login"></a><br>New login</td><td valign="top" width="170"><a href="#first-order-offer"><img src="sketches/doordash/welcome-offer.svg" width="150" alt="Sketch: First order offer"></a><br>First order offer</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Order confirmed](#order-confirmed) | An order is placed | At once | Our guess |
| [Final receipt](#final-receipt) | The total changed, for example when a shop lacked an item | After delivery | Our guess |
| [Ready for pickup](#ready-for-pickup) | The food can be picked up | At once | Our guess |
| [New login](#new-login) | Someone signs in on a new device | At once | Our guess |
| [First order offer](#first-order-offer) | Someone made an account and has not ordered | In the first days | Our guess |
| [Saved cart](#saved-cart) | Goods were left in the cart | Not known | Our guess |

## How they look

| | |
|---|---|
| **Width** | 700 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#191919` |
| **Small print** | `#9a9a9a` |
| **Accent** | `#ff3008` |
| **Font** | TT Norms, then system-ui, sans-serif |
| **Heading** | 50/50 px, weight 800, `#ff3008`, left |
| **Body text** | 16 px, `#191919` |
| **Button** | `#ffffff` with `#191919` words, `#ff3008` border, 48 px high, corners 30 px, 18 px words |
| **Logo** | The mark at the top left, in red. |
| **Pictures** | Flat drawings, 577 by 298, one for each step of the order. Product photos at 230 in cart emails. |
| **Dark** | The email has its own dark version (#191919 with white words) for readers who use dark mode. |

What makes an email look like DoorDash:

- Each step of an order has its own color field and drawing: teal (#c5e8e9 with #00838a) means ready.
- Offers use letters of 72 pixels, set tightly, on red or pink.
- Second buttons are pills with only an outline.

## The emails

### Order confirmed

<table><tr><td width="230" valign="top"><img src="sketches/doordash/order-confirmed.svg" width="210" alt="Sketch of DoorDash&#x27;s email: Order confirmed"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** An order is placed

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Order confirmation for {first name} from {restaurant}

**From top to bottom:** logo, heading, full-width picture, 298 px high (drawing), 1 paragraph (when it arrives), outlined button (follow the order), 3 list items (what was ordered), 5 fact rows, large total, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/order-confirmation-for-smiles-davis-from-ozzys-apizza), 12 March 2024

</td></tr></table>

### Final receipt

<table><tr><td width="230" valign="top"><img src="sketches/doordash/final-receipt.svg" width="210" alt="Sketch of DoorDash&#x27;s email: Final receipt"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** The total changed, for example when a shop lacked an item

**Timing:** After delivery<br><sub>Our guess from the words of the email</sub>

**Subject:** Final receipt for {first name} from {shop}

**From top to bottom:** logo, heading, 2 paragraphs, 3 list items, 5 fact rows, large total (the new sum), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/final-receipt-for-matt-from-sprouts-farmers-market), 5 August 2024

</td></tr></table>

### Ready for pickup

<table><tr><td width="230" valign="top"><img src="sketches/doordash/pickup-ready.svg" width="210" alt="Sketch of DoorDash&#x27;s email: Ready for pickup"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** The food can be picked up

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your {restaurant} pickup order is ready

**Differs from the brand's usual look:** button `#00838a`

**From top to bottom:** background turns `#c5e8e9`, logo, heading of 58 px, full-width picture, 298 px high, button, background turns `#ffffff`, 3 fact rows, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-masa-of-echo-park-pickup-order-is-ready), 7 May 2024

</td></tr></table>

### New login

<table><tr><td width="230" valign="top"><img src="sketches/doordash/new-login.svg" width="210" alt="Sketch of DoorDash&#x27;s email: New login"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** Someone signs in on a new device

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** New login to your DoorDash account

**From top to bottom:** background turns `#ddf4f4`, logo, heading of 58 px, background turns `#ffffff`, 2 paragraphs, 2 fact rows (when, which device), 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/new-login-to-your-doordash-account), 21 June 2022

</td></tr></table>

### First order offer

<table><tr><td width="230" valign="top"><img src="sketches/doordash/welcome-offer.svg" width="210" alt="Sketch of DoorDash&#x27;s email: First order offer"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** Someone made an account and has not ordered

**Timing:** In the first days<br><sub>Our guess from the words of the email</sub>

**Subject:** Hey, you made it. Here is 40% off

**Differs from the brand's usual look:** behind the email `#520000`, the email `#eb1700`, heading `#ffc4fc`, text `#ffffff`, button `#feffff`, words on the button `#191919`

**From top to bottom:** background turns `#eb1700`, logo, heading of 72 px, code (the offer code), button, background turns `#520000`, 3 list items, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/hey-you-made-it-heres-40-off), 11 December 2025

**Start from:** [our promotional offer template](../templates/promotional-offer.html)

</td></tr></table>

### Saved cart

<table><tr><td width="230" valign="top"><img src="sketches/doordash/cart.svg" width="210" alt="Sketch of DoorDash&#x27;s email: Saved cart"></td><td valign="top">

**Kind:** [Abandoned cart](by-type.md#abandoned-cart)

**Sent when:** Goods were left in the cart

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** We saved this {shop} cart for you

**From top to bottom:** logo, heading, button, full-width picture, 450 px high, 3 list items (small product photos), grid of 3 by 1, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/we-saved-this-dashmart-cart-for-you), 12 December 2025

**Start from:** [our abandoned cart template](../templates/abandoned-cart.html)

</td></tr></table>

---

Not connected to DoorDash. The sketches are simplified and show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
