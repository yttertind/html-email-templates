# Vercel emails: which ones they send, when, and how they look

Web hosting. 9 emails described. The same facts for code: [`vercel.json`](vercel.json).

<table><tr><td valign="top" width="170"><a href="#weekly-usage"><img src="../pictures/vercel-weekly-usage.webp" width="150" alt="Picture: Weekly usage"></a><br>Weekly usage</td><td valign="top" width="170"><a href="#get-started"><img src="sketches/vercel/activation.svg" width="150" alt="Picture: Get started"></a><br>Get started</td><td valign="top" width="170"><a href="#year-in-review"><img src="sketches/vercel/year.svg" width="150" alt="Picture: Year in review"></a><br>Year in review</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Get started](#get-started) | Someone makes a free account | Right after signing up | Our guess |
| [Weekly usage](#weekly-usage) | A week of use | Weekly, on the same weekday | Emails received |
| [Year in review](#year-in-review) | The year is ending | Mid December, with numbers up to the end of November | Emails received |
| [New sign-in](#new-sign-in) | Someone signs in from a new device | At once | Emails received |
| [Domain needs setup](#domain-needs-setup) | A domain points to the wrong place | Gathered in one email | Emails received |
| [Deployment failed](#deployment-failed) | A deployment fails | At once, unless it is seen in the app first | Brand's help pages |
| [Domain renews](#domain-renews) | A domain will renew by itself | About 30 days and 5 days before. Without automatic renewal: about 60 and 35 days before it expires | Brand's help pages |
| [Close to a limit](#close-to-a-limit) | Usage passes a threshold | At once | Brand's help pages |
| [Payment failed](#payment-failed) | An invoice cannot be paid | At once | Brand's help pages |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#000000` |
| **Small print** | `#8f8f8f` |
| **Accent** | `#000000` |
| **Font** | Geist, then -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif |
| **Heading** | 24/32 px, weight 500, `#000000`, center |
| **Body text** | 14 px, `#000000` |
| **Button** | `#000000` with `#ffffff` words, 51 px high, pill shaped, 16 px words |
| **Logo** | The black triangle, centered. |
| **Pictures** | None in account emails. |
| **Dark** | The email after sign-up has its own version for dark mode (#0a0a0a) with a white button. |

What makes an email look like Vercel:

- Black, white and gray. No other color.
- The email to a new user shows the command to type, in a box.
- Usage is a plain table with the name at the left and the number at the right.

## The emails

### Get started

<table><tr><td width="230" valign="top"><img src="sketches/vercel/activation.svg" width="210" alt="Sketch of Vercel&#x27;s email: Get started"></td><td valign="top">

**Kind:** [Getting started](by-type.md#getting-started)

**Sent when:** Someone makes a free account

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Start with {plan}

**Differs from the brand's usual look:** text `#666666`, heading `#000000`

**From top to bottom:** logo, heading of 32 px, 2 paragraphs, button, tinted box (a command to copy), 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/vercel-hobby-account-activation), 5 November 2026

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Weekly usage

<table><tr><td width="230" valign="top"><img src="../pictures/vercel-weekly-usage.webp" width="210" alt="Unofficial example of Vercel&#x27;s email: Weekly usage"></td><td valign="top">

**Kind:** [Weekly summary](by-type.md#weekly-summary)

**Sent when:** A week of use

**Timing:** Weekly, on the same weekday<br><sub>Seen in emails we received</sub>

**Subject:** Weekly usage summary for {team}

**From top to bottom:** logo, heading, 1 paragraph, 8 fact rows (name of the resource, number), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/weekly-usage-summary-for-rge), 2 January 2026; an email we received, 2026

**Unofficial example:** [a whole email built like this one](../templates/vercel-weekly-usage.html), with a sender, words and pictures of our own

</td></tr></table>

### Year in review

<table><tr><td width="230" valign="top"><img src="sketches/vercel/year.svg" width="210" alt="Sketch of Vercel&#x27;s email: Year in review"></td><td valign="top">

**Kind:** [Year in review](by-type.md#year-in-review)

**Sent when:** The year is ending

**Timing:** Mid December, with numbers up to the end of November<br><sub>Seen in emails we received</sub>

**Subject:** Your Vercel Wrapped {year}

**From top to bottom:** logo, heading of 32 px, 1 large number (deployments, and how you rank), tinted box (months as bars), 4 large numbers, heading of 24 px, 4 large numbers (what your agents did), button, 2 paragraphs (how it was counted), footer

**Source:** an email we received, 2026

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### New sign-in

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** Someone signs in from a new device

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### Domain needs setup

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** A domain points to the wrong place

**Timing:** Gathered in one email<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### Deployment failed

**Kind:** [Security alert](by-type.md#security-alert)

**Sent when:** A deployment fails

**Timing:** At once, unless it is seen in the app first<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://vercel.com/docs/notifications), read 27 December 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### Domain renews

**Kind:** [Renewal notice](by-type.md#renewal-notice)

**Sent when:** A domain will renew by itself

**Timing:** About 30 days and 5 days before. Without automatic renewal: about 60 and 35 days before it expires<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://vercel.com/docs/notifications), read 27 December 2026

**Start from:** [Amazon Prime renewal notice](../templates/amazon-membership-renewal.html)

### Close to a limit

**Kind:** [Security alert](by-type.md#security-alert)

**Sent when:** Usage passes a threshold

**Timing:** At once<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://vercel.com/docs/notifications), read 27 December 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### Payment failed

**Kind:** [Failed payment](by-type.md#failed-payment)

**Sent when:** An invoice cannot be paid

**Timing:** At once<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://vercel.com/docs/notifications), read 27 December 2026

**Start from:** [Failed payment](../templates/failed-payment.html)

---

Not connected to Vercel. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
