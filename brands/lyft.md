# Lyft emails: which ones they send, when, and how they look

Rides. 5 emails described. The same facts for code: [`lyft.json`](lyft.json).

<table><tr><td valign="top" width="170"><a href="#ride-receipts-of-the-day"><img src="sketches/lyft/receipt.svg" width="150" alt="Picture: Ride receipts of the day"></a><br>Ride receipts of the day</td><td valign="top" width="170"><a href="#ride-pass-bought"><img src="sketches/lyft/pass.svg" width="150" alt="Picture: Ride pass bought"></a><br>Ride pass bought</td><td valign="top" width="170"><a href="#card-about-to-expire"><img src="sketches/lyft/card-expires.svg" width="150" alt="Picture: Card about to expire"></a><br>Card about to expire</td><td valign="top" width="170"><a href="#your-month"><img src="sketches/lyft/monthly.svg" width="150" alt="Picture: Your month"></a><br>Your month</td><td valign="top" width="170"><a href="#confirm-work-address"><img src="sketches/lyft/work-email.svg" width="150" alt="Picture: Confirm work address"></a><br>Confirm work address</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Ride receipts of the day](#ride-receipts-of-the-day) | The rides of the day are over | Once, with all rides of the day | The email says so |
| [Ride pass bought](#ride-pass-bought) | Someone buys a pass | Right after paying | Our guess |
| [Card about to expire](#card-about-to-expire) | The saved card is about to expire | Before the date on the card | Our guess |
| [Your month](#your-month) | A month is over | Monthly | The email says so |
| [Confirm work address](#confirm-work-address) | Someone adds a work address | At once | Our guess |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#11111f` |
| **Small print** | `#63637b` |
| **Accent** | `#ea0b8c` |
| **Font** | Lyft Pro, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 56/56 px, weight 700, `#11111f`, left |
| **Body text** | 16/22 px, `#11111f` |
| **Button** | `#ea0b8c` with `#ffffff` words, 68 px high, corners 40 px |
| **Logo** | The word in pink at the top. |
| **Pictures** | Drawings and phone pictures. The monthly recap is made of large pictures in pink and purple. |

What makes an email look like Lyft:

- Pink (#ea0b8c, later #ff00bf) is used for the button and hardly anywhere else.
- Big headings at 52 to 56 pixels, also in plain account emails.
- Buttons are pills.

## The emails

### Ride receipts of the day

<table><tr><td width="230" valign="top"><img src="sketches/lyft/receipt.svg" width="210" alt="Sketch of Lyft&#x27;s email: Ride receipts of the day"></td><td valign="top">

**Kind:** [Ride receipt](by-type.md#ride-receipt)

**Sent when:** The rides of the day are over

**Timing:** Once, with all rides of the day<br><sub>The email itself says so</sub>

**Subject:** Your receipt for rides on {date}

**From top to bottom:** logo, heading of 30 px, 4 fact rows (the first ride), 2 list items (picked up, dropped off), line, 4 fact rows (the next ride), large total, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-receipt-for-rides-on-april-12), 25 May 2022

**Start from:** [Uber trip receipt](../templates/uber-trip-receipt.html)

</td></tr></table>

### Ride pass bought

<table><tr><td width="230" valign="top"><img src="sketches/lyft/pass.svg" width="210" alt="Sketch of Lyft&#x27;s email: Ride pass bought"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** Someone buys a pass

**Timing:** Right after paying<br><sub>Our guess from the words of the email</sub>

**Subject:** Ride pass purchase confirmed

**Differs from the brand's usual look:** heading `#8d3a7f`, button `#ffffff`, words on the button `#000000`

**From top to bottom:** logo, heading of 56 px, 2 paragraphs, large total, 3 fact rows (how long it lasts), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/lyft-ride-pass-purchase-confirmed), 18 September 2019

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Card about to expire

<table><tr><td width="230" valign="top"><img src="sketches/lyft/card-expires.svg" width="210" alt="Sketch of Lyft&#x27;s email: Card about to expire"></td><td valign="top">

**Kind:** [Card about to expire](by-type.md#card-about-to-expire)

**Sent when:** The saved card is about to expire

**Timing:** Before the date on the card<br><sub>Our guess from the words of the email</sub>

**Subject:** Your card is about to expire

**Differs from the brand's usual look:** width 520 px

**From top to bottom:** logo, heading of 20 px, 2 paragraphs, button, smaller picture, 561 px high (phone that shows where to press), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-card-is-about-to-expire), 14 March 2018

**Start from:** [Failed payment](../templates/failed-payment.html)

</td></tr></table>

### Your month

<table><tr><td width="230" valign="top"><img src="sketches/lyft/monthly.svg" width="210" alt="Sketch of Lyft&#x27;s email: Your month"></td><td valign="top">

**Kind:** [Monthly recap](by-type.md#monthly-recap)

**Sent when:** A month is over

**Timing:** Monthly<br><sub>The email itself says so</sub>

**Subject:** Your month with Lyft

**From top to bottom:** logo, full-width picture, 400 px high (badges), full-width picture, 300 px high, full-width picture, 300 px high, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-daviss-month-with-lyft), 2018

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### Confirm work address

<table><tr><td width="230" valign="top"><img src="sketches/lyft/work-email.svg" width="210" alt="Sketch of Lyft&#x27;s email: Confirm work address"></td><td valign="top">

**Kind:** [Verify email address](by-type.md#verify-email-address)

**Sent when:** Someone adds a work address

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Confirm your email address to start riding for work

**From top to bottom:** logo, full-width picture, 286 px high, heading of 52 px, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/confirm-your-email-address-to-start-riding-for-work), 5 September 2019

**Start from:** [Verify email address](../templates/verify-email.html)

</td></tr></table>

---

Not connected to Lyft. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
