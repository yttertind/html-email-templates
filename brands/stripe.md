# Stripe emails: which ones they send, when, and how they look

Payments for businesses. 15 emails described. The same facts for code: [`stripe.json`](stripe.json).

<table><tr><td valign="top" width="170"><a href="#verify-your-address"><img src="sketches/stripe/verify.svg" width="150" alt="Picture: Verify your address"></a><br>Verify your address</td><td valign="top" width="170"><a href="#reset-your-password"><img src="sketches/stripe/reset.svg" width="150" alt="Picture: Reset your password"></a><br>Reset your password</td><td valign="top" width="170"><a href="#confirm-your-login"><img src="sketches/stripe/confirm-login.svg" width="150" alt="Picture: Confirm your login"></a><br>Confirm your login</td><td valign="top" width="170"><a href="#unknown-device"><img src="sketches/stripe/new-device.svg" width="150" alt="Picture: Unknown device"></a><br>Unknown device</td><td valign="top" width="170"><a href="#address-changed"><img src="sketches/stripe/email-changed.svg" width="150" alt="Picture: Address changed"></a><br>Address changed</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Verify your address](#verify-your-address) | A business signs up | At once | Our guess |
| [Reset your password](#reset-your-password) | Someone asks for a new password | At once | Our guess |
| [Confirm your login](#confirm-your-login) | A login looks unusual | At once | Our guess |
| [Unknown device](#unknown-device) | The account opens on a new device | At once | Emails received |
| [Address changed](#address-changed) | The email address of the account is changed | At once, to the old address | Emails received |
| [Finish setting up](#finish-setting-up) | An account was opened but cannot take payments yet | Days after signing up | Emails received |
| [Payment blocked](#payment-blocked) | Stripe stops a payment with high risk | At once | Our guess |
| [Payout on its way](#payout-on-its-way) | Money is sent to the bank | On each payout, with the day it should arrive | Emails received |
| [Tax invoice ready](#tax-invoice-ready) | A month is over and Stripe has taken fees | Between the 3rd and the 6th of the next month | Emails received |
| [Developer digest](#developer-digest) | The reader builds with Stripe | Monthly | Our guess |
| [Receipt to a customer](#receipt-to-a-customer) | A payment to a shop succeeds and the shop has turned receipts on | When the payment succeeds, never when it fails | Brand's help pages |
| [Payment failed, to a customer](#payment-failed-to-a-customer) | A subscription payment fails | After every failed attempt | Brand's help pages |
| [Trial ends, to a customer](#trial-ends-to-a-customer) | A free trial is about to end | 7 days before | Brand's help pages |
| [Card expires, to a customer](#card-expires-to-a-customer) | The saved card is about to expire | One month before | Brand's help pages |
| [Renewal, to a customer](#renewal-to-a-customer) | A subscription will renew | As many days before as the shop chooses | Brand's help pages |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#f6f9fc` |
| **The email itself** | `#ffffff` |
| **Text** | `#525f7f` |
| **Small print** | `#8898aa` |
| **Accent** | `#666ee8` |
| **Font** | System font, then -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif |
| **Heading** | 24/32 px, weight 400, `#32325d`, left |
| **Body text** | 16/24 px, `#525f7f` |
| **Button** | `#666ee8` with `#ffffff` words, 38 px high, corners 5 px, 16 px words |
| **Logo** | The word in the brand color at the top left inside the card. |
| **Pictures** | None in account emails. |
| **Dark** | The developer digest is navy (#0a2540) with 62 pixel headings. |

What makes an email look like Stripe:

- One white card on pale blue gray (#f6f9fc).
- The button fills the width of the text.
- A payment receipt takes its color and logo from the shop, not from Stripe.

## The emails

### Verify your address

<table><tr><td width="230" valign="top"><img src="sketches/stripe/verify.svg" width="210" alt="Sketch of Stripe&#x27;s email: Verify your address"></td><td valign="top">

**Kind:** [Verify email address](by-type.md#verify-email-address)

**Sent when:** A business signs up

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Verify your email to start using Stripe

**From top to bottom:** logo, 2 paragraphs, button across the full width, 3 paragraphs, line, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/verify-your-email-to-start-using-stripe), 2 June 2020

**Start from:** [Verify email address](../templates/verify-email.html)

</td></tr></table>

### Reset your password

<table><tr><td width="230" valign="top"><img src="sketches/stripe/reset.svg" width="210" alt="Sketch of Stripe&#x27;s email: Reset your password"></td><td valign="top">

**Kind:** [Password reset](by-type.md#password-reset)

**Sent when:** Someone asks for a new password

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Reset your Stripe password

**From top to bottom:** logo, 3 paragraphs, button across the full width, 3 paragraphs, line, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/reset-your-stripe-password), 25 June 2020

**Start from:** [Password reset](../templates/password-reset.html)

</td></tr></table>

### Confirm your login

<table><tr><td width="230" valign="top"><img src="sketches/stripe/confirm-login.svg" width="210" alt="Sketch of Stripe&#x27;s email: Confirm your login"></td><td valign="top">

**Kind:** [Login code](by-type.md#login-code)

**Sent when:** A login looks unusual

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Confirm your login

**From top to bottom:** logo, 3 paragraphs, 3 fact rows, button across the full width, 3 paragraphs, line, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/confirm-your-login), 14 March 2020

**Start from:** [Login code](../templates/login-code.html)

</td></tr></table>

### Unknown device

<table><tr><td width="230" valign="top"><img src="sketches/stripe/new-device.svg" width="210" alt="Sketch of Stripe&#x27;s email: Unknown device"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** The account opens on a new device

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** Unrecognized device signed in to your Stripe account

**From top to bottom:** logo, 2 paragraphs, 3 fact rows (platform, place, time), button across the full width, 2 paragraphs, line, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/unrecognized-device-signed-in-to-your-stripe-account), 25 June 2020; an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Address changed

<table><tr><td width="230" valign="top"><img src="sketches/stripe/email-changed.svg" width="210" alt="Sketch of Stripe&#x27;s email: Address changed"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** The email address of the account is changed

**Timing:** At once, to the old address<br><sub>Seen in emails we received</sub>

**Subject:** Your Stripe email address has changed

**From top to bottom:** logo, 3 paragraphs, line, footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Finish setting up

<table><tr><td width="230" valign="top"><img src="sketches/stripe/continue-setup.svg" width="210" alt="Sketch of Stripe&#x27;s email: Finish setting up"></td><td valign="top">

**Kind:** [Getting started](by-type.md#getting-started)

**Sent when:** An account was opened but cannot take payments yet

**Timing:** Days after signing up<br><sub>Seen in emails we received</sub>

**Subject:** Continue setting up your Stripe account

**From top to bottom:** logo, heading, 2 paragraphs, button across the full width, line, footer

**Source:** an email we received, 2026

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Payment blocked

<table><tr><td width="230" valign="top"><img src="sketches/stripe/blocked-payment.svg" width="210" alt="Sketch of Stripe&#x27;s email: Payment blocked"></td><td valign="top">

**Kind:** [Security alert](by-type.md#security-alert)

**Sent when:** Stripe stops a payment with high risk

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Stripe blocked a high risk payment on your account

**From top to bottom:** logo, heading, 2 paragraphs, button across the full width, 3 paragraphs, line, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/stripe-blocked-a-high-risk-payment-on-your-account), 5 October 2020

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Payout on its way

<table><tr><td width="230" valign="top"><img src="sketches/stripe/payout.svg" width="210" alt="Sketch of Stripe&#x27;s email: Payout on its way"></td><td valign="top">

**Kind:** [Money moved](by-type.md#money-moved)

**Sent when:** Money is sent to the bank

**Timing:** On each payout, with the day it should arrive<br><sub>Seen in emails we received</sub>

**Subject:** Your {amount} payout for {business} is on the way

**From top to bottom:** logo, heading (the amount), 4 fact rows (amount, arrival, bank account, payout number), button across the full width, 4 paragraphs (what to do if the money does not arrive), line, footer

**Source:** an email we received, 2026

**Start from:** [Uber trip receipt](../templates/uber-trip-receipt.html)

</td></tr></table>

### Tax invoice ready

<table><tr><td width="230" valign="top"><img src="sketches/stripe/tax-invoice.svg" width="210" alt="Sketch of Stripe&#x27;s email: Tax invoice ready"></td><td valign="top">

**Kind:** [Invoice](by-type.md#invoice)

**Sent when:** A month is over and Stripe has taken fees

**Timing:** Between the 3rd and the 6th of the next month<br><sub>Seen in emails we received</sub>

**Subject:** A new {business} tax invoice is available

**From top to bottom:** logo, heading, 1 paragraph, button across the full width, line, footer

**Source:** an email we received, 2026

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Developer digest

<table><tr><td width="230" valign="top"><img src="sketches/stripe/digest.svg" width="210" alt="Sketch of Stripe&#x27;s email: Developer digest"></td><td valign="top">

**Kind:** [Newsletter](by-type.md#newsletter)

**Sent when:** The reader builds with Stripe

**Timing:** Monthly<br><sub>Our guess from the words of the email</sub>

**Subject:** Stripe Developer Digest: {main news}

**Differs from the brand's usual look:** behind the email `#0a2540`, the email `#0a2540`, text `#c4ccd8`

**From top to bottom:** background turns `#0a2540`, logo, heading of 62 px, 1 paragraph, heading of 36 px, full-width picture, 372 px high, 4 paragraphs, button, 2 list items, footer on `#0a2540`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/stripe-developer-digest-workbench-is-now-available-to-everyone), 6 November 2024

**Start from:** [Medium weekly digest](../templates/medium-weekly-digest.html)

</td></tr></table>

### Receipt to a customer

<table><tr><td width="230" valign="top"><img src="sketches/stripe/customer-receipt.svg" width="210" alt="Sketch of Stripe&#x27;s email: Receipt to a customer"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** A payment to a shop succeeds and the shop has turned receipts on

**Timing:** When the payment succeeds, never when it fails<br><sub>The brand's help pages say so</sub>

**Subject:** Your receipt from {business} #{number}

**Differs from the brand's usual look:** width 480 px

**From top to bottom:** round picture (logo of the shop), 1 paragraph, large total (amount and paid date), 3 fact rows, 2 buttons (invoice, receipt), tinted box, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-receipt-from-airdna-2617-7838), 5 May 2021; [the brand's help page](https://docs.stripe.com/receipts), read 27 December 2026

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Payment failed, to a customer

**Kind:** [Failed payment](by-type.md#failed-payment)

**Sent when:** A subscription payment fails

**Timing:** After every failed attempt<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://docs.stripe.com/billing/revenue-recovery/customer-emails), read 27 December 2026

**Start from:** [Failed payment](../templates/failed-payment.html)

### Trial ends, to a customer

**Kind:** [Trial ending](by-type.md#trial-ending)

**Sent when:** A free trial is about to end

**Timing:** 7 days before<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://docs.stripe.com/billing/revenue-recovery/customer-emails), read 27 December 2026

**Start from:** [Slack trial ending](../templates/slack-trial-ends.html)

### Card expires, to a customer

**Kind:** [Card about to expire](by-type.md#card-about-to-expire)

**Sent when:** The saved card is about to expire

**Timing:** One month before<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://docs.stripe.com/billing/revenue-recovery/customer-emails), read 27 December 2026

**Start from:** [Failed payment](../templates/failed-payment.html)

### Renewal, to a customer

**Kind:** [Renewal notice](by-type.md#renewal-notice)

**Sent when:** A subscription will renew

**Timing:** As many days before as the shop chooses<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://docs.stripe.com/billing/revenue-recovery/customer-emails), read 27 December 2026

**Start from:** [Amazon Prime renewal notice](../templates/amazon-membership-renewal.html)

---

Not connected to Stripe. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
