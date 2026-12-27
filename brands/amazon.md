# Amazon emails: which ones they send, when, and how they look

Online shop. 4 emails described. The same facts for code: [`amazon.json`](amazon.json).

<table><tr><td valign="top" width="170"><a href="#order-confirmation"><img src="../pictures/amazon-order-confirmation.webp" width="150" alt="Picture: Order confirmation"></a><br>Order confirmation</td><td valign="top" width="170"><a href="#prime-renews-soon"><img src="../pictures/amazon-membership-renewal.webp" width="150" alt="Picture: Prime renews soon"></a><br>Prime renews soon</td><td valign="top" width="170"><a href="#gift-card"><img src="sketches/amazon/gift-card.svg" width="150" alt="Picture: Gift card"></a><br>Gift card</td><td valign="top" width="170"><a href="#your-gift-was-opened-or-delivered"><img src="sketches/amazon/gift-delivered.svg" width="150" alt="Picture: Your gift was opened or delivered"></a><br>Your gift was opened or delivered</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Order confirmation](#order-confirmation) | An order is placed | At once | Our guess |
| [Gift card](#gift-card) | Someone sends a gift card | On the day the sender picks | Our guess |
| [Your gift was opened or delivered](#your-gift-was-opened-or-delivered) | A gift you sent arrives | At once | Our guess |
| [Prime renews soon](#prime-renews-soon) | The membership is about to renew | Some days before, with the date | The email says so |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#333333` |
| **Small print** | `#868686` |
| **Accent** | `#ffd814` |
| **Font** | Amazon Ember, then Arial, sans-serif |
| **Heading** | 18 px, weight 400, `#333333`, left |
| **Body text** | 14 px, `#333333` |
| **Button** | `#ffd814` with `#0f1111` words, 33 px high, corners 24 px, 13 px words |
| **Logo** | At the top left, with the title of the email at the right on the same line. |
| **Pictures** | Small product photos. Gift emails show the card at 500 by 309. |
| **Dark** | The Prime notice has its own version for dark mode (#181a1a). |

What makes an email look like Amazon:

- Small words and much information in little space.
- The order number and the delivery date come before anything else.
- Yellow buttons with black words, pills in newer emails and square in older ones.

## The emails

### Order confirmation

<table><tr><td width="230" valign="top"><img src="../pictures/amazon-order-confirmation.webp" width="210" alt="Unofficial example of Amazon&#x27;s email: Order confirmation"></td><td valign="top">

**Kind:** [Order confirmation](by-type.md#order-confirmation)

**Sent when:** An order is placed

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your Amazon.com order #{number}

**Differs from the brand's usual look:** width 514 px

**From top to bottom:** logo, 1 paragraph (order number), heading, 1 paragraph, tinted box (arrival, address), button, 5 fact rows (total), 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-amazoncom-order-111-7438081-0136219), 18 February 2021

**Unofficial example:** [a whole email built like this one](../templates/amazon-order-confirmation.html), with a sender, words and pictures of our own

</td></tr></table>

### Gift card

<table><tr><td width="230" valign="top"><img src="sketches/amazon/gift-card.svg" width="210" alt="Sketch of Amazon&#x27;s email: Gift card"></td><td valign="top">

**Kind:** [Gift card](by-type.md#gift-card)

**Sent when:** Someone sends a gift card

**Timing:** On the day the sender picks<br><sub>Our guess from the words of the email</sub>

**Subject:** {person} sent you an Amazon gift card

**Differs from the brand's usual look:** behind the email `#ffffff`, the email `#e1e1e1`, button `#f1c241`

**From top to bottom:** background turns `#e1e1e1`, smaller picture, 309 px high (the card), heading of 28 px (amount), 2 paragraphs, button, 2 fact rows, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-sent-you-an-amazon-gift-card), 12 July 2023

</td></tr></table>

### Your gift was opened or delivered

<table><tr><td width="230" valign="top"><img src="sketches/amazon/gift-delivered.svg" width="210" alt="Sketch of Amazon&#x27;s email: Your gift was opened or delivered"></td><td valign="top">

**Kind:** [Order delivered](by-type.md#order-delivered)

**Sent when:** A gift you sent arrives

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** A gift from {person} was delivered

**Differs from the brand's usual look:** the email `#36c2b4`, button `#fad000`

**From top to bottom:** background turns `#36c2b4`, heading of 32 px, 1 paragraph, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/a-gift-from-smiles-davis-was-delivered), 24 September 2020

**Start from:** [Shipping notification](../templates/shipping-notification.html)

</td></tr></table>

### Prime renews soon

<table><tr><td width="230" valign="top"><img src="../pictures/amazon-membership-renewal.webp" width="210" alt="Unofficial example of Amazon&#x27;s email: Prime renews soon"></td><td valign="top">

**Kind:** [Renewal notice](by-type.md#renewal-notice)

**Sent when:** The membership is about to renew

**Timing:** Some days before, with the date<br><sub>The email itself says so</sub>

**Subject:** Your Prime membership renews soon

**Differs from the brand's usual look:** text `#0f1111`

**From top to bottom:** logo, full-width picture, 272 px high, 3 paragraphs (date and price), button, heading of 20 px, grid of 3 by 2 (what the membership gives), background turns `#f0f2f2`, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-your-prime-membership-renews-soon), 11 July 2024

**Unofficial example:** [a whole email built like this one](../templates/amazon-membership-renewal.html), with a sender, words and pictures of our own

</td></tr></table>

---

Not connected to Amazon. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
