# Instacart emails: which ones they send, when, and how they look

Groceries delivered. 2 emails described. The same facts for code: [`instacart.json`](instacart.json).

<table><tr><td valign="top" width="170"><a href="#order-confirmed"><img src="../pictures/instacart-order-confirmation.webp" width="150" alt="Picture: Order confirmed"></a><br>Order confirmed</td><td valign="top" width="170"><a href="#receipt-after-delivery"><img src="sketches/instacart/receipt.svg" width="150" alt="Picture: Receipt after delivery"></a><br>Receipt after delivery</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Order confirmed](#order-confirmed) | An order is placed | At once | Our guess |
| [Receipt after delivery](#receipt-after-delivery) | The goods are delivered | Right after | Our guess |

## How they look

| | |
|---|---|
| **Width** | 688 px |
| **Behind the email** | `#f7f7f7` |
| **The email itself** | `#ffffff` |
| **Text** | `#424242` |
| **Small print** | `#888888` |
| **Accent** | `#750046` |
| **Font** | Open Sans, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 22/28 px, weight 700, `#424242`, left |
| **Body text** | 15 px, `#424242` |
| **Button** | `#fff5eb` with `#750046` words, 48 px high, corners 10 px, 16 px words |
| **Logo** | The word with the carrot, top. |
| **Pictures** | A photo of the person who shopped, 192 pixels, and small photos of the goods. |

What makes an email look like Instacart:

- The person who shopped is the first thing you see on the receipt.
- Changed goods get their own list, above the rest.

## The emails

### Order confirmed

<table><tr><td width="230" valign="top"><img src="../pictures/instacart-order-confirmation.webp" width="210" alt="Unofficial example of Instacart&#x27;s email: Order confirmed"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** An order is placed

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your {shop} order is confirmed for {date}

**Differs from the brand's usual look:** width 688 px

**From top to bottom:** logo, heading of 22 px, grid of 2 by 1 (address, time), button, 5 list items (the goods), 4 fact rows, large total, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-sprouts-express-order-is-confirmed-for-september-20), 28 September 2023

**Unofficial example:** [a whole email built like this one](../templates/instacart-order-confirmation.html), with a sender, words and pictures of our own

</td></tr></table>

### Receipt after delivery

<table><tr><td width="230" valign="top"><img src="sketches/instacart/receipt.svg" width="210" alt="Sketch of Instacart&#x27;s email: Receipt after delivery"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** The goods are delivered

**Timing:** Right after<br><sub>Our guess from the words of the email</sub>

**Subject:** Your Instacart order receipt

**From top to bottom:** logo, heading, round picture (the shopper), stars to press, 5 list items (the goods, with changes first), 6 fact rows, large total, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-instacart-order-receipt), 7 October 2019

**Start from:** [Instacart order confirmation](../templates/instacart-order-confirmation.html)

</td></tr></table>

---

Not connected to Instacart. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
