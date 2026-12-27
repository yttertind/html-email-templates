# Eventbrite emails: which ones they send, when, and how they look

Event tickets. 4 emails described. The same facts for code: [`eventbrite.json`](eventbrite.json).

<table><tr><td valign="top" width="170"><a href="#your-tickets"><img src="../pictures/eventbrite-ticket-confirmation.webp" width="150" alt="Picture: Your tickets"></a><br>Your tickets</td><td valign="top" width="170"><a href="#verify-your-address"><img src="sketches/eventbrite/verify.svg" width="150" alt="Picture: Verify your address"></a><br>Verify your address</td><td valign="top" width="170"><a href="#get-your-tickets"><img src="sketches/eventbrite/coming-up.svg" width="150" alt="Picture: Get your tickets"></a><br>Get your tickets</td><td valign="top" width="170"><a href="#how-was-it"><img src="sketches/eventbrite/rate.svg" width="150" alt="Picture: How was it"></a><br>How was it</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Verify your address](#verify-your-address) | Someone makes an account | At once | Our guess |
| [Your tickets](#your-tickets) | Someone orders tickets | At once | Our guess |
| [Get your tickets](#get-your-tickets) | The reader looked at an event and it is coming up | Days before | Our guess |
| [How was it](#how-was-it) | The event is over | In the days after | Our guess |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#f5f5f0` |
| **Text** | `#1e0a3c` |
| **Small print** | `#221d19` |
| **Accent** | `#1e0a3c` |
| **Font** | Benton Sans, then Helvetica, Arial, sans-serif |
| **Heading** | 28/34 px, weight 700, `#1e0a3c`, center |
| **Body text** | 20/30 px, `#1e0a3c` |
| **Logo** | The word, centered. |
| **Pictures** | The picture of the event is the whole top. The reminder looks like a paper ticket, 570 by 682. |

What makes an email look like Eventbrite:

- Title, day and place come together in the first lines.
- A reminder shows the event as a ticket that could be torn off.

## The emails

### Verify your address

<table><tr><td width="230" valign="top"><img src="sketches/eventbrite/verify.svg" width="210" alt="Sketch of Eventbrite&#x27;s email: Verify your address"></td><td valign="top">

**Kind:** [Verify email address](by-type.md#verify-email-address)

**Sent when:** Someone makes an account

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Verify your email address

**Differs from the brand's usual look:** button `#7ad108`

**From top to bottom:** logo, heading, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/verify-your-email-address-with-eventbrite), 17 August 2016

**Start from:** [Verify email address](../templates/verify-email.html)

</td></tr></table>

### Your tickets

<table><tr><td width="230" valign="top"><img src="../pictures/eventbrite-ticket-confirmation.webp" width="210" alt="Unofficial example of Eventbrite&#x27;s email: Your tickets"></td><td valign="top">

**Kind:** [Event ticket](by-type.md#event-ticket)

**Sent when:** Someone orders tickets

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your tickets for {event}

**From top to bottom:** logo, heading of 24 px, 1 paragraph, button, full-width picture, 240 px high, 3 fact rows (date, place, number of tickets), 3 fact rows (order), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-tickets-for-con-con-a-content-conference-for-startups), 17 November 2017

**Unofficial example:** [a whole email built like this one](../templates/eventbrite-ticket-confirmation.html), with a sender, words and pictures of our own

</td></tr></table>

### Get your tickets

<table><tr><td width="230" valign="top"><img src="sketches/eventbrite/coming-up.svg" width="210" alt="Sketch of Eventbrite&#x27;s email: Get your tickets"></td><td valign="top">

**Kind:** [Event invitation](by-type.md#event-invitation)

**Sent when:** The reader looked at an event and it is coming up

**Timing:** Days before<br><sub>Our guess from the words of the email</sub>

**Subject:** Get your tickets for {event}

**From top to bottom:** heading, smaller picture, 682 px high (a ticket with picture, title and time), button, heading, grid of 3 by 1 (similar events), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/get-your-tickets-for-dwell-open-house-los-angeles), 24 October 2025

**Start from:** [Vimeo webinar invitation](../templates/vimeo-webinar-invitation.html)

</td></tr></table>

### How was it

<table><tr><td width="230" valign="top"><img src="sketches/eventbrite/rate.svg" width="210" alt="Sketch of Eventbrite&#x27;s email: How was it"></td><td valign="top">

**Kind:** [Review request](by-type.md#review-request)

**Sent when:** The event is over

**Timing:** In the days after<br><sub>Our guess from the words of the email</sub>

**Subject:** How was it? Rate {event}

**From top to bottom:** logo, heading, smaller picture, 300 px high, stars to press, 1 paragraph, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/how-was-it-rate-dwell-open-house-los-angeles), 4 November 2025

**Start from:** [Etsy review request](../templates/etsy-review-request.html)

</td></tr></table>

---

Not connected to Eventbrite. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
