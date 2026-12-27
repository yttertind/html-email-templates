# Uber emails: which ones they send, when, and how they look

Rides and food delivery. 12 emails described. The same facts for code: [`uber.json`](uber.json).

<table><tr><td valign="top" width="170"><a href="#trip-receipt"><img src="../pictures/uber-trip-receipt.webp" width="150" alt="Picture: Trip receipt"></a><br>Trip receipt</td><td valign="top" width="170"><a href="#food-order-receipt"><img src="sketches/uber/eats-receipt.svg" width="150" alt="Picture: Food order receipt"></a><br>Food order receipt</td><td valign="top" width="170"><a href="#food-order-cancelled"><img src="sketches/uber/eats-cancelled.svg" width="150" alt="Picture: Food order cancelled"></a><br>Food order cancelled</td><td valign="top" width="170"><a href="#login-code"><img src="sketches/uber/login-code.svg" width="150" alt="Picture: Login code"></a><br>Login code</td><td valign="top" width="170"><a href="#used-on-a-new-device"><img src="sketches/uber/new-device.svg" width="150" alt="Picture: Used on a new device"></a><br>Used on a new device</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Trip receipt](#trip-receipt) | A ride ends | Within minutes after the ride | Emails received |
| [Food order receipt](#food-order-receipt) | A food order is placed or delivered | The same hour | Our guess |
| [Food order cancelled](#food-order-cancelled) | An order is stopped | At once | Our guess |
| [Login code](#login-code) | Someone signs in with an email address | At once | Emails received |
| [Used on a new device](#used-on-a-new-device) | The account opens on a new device | At once | Our guess |
| [Membership payment](#membership-payment) | Uber One is paid | Each time it renews | Our guess |
| [Your recent rides](#your-recent-rides) | A month has passed | Monthly | The email says so |
| [Welcome](#welcome) | Someone makes an account | Right after signing up | Our guess |
| [Account closes](#account-closes) | The account has not been used for a long time | 30 days before it closes | The email says so |
| [Gift from a friend](#gift-from-a-friend) | Someone sends you a gift card | At once, or on the day the sender picks | Our guess |
| [Food offer](#food-offer) | The reader has an unused discount | Not known | Our guess |
| [Privacy notice](#privacy-notice) | The privacy rules change | Once for each change | Emails received |

## How they look

| | |
|---|---|
| **Width** | 700 px |
| **Behind the email** | `#d6d6d5` |
| **The email itself** | `#ffffff` |
| **Text** | `#000000` |
| **Small print** | `#9d9da3` |
| **Accent** | `#000000` |
| **Font** | Uber Move, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 44/48 px, weight 500, `#000000`, left |
| **Body text** | 16/28 px, `#000000` |
| **Button** | `#000000` with `#ffffff` words, 48 px high, corners 0 px, 16 px words |
| **Logo** | The word Uber at the top left, 69 by 24. The total and the date stand small at the top right. |
| **Pictures** | Flat drawings, 144 by 144 in receipts and 700 by 200 to 350 in campaigns. |
| **Dark** | The footer is black. The email has no version for dark mode. |

What makes an email look like Uber:

- Older emails have square corners. The receipt of 2026 has boxes with corners of 16 pixels and gray pills (#f3f3f3).
- A receipt says thanks at 44 pixels and shows the total at 32, before any detail.
- The colored field behind the greeting tells products apart: gray (#e8e8e8) for rides, cream (#fff2d9) for food.
- The footer is black.

## The emails

### Trip receipt

<table><tr><td width="230" valign="top"><img src="../pictures/uber-trip-receipt.webp" width="210" alt="Unofficial example of Uber&#x27;s email: Trip receipt"></td><td valign="top">

**Kind:** [Ride receipt](by-type.md#ride-receipt)

**Sent when:** A ride ends

**Timing:** Within minutes after the ride<br><sub>Seen in emails we received</sub>

**Subject:** Your {weekday} {part of the day} trip with Uber

**Differs from the brand's usual look:** button `#f3f3f3`, words on the button `#000000`

**From top to bottom:** background turns `#e8e8e8`, logo, 1 paragraph (date, time), heading (thanks), smaller picture, 160 px high (drawing of the car), background turns `#ffffff`, large total, 2 fact rows (trip, tip), heading of 24 px (payment), 1 fact row (card), 2 buttons (pay another way, save as PDF), heading of 24 px (your trip), 1 list item (car, distance and minutes), map (beside the two addresses), a bordered box starts, 1 paragraph (the driver and the rating), button across the full width (rate or tip), the box ends, grid of 2 by 1 (help, lost things), footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/personal-your-tuesday-afternoon-trip-with-uber), 28 September 2023; an email we received, 2026

**Unofficial example:** [a whole email built like this one](../templates/uber-trip-receipt.html), with a sender, words and pictures of our own

</td></tr></table>

### Food order receipt

<table><tr><td width="230" valign="top"><img src="sketches/uber/eats-receipt.svg" width="210" alt="Sketch of Uber&#x27;s email: Food order receipt"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** A food order is placed or delivered

**Timing:** The same hour<br><sub>Our guess from the words of the email</sub>

**Subject:** Your {weekday} {part of the day} order with Uber Eats

**From top to bottom:** background turns `#fff2d9`, logo, 1 paragraph, heading (thanks), smaller picture, 144 px high, background turns `#ffffff`, large total, 5 fact rows, 2 buttons (rate, tip), 2 list items, footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/personal-your-saturday-morning-order-with-uber-eats), 21 September 2023

**Start from:** [Instacart order confirmation](../templates/instacart-order-confirmation.html)

</td></tr></table>

### Food order cancelled

<table><tr><td width="230" valign="top"><img src="sketches/uber/eats-cancelled.svg" width="210" alt="Sketch of Uber&#x27;s email: Food order cancelled"></td><td valign="top">

**Kind:** [Food order](by-type.md#food-order)

**Sent when:** An order is stopped

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** The receipt subject with the word canceled

**From top to bottom:** logo, 1 paragraph, heading, large total, 3 fact rows, footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/personal-your-saturday-morning-order-with-uber-eats-canceled), 23 September 2023

**Start from:** [Instacart order confirmation](../templates/instacart-order-confirmation.html)

</td></tr></table>

### Login code

<table><tr><td width="230" valign="top"><img src="sketches/uber/login-code.svg" width="210" alt="Sketch of Uber&#x27;s email: Login code"></td><td valign="top">

**Kind:** [Login code](by-type.md#login-code)

**Sent when:** Someone signs in with an email address

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** {code} and nothing else

**From top to bottom:** logo, heading, 2 paragraphs (never share the code), code, 1 paragraph (what to do if it was not you), footer

**Source:** an email we received, 2026

**Start from:** [Login code](../templates/login-code.html)

</td></tr></table>

### Used on a new device

<table><tr><td width="230" valign="top"><img src="sketches/uber/new-device.svg" width="210" alt="Sketch of Uber&#x27;s email: Used on a new device"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** The account opens on a new device

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your account was used on a new device

**Differs from the brand's usual look:** width 600 px

**From top to bottom:** logo, heading of 28 px, 2 paragraphs, 3 fact rows, 3 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-uber-account-was-used-on-a-new-device), 28 October 2018

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Membership payment

<table><tr><td width="230" valign="top"><img src="sketches/uber/membership.svg" width="210" alt="Sketch of Uber&#x27;s email: Membership payment"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** Uber One is paid

**Timing:** Each time it renews<br><sub>Our guess from the words of the email</sub>

**Subject:** Uber One payment confirmation

**From top to bottom:** logo, full-width picture, 300 px high, large total, button, 5 list items (what is included), 3 paragraphs, footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/uber-one-payment-confirmation), 9 October 2023

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Your recent rides

<table><tr><td width="230" valign="top"><img src="sketches/uber/recap.svg" width="210" alt="Sketch of Uber&#x27;s email: Your recent rides"></td><td valign="top">

**Kind:** [Monthly recap](by-type.md#monthly-recap)

**Sent when:** A month has passed

**Timing:** Monthly<br><sub>The email itself says so</sub>

**Subject:** Your recent rides with Uber

**Differs from the brand's usual look:** width 700 px

**From top to bottom:** logo, heading of 28 px, 1 paragraph, 3 large numbers, 2 list items, smaller picture, 338 px high (drawing), heading of 30 px, 1 paragraph, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/rider-recap-your-recent-rides-with-uber), 6 January 2018

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### Welcome

<table><tr><td width="230" valign="top"><img src="sketches/uber/welcome.svg" width="210" alt="Sketch of Uber&#x27;s email: Welcome"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone makes an account

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Welcome to Uber, {first name}

**From top to bottom:** logo, heading of 28 px, 1 paragraph, full-width picture, 350 px high, 1 paragraph, button, 3 list items, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-uber-smiles-davis-2), 28 March 2018

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Account closes

<table><tr><td width="230" valign="top"><img src="sketches/uber/closing.svg" width="210" alt="Sketch of Uber&#x27;s email: Account closes"></td><td valign="top">

**Kind:** [Account about to close](by-type.md#account-about-to-close)

**Sent when:** The account has not been used for a long time

**Timing:** 30 days before it closes<br><sub>The email itself says so</sub>

**Subject:** Your account closes in 30 days unless you log in

**From top to bottom:** logo, full-width picture, 201 px high, heading of 28 px, 4 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-uber-account-closes-in-30-days-unless-you-login), 27 October 2022

</td></tr></table>

### Gift from a friend

<table><tr><td width="230" valign="top"><img src="sketches/uber/gift.svg" width="210" alt="Sketch of Uber&#x27;s email: Gift from a friend"></td><td valign="top">

**Kind:** [Gift card](by-type.md#gift-card)

**Sent when:** Someone sends you a gift card

**Timing:** At once, or on the day the sender picks<br><sub>Our guess from the words of the email</sub>

**Subject:** {first name} has sent you an Uber gift

**From top to bottom:** logo, heading of 36 px, smaller picture, 206 px high (the card), heading of 36 px (amount), code, button, 2 paragraphs, grid of 2 by 1, footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-has-sent-you-an-uber-gift), 3 December 2025

</td></tr></table>

### Food offer

<table><tr><td width="230" valign="top"><img src="sketches/uber/eats-promo.svg" width="210" alt="Sketch of Uber&#x27;s email: Food offer"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** The reader has an unused discount

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** Unlock your Uber Eats promo

**Differs from the brand's usual look:** button `#276ef1`

**From top to bottom:** logo, full-width picture, 240 px high, heading, 1 paragraph, heading of 28 px (code), button, smaller picture, 320 px high, heading of 28 px, 3 paragraphs, footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/unlock-your-uber-eats-promo), 20 July 2022

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### Privacy notice

<table><tr><td width="230" valign="top"><img src="sketches/uber/privacy.svg" width="210" alt="Sketch of Uber&#x27;s email: Privacy notice"></td><td valign="top">

**Kind:** [Terms update](by-type.md#terms-update)

**Sent when:** The privacy rules change

**Timing:** Once for each change<br><sub>Seen in emails we received</sub>

**Subject:** We have updated our privacy notices

**From top to bottom:** logo, heading, 5 paragraphs, button, footer on `#000000`

**Source:** an email we received, 2026

</td></tr></table>

---

Not connected to Uber. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
