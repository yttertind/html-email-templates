# Booking.com emails: which ones they send, when, and how they look

Hotels and travel. 3 emails described. The same facts for code: [`booking-com.json`](booking-com.json).

<table><tr><td valign="top" width="170"><a href="#last-chance-of-a-sale"><img src="sketches/booking-com/sale.svg" width="150" alt="Picture: Last chance of a sale"></a><br>Last chance of a sale</td><td valign="top" width="170"><a href="#your-next-trip"><img src="sketches/booking-com/next-trip.svg" width="150" alt="Picture: Your next trip"></a><br>Your next trip</td><td valign="top" width="170"><a href="#city-guides"><img src="sketches/booking-com/city-guides.svg" width="150" alt="Picture: City guides"></a><br>City guides</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Last chance of a sale](#last-chance-of-a-sale) | A sale is about to end | On the last days | The email says so |
| [Your next trip](#your-next-trip) | The reader has travelled before | Not known | Our guess |
| [City guides](#city-guides) | The reader gets the newsletter | Not known | Our guess |

## How they look

| | |
|---|---|
| **Width** | 656 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#333333` |
| **Accent** | `#003580` |
| **Font** | System font, then -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif |
| **Heading** | 48/62 px, weight 700, `#ffffff`, left |
| **Body text** | 16 px, `#333333` |
| **Logo** | The word in white on a blue bar, with the member level at the right. |
| **Pictures** | Photos of places, in rows. |

What makes an email look like Booking.com:

- A blue field (#003b95) holds logo, level and headline.
- The member level is shown each time, as a reason to book here.

## The emails

### Last chance of a sale

<table><tr><td width="230" valign="top"><img src="sketches/booking-com/sale.svg" width="210" alt="Sketch of Booking.com&#x27;s email: Last chance of a sale"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** A sale is about to end

**Timing:** On the last days<br><sub>The email itself says so</sub>

**Subject:** Black Friday: last chance

**From top to bottom:** background turns `#003580`, logo, heading, 1 paragraph, button, background turns `#ffffff`, full-width picture, 260 px high, grid of 2 by 2 (places), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/bookingcom-black-friday-last-chance), 10 December 2022

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### Your next trip

<table><tr><td width="230" valign="top"><img src="sketches/booking-com/next-trip.svg" width="210" alt="Sketch of Booking.com&#x27;s email: Your next trip"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** The reader has travelled before

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** {first name}, your next adventure is calling

**From top to bottom:** background turns `#003b95`, logo, heading, button, background turns `#ffffff`, grid of 2 by 3 (places), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-your-next-adventure-is-calling), 8 August 2024

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### City guides

<table><tr><td width="230" valign="top"><img src="sketches/booking-com/city-guides.svg" width="210" alt="Sketch of Booking.com&#x27;s email: City guides"></td><td valign="top">

**Kind:** [Newsletter](by-type.md#newsletter)

**Sent when:** The reader gets the newsletter

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** 5 city guides for your next long weekend

**From top to bottom:** logo, heading of 28 px, full-width picture, 260 px high, heading of 20 px, 1 paragraph, full-width picture, 260 px high, heading of 20 px, 1 paragraph, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/5-city-guides-for-your-next-long-weekend-away), 14 July 2019

**Start from:** [Medium weekly digest](../templates/medium-weekly-digest.html)

</td></tr></table>

---

Not connected to Booking.com. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
