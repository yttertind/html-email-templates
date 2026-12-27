# Airbnb emails: which ones they send, when, and how they look

Places to stay. 13 emails described. The same facts for code: [`airbnb.json`](airbnb.json).

<table><tr><td valign="top" width="170"><a href="#booking-confirmed-with-receipt"><img src="../pictures/airbnb-booking-confirmed.webp" width="150" alt="Picture: Booking confirmed with receipt"></a><br>Booking confirmed with receipt</td><td valign="top" width="170"><a href="#welcome"><img src="sketches/airbnb/welcome.svg" width="150" alt="Picture: Welcome"></a><br>Welcome</td><td valign="top" width="170"><a href="#code-or-new-sign-in"><img src="sketches/airbnb/login-code.svg" width="150" alt="Picture: Code or new sign-in"></a><br>Code or new sign-in</td><td valign="top" width="170"><a href="#booking-request-sent"><img src="sketches/airbnb/request-sent.svg" width="150" alt="Picture: Booking request sent"></a><br>Booking request sent</td><td valign="top" width="170"><a href="#pack-your-bags"><img src="sketches/airbnb/reminder.svg" width="150" alt="Picture: Pack your bags"></a><br>Pack your bags</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Welcome](#welcome) | Someone makes an account | Right after signing up | Our guess |
| [Code or new sign-in](#code-or-new-sign-in) | Someone signs in on a new device | At once | Emails received |
| [Booking request sent](#booking-request-sent) | A guest asks for a place that the host must approve | At once. The host has 24 hours to answer | Emails received |
| [Booking confirmed with receipt](#booking-confirmed-with-receipt) | The host accepts, or the place can be booked at once | Within a minute | Emails received |
| [Pack your bags](#pack-your-bags) | A stay is coming up | Two days before check-in, and also eight days before when it was booked early | Emails received |
| [Welcome to the place](#welcome-to-the-place) | It is the day of arrival | In the afternoon of check-in day | Emails received |
| [Message from the host](#message-from-the-host) | Host or guest writes in the app | At once. All messages about one stay are kept in one thread | Emails received |
| [Write a review](#write-a-review) | The guest has checked out | On check-out day, then a reminder two days later with the last date. Reviews close 14 days after check-out | Emails received |
| [You got a review](#you-got-a-review) | The other side has written a review | At once when both have written, or after 14 days | Emails received |
| [Gift card receipt](#gift-card-receipt) | Someone buys a gift card | Right after paying | Our guess |
| [Places to dream about](#places-to-dream-about) | The reader has not booked for a while | Seasonal | Our guess |
| [Big launch](#big-launch) | A new version of the service | Once, on launch day | Our guess |
| [Tip for hosts](#tip-for-hosts) | Hosts get a new tool | Once | Our guess |

## How they look

| | |
|---|---|
| **Width** | 640 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#222222` |
| **Small print** | `#6a6a6a` |
| **Accent** | `#ff385c` |
| **Font** | Airbnb Cereal, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 32/36 px, weight 800, `#222222`, left |
| **Body text** | 18/28 px, `#222222` |
| **Button** | `#ff385c` with `#ffffff` words, 56 px high, corners 8 px, 18 px words |
| **Logo** | A 32 pixel mark at the top left. |
| **Pictures** | Photos run from edge to edge, 638 pixels wide and 330 to 790 high. |

What makes an email look like Airbnb:

- Large photos do the selling and the words stay at 18 pixels.
- Headings are extra bold (800) with little space between lines, up to 64 pixels in a launch.
- The main button is either pink (#ff385c) or black (#222222), never both in one email.

## The emails

### Welcome

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/welcome.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Welcome"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone makes an account

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Welcome to Airbnb

**From top to bottom:** logo, full-width picture, 255 px high, full-width picture, 517 px high (photo), 1 paragraph, button, heading of 22 px, 1 paragraph, outlined button, heading of 22 px, 1 paragraph, outlined button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-airbnb-2), 19 June 2023

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Code or new sign-in

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/login-code.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Code or new sign-in"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** Someone signs in on a new device

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** Account activity: new login from {browser} with {system}

**From top to bottom:** logo, heading, 3 paragraphs, button, 2 paragraphs, footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Booking request sent

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/request-sent.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Booking request sent"></td><td valign="top">

**Kind:** [Booking confirmation](by-type.md#booking-confirmation)

**Sent when:** A guest asks for a place that the host must approve

**Timing:** At once. The host has 24 hours to answer<br><sub>Seen in emails we received</sub>

**Subject:** Booking request sent to {place}

**From top to bottom:** logo, heading, 2 paragraphs (not confirmed yet), full-width picture, 330 px high, 4 fact rows, button, footer

**Source:** an email we received, 2026

**Start from:** [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html)

</td></tr></table>

### Booking confirmed with receipt

<table><tr><td width="230" valign="top"><img src="../pictures/airbnb-booking-confirmed.webp" width="210" alt="Unofficial example of Airbnb&#x27;s email: Booking confirmed with receipt"></td><td valign="top">

**Kind:** [Booking confirmation](by-type.md#booking-confirmation)

**Sent when:** The host accepts, or the place can be booked at once

**Timing:** Within a minute<br><sub>Seen in emails we received</sub>

**Subject:** Confirmed: here is your receipt for {dates}

**From top to bottom:** logo, heading, full-width picture, 330 px high (the place), 1 paragraph (its name and host), 2 fact rows (check-in, check-out), 2 paragraphs (address with a link to directions), 1 fact row (guests), button, 3 list items (house rules, safety, cancellation), 4 fact rows (price), 1 fact row (payment), outlined button (receipt), 2 paragraphs (how to reach the host and Airbnb), footer

**Source:** an email we received, 2026

**Unofficial example:** [a whole email built like this one](../templates/airbnb-booking-confirmed.html), with a sender, words and pictures of our own

</td></tr></table>

### Pack your bags

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/reminder.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Pack your bags"></td><td valign="top">

**Kind:** [Trip reminder](by-type.md#trip-reminder)

**Sent when:** A stay is coming up

**Timing:** Two days before check-in, and also eight days before when it was booked early<br><sub>Seen in emails we received</sub>

**Subject:** Reservation reminder: {date}

**From top to bottom:** logo, heading, 1 paragraph, full-width picture, 330 px high (the place), 1 paragraph, 2 fact rows (check-in, check-out), 2 paragraphs (address with a link to directions), button, 1 fact row (guests), 3 list items (house rules, safety, what to bring), full-width picture, 200 px high (rental cars), outlined button, footer

**Source:** an email we received, 2026

**Start from:** [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html)

</td></tr></table>

### Welcome to the place

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/arrival.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Welcome to the place"></td><td valign="top">

**Kind:** [Trip reminder](by-type.md#trip-reminder)

**Sent when:** It is the day of arrival

**Timing:** In the afternoon of check-in day<br><sub>Seen in emails we received</sub>

**Subject:** Welcome to {place}, {first name}

**From top to bottom:** logo, heading, 2 paragraphs, button (write to the host), 3 list items, footer

**Source:** an email we received, 2026

**Start from:** [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html)

</td></tr></table>

### Message from the host

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/host-message.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Message from the host"></td><td valign="top">

**Kind:** [New message](by-type.md#new-message)

**Sent when:** Host or guest writes in the app

**Timing:** At once. All messages about one stay are kept in one thread<br><sub>Seen in emails we received</sub>

**Subject:** RE: Reservation for {place}, {dates}

**From top to bottom:** logo, heading of 22 px, round picture, 4 paragraphs (the message), button (answer), line, 3 fact rows (the booking), footer

**Source:** an email we received, 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

</td></tr></table>

### Write a review

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/review.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Write a review"></td><td valign="top">

**Kind:** [Review request](by-type.md#review-request)

**Sent when:** The guest has checked out

**Timing:** On check-out day, then a reminder two days later with the last date. Reviews close 14 days after check-out<br><sub>Seen in emails we received</sub>

**Subject:** Write a review of {host}

**From top to bottom:** logo, heading, stars to press (five faces from terrible to great, each a link), heading of 22 px, 4 paragraphs (why reviews matter, and that nobody sees one before both are written), button, footer

**Source:** an email we received, 2026; [the brand's help page](https://www.airbnb.com/help/article/13), read 27 December 2026

**Start from:** [Etsy review request](../templates/etsy-review-request.html)

</td></tr></table>

### You got a review

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/host-reviewed.svg" width="210" alt="Sketch of Airbnb&#x27;s email: You got a review"></td><td valign="top">

**Kind:** [Review request](by-type.md#review-request)

**Sent when:** The other side has written a review

**Timing:** At once when both have written, or after 14 days<br><sub>Seen in emails we received</sub>

**Subject:** {host} wrote a review

**From top to bottom:** logo, heading, round picture, 2 paragraphs, button, footer

**Source:** an email we received, 2026; [the brand's help page](https://www.airbnb.com/help/article/13), read 27 December 2026

**Start from:** [Etsy review request](../templates/etsy-review-request.html)

</td></tr></table>

### Gift card receipt

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/gift.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Gift card receipt"></td><td valign="top">

**Kind:** [Gift card](by-type.md#gift-card)

**Sent when:** Someone buys a gift card

**Timing:** Right after paying<br><sub>Our guess from the words of the email</sub>

**Subject:** Your Airbnb gift confirmation

**From top to bottom:** logo, heading of 22 px, smaller picture, 70 px high (the card), 5 fact rows, 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-airbnb-gift-confirmation), 8 October 2019

</td></tr></table>

### Places to dream about

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/inspiration.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Places to dream about"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** The reader has not booked for a while

**Timing:** Seasonal<br><sub>Our guess from the words of the email</sub>

**Subject:** Teases with a kind of trip, such as a lake

**From top to bottom:** logo, full-width picture, 329 px high, full-width picture, 514 px high (photo), 2 paragraphs, button, full-width picture, 560 px high, heading, 1 paragraph, full-width picture, 440 px high, heading, 1 paragraph, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-lake-vacay-wont-book-itself), 18 July 2023

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### Big launch

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/launch.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Big launch"></td><td valign="top">

**Kind:** [Product launch](by-type.md#product-launch)

**Sent when:** A new version of the service

**Timing:** Once, on launch day<br><sub>Our guess from the words of the email</sub>

**Subject:** Says that everything is new

**From top to bottom:** logo, full-width picture, 339 px high (film still), 2 paragraphs, button, heading, full-width picture, 333 px high, 1 paragraph, button, heading, full-width picture, 392 px high, 1 paragraph, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/introducing-a-whole-new-airbnb), 25 July 2025

**Start from:** [Apple product launch](../templates/apple-product-launch.html)

</td></tr></table>

### Tip for hosts

<table><tr><td width="230" valign="top"><img src="sketches/airbnb/host-tip.svg" width="210" alt="Sketch of Airbnb&#x27;s email: Tip for hosts"></td><td valign="top">

**Kind:** [New feature](by-type.md#new-feature)

**Sent when:** Hosts get a new tool

**Timing:** Once<br><sub>Our guess from the words of the email</sub>

**Subject:** Names the new tool

**From top to bottom:** logo, heading of 64 px, full-width picture, 305 px high, 2 paragraphs, button, heading of 22 px, 4 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/all-new-checkout-instructions-are-here), 18 August 2023

**Start from:** [Figma release notes](../templates/figma-release-notes.html)

</td></tr></table>

---

Not connected to Airbnb. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
