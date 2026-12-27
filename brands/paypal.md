# PayPal emails: which ones they send, when, and how they look

Payments. 4 emails described. The same facts for code: [`paypal.json`](paypal.json).

<table><tr><td valign="top" width="170"><a href="#receipt-for-a-payment"><img src="sketches/paypal/receipt.svg" width="150" alt="Picture: Receipt for a payment"></a><br>Receipt for a payment</td><td valign="top" width="170"><a href="#money-in-your-account"><img src="sketches/paypal/money-waiting.svg" width="150" alt="Picture: Money in your account"></a><br>Money in your account</td><td valign="top" width="170"><a href="#monthly-statement"><img src="sketches/paypal/statement.svg" width="150" alt="Picture: Monthly statement"></a><br>Monthly statement</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Receipt for a payment](#receipt-for-a-payment) | A payment goes through | At once | Our guess |
| [Money in your account](#money-in-your-account) | There is unused money in the account | Not known | Our guess |
| [Monthly statement](#monthly-statement) | A month is over | Monthly | The email says so |
| [Policy update](#policy-update) | The terms change | Before the change | Emails received |

## How they look

| | |
|---|---|
| **Width** | 640 px |
| **Behind the email** | `#faf8f5` |
| **The email itself** | `#ffffff` |
| **Text** | `#001435` |
| **Accent** | `#142c8e` |
| **Font** | PayPal Open, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 32/38 px, weight 500, `#001c64`, left |
| **Body text** | 14 px, `#001435` |
| **Button** | `#142c8e` with `#ffffff` words, 50 px high, corners 50 px, 18 px words |
| **Logo** | The mark, small, top left. |
| **Pictures** | Few. A field of color (#ffd140) takes their place. |

What makes an email look like PayPal:

- Navy headings (#001c64) in place of black.
- Pills of 250 by 50.
- A payment is told three times: in the heading, in a table of facts and in the total.

## The emails

### Receipt for a payment

<table><tr><td width="230" valign="top"><img src="sketches/paypal/receipt.svg" width="210" alt="Sketch of PayPal&#x27;s email: Receipt for a payment"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** A payment goes through

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Receipt for your payment to {shop}

**From top to bottom:** logo, heading, 1 paragraph, grid of 2 by 2 (number, date, shop, address), line, 4 fact rows, large total, 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/receipt-for-your-payment-to-ebay-inc-shipping), 30 October 2022

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Money in your account

<table><tr><td width="230" valign="top"><img src="sketches/paypal/money-waiting.svg" width="210" alt="Sketch of PayPal&#x27;s email: Money in your account"></td><td valign="top">

**Kind:** [Money moved](by-type.md#money-moved)

**Sent when:** There is unused money in the account

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** There is money in your account

**Differs from the brand's usual look:** behind the email `#ffd140`, the email `#ffd140`

**From top to bottom:** background turns `#ffd140`, logo, heading of 56 px, 2 paragraphs, button, background turns `#ffffff`, 3 list items, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/theres-money-in-your-account-with-paypal), 17 February 2023

**Start from:** [Uber trip receipt](../templates/uber-trip-receipt.html)

</td></tr></table>

### Monthly statement

<table><tr><td width="230" valign="top"><img src="sketches/paypal/statement.svg" width="210" alt="Sketch of PayPal&#x27;s email: Monthly statement"></td><td valign="top">

**Kind:** [Monthly recap](by-type.md#monthly-recap)

**Sent when:** A month is over

**Timing:** Monthly<br><sub>The email itself says so</sub>

**Subject:** Your {month} account statement is available

**Differs from the brand's usual look:** width 700 px

**From top to bottom:** logo, heading of 30 px, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-your-june-account-statement-is-available), 18 August 2017

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### Policy update

**Kind:** [Terms update](by-type.md#terms-update)

**Sent when:** The terms change

**Timing:** Before the change<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

---

Not connected to PayPal. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
