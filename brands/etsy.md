# Etsy emails: which ones they send, when, and how they look

Handmade things. 3 emails described. The same facts for code: [`etsy.json`](etsy.json).

<table><tr><td valign="top" width="170"><a href="#review-what-you-bought"><img src="../pictures/etsy-review-request.webp" width="150" alt="Picture: Review what you bought"></a><br>Review what you bought</td><td valign="top" width="170"><a href="#theme-collection"><img src="../pictures/etsy-seasonal-collection.webp" width="150" alt="Picture: Theme collection"></a><br>Theme collection</td><td valign="top" width="170"><a href="#coupon-from-a-shop"><img src="sketches/etsy/coupon.svg" width="150" alt="Picture: Coupon from a shop"></a><br>Coupon from a shop</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Coupon from a shop](#coupon-from-a-shop) | The reader looked at a shop or saved a thing | Again before the code ends | Our guess |
| [Review what you bought](#review-what-you-bought) | Something bought has arrived | After delivery | Our guess |
| [Theme collection](#theme-collection) | Something that many talk about | When it is current | Our guess |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#222222` |
| **Small print** | `#757575` |
| **Accent** | `#222222` |
| **Font** | System font, then Roboto, Arial, sans-serif for text and Georgia, serif for headings |
| **Heading** | 44/48 px, weight 400, `#222222`, center |
| **Body text** | 16 px, `#222222` |
| **Button** | `#ffffff` with `#000000` words, `#000000` border, 50 px high, corners 24 px, 16 px words |
| **Logo** | The word in orange, centered. |
| **Pictures** | Photos from the sellers, two across at 256 pixels. |
| **Dark** | Theme collections have their own version for dark mode (#1c181f). |

What makes an email look like Etsy:

- A light serif at 44 to 48 pixels.
- The shop has the word: the offer comes from a person, not from Etsy.

## The emails

### Coupon from a shop

<table><tr><td width="230" valign="top"><img src="sketches/etsy/coupon.svg" width="210" alt="Sketch of Etsy&#x27;s email: Coupon from a shop"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** The reader looked at a shop or saved a thing

**Timing:** Again before the code ends<br><sub>Our guess from the words of the email</sub>

**Subject:** Coupon reminder: {shop} sent you {n}% off

**From top to bottom:** logo, heading, 1 paragraph, code, outlined button, grid of 2 by 2 (things from the shop), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/coupon-reminder-cactusarchive-sent-you-20-off), 11 August 2022

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### Review what you bought

<table><tr><td width="230" valign="top"><img src="../pictures/etsy-review-request.webp" width="210" alt="Unofficial example of Etsy&#x27;s email: Review what you bought"></td><td valign="top">

**Kind:** [Review request](by-type.md#review-request)

**Sent when:** Something bought has arrived

**Timing:** After delivery<br><sub>Our guess from the words of the email</sub>

**Subject:** {first name}, you have new items to review

**From top to bottom:** logo, heading of 28 px, stars to press (five, 45 pixels wide each), smaller picture, 254 px high (the thing), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-you-have-new-items-to-review), 30 December 2021

**Unofficial example:** [a whole email built like this one](../templates/etsy-review-request.html), with a sender, words and pictures of our own

</td></tr></table>

### Theme collection

<table><tr><td width="230" valign="top"><img src="../pictures/etsy-seasonal-collection.webp" width="210" alt="Unofficial example of Etsy&#x27;s email: Theme collection"></td><td valign="top">

**Kind:** [Newsletter](by-type.md#newsletter)

**Sent when:** Something that many talk about

**Timing:** When it is current<br><sub>Our guess from the words of the email</sub>

**Subject:** Names the collection

**Differs from the brand's usual look:** behind the email `#efecea`, the email `#faf8f5`, text `#312b36`, heading `#332f2e`, button `#332f2e`, words on the button `#faf8f5`

**From top to bottom:** background turns `#faf8f5`, logo, heading of 48 px, full-width picture, 400 px high, 2 paragraphs, grid of 2 by 3, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/etsy-olivia-rodrigo-festival-collection), 18 August 2026

**Unofficial example:** [a whole email built like this one](../templates/etsy-seasonal-collection.html), with a sender, words and pictures of our own

</td></tr></table>

---

Not connected to Etsy. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
