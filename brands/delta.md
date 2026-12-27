# Delta Air Lines emails: which ones they send, when, and how they look

Flights. 5 emails described. The same facts for code: [`delta.json`](delta.json).

<table><tr><td valign="top" width="170"><a href="#flight-booked"><img src="../pictures/delta-flight-confirmation.webp" width="150" alt="Picture: Flight booked"></a><br>Flight booked</td><td valign="top" width="170"><a href="#your-trip"><img src="sketches/delta/trip-details.svg" width="150" alt="Picture: Your trip"></a><br>Your trip</td><td valign="top" width="170"><a href="#what-waits-on-board"><img src="sketches/delta/on-board.svg" width="150" alt="Picture: What waits on board"></a><br>What waits on board</td><td valign="top" width="170"><a href="#miles-statement"><img src="sketches/delta/miles.svg" width="150" alt="Picture: Miles statement"></a><br>Miles statement</td><td valign="top" width="170"><a href="#halfway-to-your-status"><img src="sketches/delta/status.svg" width="150" alt="Picture: Halfway to your status"></a><br>Halfway to your status</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Flight booked](#flight-booked) | A flight is paid | At once | Our guess |
| [Your trip](#your-trip) | The flight is coming up | Days before | Our guess |
| [What waits on board](#what-waits-on-board) | The flight is close | Days before | Our guess |
| [Miles statement](#miles-statement) | A month is over | Monthly | The email says so |
| [Halfway to your status](#halfway-to-your-status) | Half the year has passed | July | The email says so |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#fffffe` |
| **The email itself** | `#fffffe` |
| **Text** | `#0b1f66` |
| **Small print** | `#7c828a` |
| **Accent** | `#0b1f66` |
| **Font** | Whitney Condensed, then Arial, Helvetica, sans-serif |
| **Heading** | 36/40 px, weight 400, `#0b1f66`, center |
| **Body text** | 14/20 px, `#7c828a` |
| **Logo** | At the top left. Name, member number, status and miles stand at the top right. |
| **Pictures** | A wide photo of the place, 600 by 383. |
| **Dark** | The top of the flight confirmation is navy (#091426). The rest is white. |

What makes an email look like Delta Air Lines:

- The airport codes are the heading, up to 72 pixels.
- The corner with status and miles is in every email.
- Close to the flight, the email turns practical: small tiles with one task each.

## The emails

### Flight booked

<table><tr><td width="230" valign="top"><img src="../pictures/delta-flight-confirmation.webp" width="210" alt="Unofficial example of Delta Air Lines&#x27;s email: Flight booked"></td><td valign="top">

**Kind:** [Booking confirmation](by-type.md#booking-confirmation)

**Sent when:** A flight is paid

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your flight confirmation: {airport}

**From top to bottom:** background turns `#091426`, logo, 1 paragraph (member line), heading of 42 px (from and to), 1 paragraph (confirmation number), background turns `#fffffe`, 4 fact rows (the flights), 3 fact rows (passengers, seats), large total, 3 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/delta-air-lines-flight-confirmation-slc), 31 July 2026

**Unofficial example:** [a whole email built like this one](../templates/delta-flight-confirmation.html), with a sender, words and pictures of our own

</td></tr></table>

### Your trip

<table><tr><td width="230" valign="top"><img src="sketches/delta/trip-details.svg" width="210" alt="Sketch of Delta Air Lines&#x27;s email: Your trip"></td><td valign="top">

**Kind:** [Trip reminder](by-type.md#trip-reminder)

**Sent when:** The flight is coming up

**Timing:** Days before<br><sub>Our guess from the words of the email</sub>

**Subject:** Your {from} to {to} trip details

**From top to bottom:** logo, 1 paragraph, heading of 72 px (airport codes), 2 paragraphs, button, grid of 2 by 2 (tips), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-bna-txl-trip-details), 14 March 2020

**Start from:** [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html)

</td></tr></table>

### What waits on board

<table><tr><td width="230" valign="top"><img src="sketches/delta/on-board.svg" width="210" alt="Sketch of Delta Air Lines&#x27;s email: What waits on board"></td><td valign="top">

**Kind:** [Trip reminder](by-type.md#trip-reminder)

**Sent when:** The flight is close

**Timing:** Days before<br><sub>Our guess from the words of the email</sub>

**Subject:** What you can look forward to on your flight to {city}

**From top to bottom:** logo, 1 paragraph, full-width picture, 383 px high, heading, 2 paragraphs, grid of 2 by 2 (food, films, wifi), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/what-you-can-look-forward-to-on-your-flight-to-sfo), 8 May 2023

**Start from:** [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html)

</td></tr></table>

### Miles statement

<table><tr><td width="230" valign="top"><img src="sketches/delta/miles.svg" width="210" alt="Sketch of Delta Air Lines&#x27;s email: Miles statement"></td><td valign="top">

**Kind:** [Monthly recap](by-type.md#monthly-recap)

**Sent when:** A month is over

**Timing:** Monthly<br><sub>The email itself says so</sub>

**Subject:** Your {month} SkyMiles statement is here

**From top to bottom:** logo, 1 paragraph, heading, 3 large numbers, full-width picture, 260 px high, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/matthew-your-november-skymiles-statement-is-here), 26 April 2021

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### Halfway to your status

<table><tr><td width="230" valign="top"><img src="sketches/delta/status.svg" width="210" alt="Sketch of Delta Air Lines&#x27;s email: Halfway to your status"></td><td valign="top">

**Kind:** [Loyalty and rewards](by-type.md#loyalty-and-rewards)

**Sent when:** Half the year has passed

**Timing:** July<br><sub>The email itself says so</sub>

**Subject:** Your mid-year Medallion check-in

**From top to bottom:** logo, 1 paragraph, heading, progress line (on the way to the next level), 2 paragraphs, button, grid of 2 by 1, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-mid-year-medallion-check-in), 1 August 2022

**Start from:** [Starbucks rewards](../templates/starbucks-rewards.html)

</td></tr></table>

---

Not connected to Delta Air Lines. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
