# Google emails: which ones they send, when, and how they look

Accounts and services. 5 emails described. The same facts for code: [`google.json`](google.json).

<table><tr><td valign="top" width="170"><a href="#new-sign-in"><img src="sketches/google/security-alert.svg" width="150" alt="Picture: New sign-in"></a><br>New sign-in</td><td valign="top" width="170"><a href="#you-shared-data-with-a-site"><img src="sketches/google/data-sharing.svg" width="150" alt="Picture: You shared data with a site"></a><br>You shared data with a site</td><td valign="top" width="170"><a href="#new-card"><img src="sketches/google/card-added.svg" width="150" alt="Picture: New card"></a><br>New card</td><td valign="top" width="170"><a href="#year-in-review"><img src="sketches/google/one-year.svg" width="150" alt="Picture: Year in review"></a><br>Year in review</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [New sign-in](#new-sign-in) | Someone signs in on a new device | At once, with a copy to the recovery address | Emails received |
| [You shared data with a site](#you-shared-data-with-a-site) | Someone uses Sign in with Google on a site for the first time | Within a minute | Emails received |
| [New card](#new-card) | A card is added | At once | Our guess |
| [Year in review](#year-in-review) | A year with Google One is over | January | The email says so |
| [Unused account](#unused-account) | The account has not been used for two years | Before anything is deleted, to the account and the recovery address | Brand's help pages |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#3c4043` |
| **Small print** | `#666666` |
| **Accent** | `#0b57d0` |
| **Font** | Google Sans, then Roboto, Helvetica, Arial, sans-serif |
| **Heading** | 22 px, weight 400, `#3c4043`, center |
| **Body text** | 14/24 px, `#3c4043` |
| **Button** | `#0b57d0` with `#ffffff` words, 48 px high, corners 60 px |
| **Logo** | The word, small, centered at the top of a box with a thin gray border. |
| **Pictures** | Flat drawings of about 317 by 168. |

What makes an email look like Google:

- The heading is large, light and centered, and says what happened in one line.
- The account it is about stands in a small pill with the picture and the address.
- One blue pill, 269 by 48.

## The emails

### New sign-in

<table><tr><td width="230" valign="top"><img src="sketches/google/security-alert.svg" width="210" alt="Sketch of Google&#x27;s email: New sign-in"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** Someone signs in on a new device

**Timing:** At once, with a copy to the recovery address<br><sub>Seen in emails we received</sub>

**Subject:** Security alert

**From top to bottom:** logo, heading, round picture (picture and address in a pill), 3 paragraphs, button, 2 paragraphs, footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### You shared data with a site

<table><tr><td width="230" valign="top"><img src="sketches/google/data-sharing.svg" width="210" alt="Sketch of Google&#x27;s email: You shared data with a site"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** Someone uses Sign in with Google on a site for the first time

**Timing:** Within a minute<br><sub>Seen in emails we received</sub>

**Subject:** You shared some account data with {site}

**From top to bottom:** logo, heading of 22 px, round picture, smaller picture, 168 px high, 4 list items (what was shared), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/google-account-data-sharing-notification), 18 August 2026; an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### New card

<table><tr><td width="230" valign="top"><img src="sketches/google/card-added.svg" width="210" alt="Sketch of Google&#x27;s email: New card"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** A card is added

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** {first name}, you added a new card to your account

**From top to bottom:** logo, heading, tinted box (the card), 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-you-added-a-new-card-to-your-google-account), 28 September 2023

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Year in review

<table><tr><td width="230" valign="top"><img src="sketches/google/one-year.svg" width="210" alt="Sketch of Google&#x27;s email: Year in review"></td><td valign="top">

**Kind:** [Year in review](by-type.md#year-in-review)

**Sent when:** A year with Google One is over

**Timing:** January<br><sub>The email itself says so</sub>

**Subject:** Your {year} Google One Year in Review

**From top to bottom:** logo, full-width picture, 260 px high, heading of 38 px, 3 large numbers, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-your-2024-google-one-year-in-review-is-here), 22 January 2025

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### Unused account

**Kind:** [Account about to close](by-type.md#account-about-to-close)

**Sent when:** The account has not been used for two years

**Timing:** Before anything is deleted, to the account and the recovery address<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://support.google.com/accounts/answer/12418290?hl=en), read 27 December 2026

---

Not connected to Google. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
