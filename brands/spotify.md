# Spotify emails: which ones they send, when, and how they look

Music streaming. 12 emails described. The same facts for code: [`spotify.json`](spotify.json).

<table><tr><td valign="top" width="170"><a href="#concerts-near-you"><img src="../pictures/spotify-concerts-near-you.webp" width="150" alt="Picture: Concerts near you"></a><br>Concerts near you</td><td valign="top" width="170"><a href="#confirm-your-account"><img src="sketches/spotify/confirm.svg" width="150" alt="Picture: Confirm your account"></a><br>Confirm your account</td><td valign="top" width="170"><a href="#log-in-without-a-password"><img src="sketches/spotify/login-link.svg" width="150" alt="Picture: Log in without a password"></a><br>Log in without a password</td><td valign="top" width="170"><a href="#login-code"><img src="sketches/spotify/login-code.svg" width="150" alt="Picture: Login code"></a><br>Login code</td><td valign="top" width="170"><a href="#new-login"><img src="sketches/spotify/new-login.svg" width="150" alt="Picture: New login"></a><br>New login</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Confirm your account](#confirm-your-account) | Someone signs up with an email address | At once | Our guess |
| [Log in without a password](#log-in-without-a-password) | Someone asks for a sign-in link | At once | Our guess |
| [Login code](#login-code) | Someone signs in without a password | At once. The code works once, for 20 minutes | Emails received |
| [New login](#new-login) | The account opens somewhere new | Within a minute after the login | Emails received |
| [Order confirmation](#order-confirmation) | Someone starts Premium | At once, with the receipt attached | Emails received |
| [Your plan goes on](#your-plan-goes-on) | The first month of a plan has passed | 30 days after the start | Emails received |
| [Concerts near you](#concerts-near-you) | Artists the reader plays have dates nearby | Regular | Our guess |
| [Playlists for you](#playlists-for-you) | The season changes | Seasonal | Our guess |
| [New music](#new-music) | Artists the reader follows release something | Weekly | Our guess |
| [For top fans](#for-top-fans) | The reader plays an artist a lot | When the goods come out | Our guess |
| [Free months](#free-months) | The reader has no paid plan | A few times a year, with a last call on one of the last days | Emails received |
| [Give a friend free months](#give-a-friend-free-months) | The reader has a paid plan | A month before the offer ends and again on the last days | Emails received |

## How they look

| | |
|---|---|
| **Width** | 480 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#000000` |
| **Small print** | `#88898c` |
| **Accent** | `#1db954` |
| **Font** | Spotify Mix (before: Circular), then Helvetica, Arial, sans-serif |
| **Heading** | 36 px, weight 700, `#000000`, center |
| **Body text** | 14 px, `#000000` |
| **Button** | `#1db954` with `#ffffff` words, 48 px high, corners 24 px, 14 px words |
| **Logo** | The logo with the word, 122 by 37, centered or left, and small in a pale gray footer (#f7f7f7). |
| **Pictures** | Square covers at the full width of 432 to 480 pixels. |
| **Dark** | Concert emails are black with coral (#ff7163). |

What makes an email look like Spotify:

- The email is narrow, 480 pixels, so it looks the same on phone and desktop.
- Each campaign has two loud colors of its own, such as mint and navy (#c3f0c8 and #1e3264), over the whole surface.
- Buttons are pills of 240 by 48 with 14 pixel bold capitals.

## The emails

### Confirm your account

<table><tr><td width="230" valign="top"><img src="sketches/spotify/confirm.svg" width="210" alt="Sketch of Spotify&#x27;s email: Confirm your account"></td><td valign="top">

**Kind:** [Verify email address](by-type.md#verify-email-address)

**Sent when:** Someone signs up with an email address

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Confirm your account

**From top to bottom:** full-width picture, 75 px high, heading, button, full-width picture, 269 px high (app picture), 2 paragraphs, full-width picture, 353 px high, button, footer on `#f7f7f7`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/confirm-your-account-spotify), 30 October 2020

**Start from:** [Verify email address](../templates/verify-email.html)

</td></tr></table>

### Log in without a password

<table><tr><td width="230" valign="top"><img src="sketches/spotify/login-link.svg" width="210" alt="Sketch of Spotify&#x27;s email: Log in without a password"></td><td valign="top">

**Kind:** [Sign-in link](by-type.md#sign-in-link)

**Sent when:** Someone asks for a sign-in link

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Log in to Spotify

**From top to bottom:** logo, heading, 1 paragraph, button, 4 paragraphs, footer on `#f7f7f7`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/log-in-to-spotify), 15 November 2023

**Start from:** [Magic link](../templates/magic-link.html)

</td></tr></table>

### Login code

<table><tr><td width="230" valign="top"><img src="sketches/spotify/login-code.svg" width="210" alt="Sketch of Spotify&#x27;s email: Login code"></td><td valign="top">

**Kind:** [Login code](by-type.md#login-code)

**Sent when:** Someone signs in without a password

**Timing:** At once. The code works once, for 20 minutes<br><sub>Seen in emails we received</sub>

**Subject:** Your Spotify login code: {code}

**From top to bottom:** logo, heading, 1 paragraph, code, 3 paragraphs, footer on `#f7f7f7`

**Source:** an email we received, 2026

**Start from:** [Login code](../templates/login-code.html)

</td></tr></table>

### New login

<table><tr><td width="230" valign="top"><img src="sketches/spotify/new-login.svg" width="210" alt="Sketch of Spotify&#x27;s email: New login"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** The account opens somewhere new

**Timing:** Within a minute after the login<br><sub>Seen in emails we received</sub>

**Subject:** New login to Spotify

**From top to bottom:** logo, heading, 1 paragraph, 2 fact rows (country, time), 3 paragraphs, button, footer on `#f7f7f7`

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Order confirmation

<table><tr><td width="230" valign="top"><img src="sketches/spotify/order.svg" width="210" alt="Sketch of Spotify&#x27;s email: Order confirmation"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** Someone starts Premium

**Timing:** At once, with the receipt attached<br><sub>Seen in emails we received</sub>

**Subject:** Order confirmation for {plan}

**From top to bottom:** logo, heading, tinted box (plan, date, invoice number), 5 paragraphs (terms for the renewal), footer on `#f7f7f7`

**Source:** an email we received, 2026

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Your plan goes on

<table><tr><td width="230" valign="top"><img src="sketches/spotify/renews.svg" width="210" alt="Sketch of Spotify&#x27;s email: Your plan goes on"></td><td valign="top">

**Kind:** [Renewal notice](by-type.md#renewal-notice)

**Sent when:** The first month of a plan has passed

**Timing:** 30 days after the start<br><sub>Seen in emails we received</sub>

**Subject:** We hope you like {plan}

**From top to bottom:** logo, heading, 5 paragraphs (the price, that it renews by itself, and how to stop it), footer on `#f7f7f7`

**Source:** an email we received, 2026

**Start from:** [Amazon Prime renewal notice](../templates/amazon-membership-renewal.html)

</td></tr></table>

### Concerts near you

<table><tr><td width="230" valign="top"><img src="../pictures/spotify-concerts-near-you.webp" width="210" alt="Unofficial example of Spotify&#x27;s email: Concerts near you"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** Artists the reader plays have dates nearby

**Timing:** Regular<br><sub>Our guess from the words of the email</sub>

**Subject:** Names the artists or the city

**Differs from the brand's usual look:** behind the email `#000000`, the email `#000000`, text `#ffffff`, button `#ff7163`

**From top to bottom:** background turns `#000000`, full-width picture, 108 px high, heading, grid of 2 by 1 (tour pictures), 2 paragraphs, 2 buttons, grid of 2 by 2, footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/spotify-upcoming-concerts), 28 July 2026

**Unofficial example:** [a whole email built like this one](../templates/spotify-concerts-near-you.html), with a sender, words and pictures of our own

</td></tr></table>

### Playlists for you

<table><tr><td width="230" valign="top"><img src="sketches/spotify/playlists.svg" width="210" alt="Sketch of Spotify&#x27;s email: Playlists for you"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** The season changes

**Timing:** Seasonal<br><sub>Our guess from the words of the email</sub>

**Subject:** Ties playlists to a season

**Differs from the brand's usual look:** the email `#c3f0c8`, text `#1e3264`, button `#1e3264`

**From top to bottom:** background turns `#c3f0c8`, logo, heading of 48 px, 1 paragraph, smaller picture, 432 px high (cover), heading of 24 px, button, smaller picture, 432 px high, heading of 24 px, button, footer on `#f7f7f7`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/personalized-playlist-recommendations-curated-just-for-your-taste-scarf-season), 30 November 2023

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### New music

<table><tr><td width="230" valign="top"><img src="sketches/spotify/release-radar.svg" width="210" alt="Sketch of Spotify&#x27;s email: New music"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** Artists the reader follows release something

**Timing:** Weekly<br><sub>Our guess from the words of the email</sub>

**Subject:** New music from artists you love, with {artist}

**From top to bottom:** 1 paragraph, full-width picture, 480 px high (cover), heading of 24 px, 1 paragraph, full-width picture, 480 px high, heading of 24 px, button, footer on `#f7f7f7`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/new-music-from-artists-you-love-with-a-winged-victory-for-the-sullen-on-your-release-radar-now), 20 May 2020

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### For top fans

<table><tr><td width="230" valign="top"><img src="sketches/spotify/merch.svg" width="210" alt="Sketch of Spotify&#x27;s email: For top fans"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** The reader plays an artist a lot

**Timing:** When the goods come out<br><sub>Our guess from the words of the email</sub>

**Subject:** For top fans: limited goods from {artist}

**From top to bottom:** logo, heading of 54 px, 2 paragraphs, round picture, smaller picture, 400 px high (the product), heading of 23 px, button, heading of 51 px, button, footer on `#f7f7f7`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/for-top-fans-limited-edition-merch-from-mac-demarco-and-more), 15 November 2023

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### Free months

<table><tr><td width="230" valign="top"><img src="sketches/spotify/free-months.svg" width="210" alt="Sketch of Spotify&#x27;s email: Free months"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** The reader has no paid plan

**Timing:** A few times a year, with a last call on one of the last days<br><sub>Seen in emails we received</sub>

**Subject:** {n} free months of Premium

**From top to bottom:** logo, heading, button, 2 paragraphs, full-width picture, 201 px high, button, footer on `#f7f7f7`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/groove-to-3-free-months-of-premium), 19 August 2022; an email we received, 2026

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### Give a friend free months

<table><tr><td width="230" valign="top"><img src="sketches/spotify/give-a-friend.svg" width="210" alt="Sketch of Spotify&#x27;s email: Give a friend free months"></td><td valign="top">

**Kind:** [Invite a friend](by-type.md#invite-a-friend)

**Sent when:** The reader has a paid plan

**Timing:** A month before the offer ends and again on the last days<br><sub>Seen in emails we received</sub>

**Subject:** Give a friend three months for free

**From top to bottom:** logo, full-width picture, 300 px high, heading, 2 paragraphs, button, 3 paragraphs, footer on `#f7f7f7`

**Source:** an email we received, 2026

</td></tr></table>

---

Not connected to Spotify. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
