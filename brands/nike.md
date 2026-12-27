# Nike emails: which ones they send, when, and how they look

Sports clothes. 5 emails described. The same facts for code: [`nike.json`](nike.json).

<table><tr><td valign="top" width="170"><a href="#left-in-the-cart"><img src="../pictures/nike-abandoned-cart.webp" width="150" alt="Picture: Left in the cart"></a><br>Left in the cart</td><td valign="top" width="170"><a href="#order-sent"><img src="sketches/nike/dispatched.svg" width="150" alt="Picture: Order sent"></a><br>Order sent</td><td valign="top" width="170"><a href="#order-arrived"><img src="sketches/nike/arrived.svg" width="150" alt="Picture: Order arrived"></a><br>Order arrived</td><td valign="top" width="170"><a href="#how-was-the-delivery"><img src="sketches/nike/delivery-survey.svg" width="150" alt="Picture: How was the delivery"></a><br>How was the delivery</td><td valign="top" width="170"><a href="#birthday-month"><img src="sketches/nike/birthday.svg" width="150" alt="Picture: Birthday month"></a><br>Birthday month</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Order sent](#order-sent) | The parcel leaves | At once | Our guess |
| [Order arrived](#order-arrived) | The parcel is delivered | The same day | Our guess |
| [How was the delivery](#how-was-the-delivery) | The parcel is delivered | Soon after | Our guess |
| [Left in the cart](#left-in-the-cart) | Goods were left in the cart | Not known | Our guess |
| [Birthday month](#birthday-month) | The reader has a birthday this month | The first of the month | Our guess |

## How they look

| | |
|---|---|
| **Width** | 648 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#111111` |
| **Small print** | `#6d6d6d` |
| **Accent** | `#111111` |
| **Font** | Nike TG, then Helvetica, Arial, sans-serif |
| **Heading** | 28/34 px, weight 700, `#111111`, center |
| **Body text** | 14/26 px, `#6d6d6d` |
| **Button** | `#111111` with `#ffffff` words, 43 px high, pill shaped |
| **Logo** | The mark, centered or left, in black. |
| **Pictures** | The product alone on light gray, 280 pixels square. |

What makes an email look like Nike:

- Black on white with one black pill of 130 by 43.
- Order emails show the shoe large, because it is what the reader waits for.
- A bar with steps at the very top says where the parcel is.
- Campaigns use heavy capitals at 60 pixels.

## The emails

### Order sent

<table><tr><td width="230" valign="top"><img src="sketches/nike/dispatched.svg" width="210" alt="Sketch of Nike&#x27;s email: Order sent"></td><td valign="top">

**Kind:** [Order shipped](by-type.md#order-shipped)

**Sent when:** The parcel leaves

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Order dispatched

**From top to bottom:** progress line (where the parcel is), logo, heading, 2 paragraphs, button, 3 paragraphs (address), smaller picture, 280 px high (the shoe), 3 fact rows, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/order-dispatched-nikecom-rge00506500), 19 May 2020

**Start from:** [Shipping notification](../templates/shipping-notification.html)

</td></tr></table>

### Order arrived

<table><tr><td width="230" valign="top"><img src="sketches/nike/arrived.svg" width="210" alt="Sketch of Nike&#x27;s email: Order arrived"></td><td valign="top">

**Kind:** [Order delivered](by-type.md#order-delivered)

**Sent when:** The parcel is delivered

**Timing:** The same day<br><sub>Our guess from the words of the email</sub>

**Subject:** Your order has arrived

**From top to bottom:** logo, heading, 1 paragraph, button, smaller picture, 280 px high, heading of 20 px, grid of 2 by 2 (things that go with it), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-order-has-arrived-c00573166942), 18 May 2021

**Start from:** [Shipping notification](../templates/shipping-notification.html)

</td></tr></table>

### How was the delivery

<table><tr><td width="230" valign="top"><img src="sketches/nike/delivery-survey.svg" width="210" alt="Sketch of Nike&#x27;s email: How was the delivery"></td><td valign="top">

**Kind:** [Review request](by-type.md#review-request)

**Sent when:** The parcel is delivered

**Timing:** Soon after<br><sub>Our guess from the words of the email</sub>

**Subject:** Delivery confirmed

**From top to bottom:** logo, heading of 24 px, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/delivery-confirmed), 13 November 2023

**Start from:** [Etsy review request](../templates/etsy-review-request.html)

</td></tr></table>

### Left in the cart

<table><tr><td width="230" valign="top"><img src="../pictures/nike-abandoned-cart.webp" width="210" alt="Unofficial example of Nike&#x27;s email: Left in the cart"></td><td valign="top">

**Kind:** [Abandoned cart](by-type.md#abandoned-cart)

**Sent when:** Goods were left in the cart

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** Good stuff is in your cart

**From top to bottom:** logo, heading of 24 px, 1 paragraph, button, grid of 2 by 1 (photo, name, price), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/good-stuff-is-in-your-cart), 29 April 2021

**Unofficial example:** [a whole email built like this one](../templates/nike-abandoned-cart.html), with a sender, words and pictures of our own

</td></tr></table>

### Birthday month

<table><tr><td width="230" valign="top"><img src="sketches/nike/birthday.svg" width="210" alt="Sketch of Nike&#x27;s email: Birthday month"></td><td valign="top">

**Kind:** [Loyalty and rewards](by-type.md#loyalty-and-rewards)

**Sent when:** The reader has a birthday this month

**Timing:** The first of the month<br><sub>Our guess from the words of the email</sub>

**Subject:** It is your birthday month

**Differs from the brand's usual look:** behind the email `#e9f0d1`, the email `#e9f0d1`, text `#ed6b2d`

**From top to bottom:** background turns `#e9f0d1`, logo, heading of 60 px, full-width picture, 400 px high, 2 paragraphs, code, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/lucky-you-its-your-birthday-month), 16 January 2018

**Start from:** [Starbucks rewards](../templates/starbucks-rewards.html)

</td></tr></table>

---

Not connected to Nike. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
