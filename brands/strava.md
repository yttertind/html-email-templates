# Strava emails: which ones they send, when, and how they look

Training diary. 11 emails described. The same facts for code: [`strava.json`](strava.json).

<table><tr><td valign="top" width="170"><a href="#monthly-numbers"><img src="../pictures/strava-monthly-recap.webp" width="150" alt="Picture: Monthly numbers"></a><br>Monthly numbers</td><td valign="top" width="170"><a href="#welcome"><img src="sketches/strava/welcome.svg" width="150" alt="Picture: Welcome"></a><br>Welcome</td><td valign="top" width="170"><a href="#new-follower"><img src="sketches/strava/new-follower.svg" width="150" alt="Picture: New follower"></a><br>New follower</td><td valign="top" width="170"><a href="#a-friend-joined"><img src="sketches/strava/friend-joined.svg" width="150" alt="Picture: A friend joined"></a><br>A friend joined</td><td valign="top" width="170"><a href="#new-comment"><img src="sketches/strava/comment.svg" width="150" alt="Picture: New comment"></a><br>New comment</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Welcome](#welcome) | Someone makes an account | Right after signing up | Our guess |
| [New follower](#new-follower) | Someone follows the reader | At once | Emails received |
| [A friend joined](#a-friend-joined) | Someone from the address book makes an account | At once | Our guess |
| [New comment](#new-comment) | Someone comments on an activity | At once, at most five emails for each activity of someone else | Emails received |
| [Mention](#mention) | Someone names the reader in a comment | At once | Emails received |
| [Monthly numbers](#monthly-numbers) | A month is over | In the last days of the month or the first of the next | Our guess |
| [Year so far](#year-so-far) | The year has started | Early in the year | Our guess |
| [Someone took your title](#someone-took-your-title) | Another person beats the reader | At once | Our guess |
| [Trial ends](#trial-ends) | A free preview is running out | 4 days before | The email says so |
| [Receipt](#receipt) | A subscription is paid | Right after paying | Emails received |
| [Account will be deleted](#account-will-be-deleted) | The account has not been used for a long time | Before it is deleted | Our guess |

## How they look

| | |
|---|---|
| **Width** | 640 px |
| **Behind the email** | `#f0f0f5` |
| **The email itself** | `#ffffff` |
| **Text** | `#000000` |
| **Small print** | `#a4a4a4` |
| **Accent** | `#fc5200` |
| **Font** | Helvetica (before: Maison Neue), then Arial, sans-serif |
| **Heading** | 34/41 px, weight 700, `#000000`, center |
| **Body text** | 16/22 px, `#000000` |
| **Button** | `#fc5200` with `#ffffff` words, 45 px high, corners 8 px, 17 px words |
| **Logo** | The word in orange, centered or at the left. |
| **Pictures** | Photos of people training, and large numbers set as pictures. |
| **Dark** | Monthly and yearly numbers are dark navy (#0b1527) or purple black (#1b1a20). |

What makes an email look like Strava:

- Orange (#fc5200) marks the one thing to press.
- Numbers are the picture, up to 102 pixels high.
- Activity emails show the person first and the text after.

## The emails

### Welcome

<table><tr><td width="230" valign="top"><img src="sketches/strava/welcome.svg" width="210" alt="Sketch of Strava&#x27;s email: Welcome"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone makes an account

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Welcome to Strava

**Differs from the brand's usual look:** width 600 px

**From top to bottom:** full-width picture, 722 px high (photo), heading of 42 px, 1 paragraph, 3 list items (three things to do, each with an icon), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-strava), 11 October 2017

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### New follower

<table><tr><td width="230" valign="top"><img src="sketches/strava/new-follower.svg" width="210" alt="Sketch of Strava&#x27;s email: New follower"></td><td valign="top">

**Kind:** [New follower](by-type.md#new-follower)

**Sent when:** Someone follows the reader

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** {person} is now following you on Strava.

**From top to bottom:** logo, round picture, heading of 24 px, 1 paragraph (place), button, footer

**Source:** an email we received, 2026

</td></tr></table>

### A friend joined

<table><tr><td width="230" valign="top"><img src="sketches/strava/friend-joined.svg" width="210" alt="Sketch of Strava&#x27;s email: A friend joined"></td><td valign="top">

**Kind:** [New follower](by-type.md#new-follower)

**Sent when:** Someone from the address book makes an account

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** {person} joined Strava

**From top to bottom:** logo, round picture, heading, 1 paragraph, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/mike-realgood-joined-strava), 1 August 2020

</td></tr></table>

### New comment

<table><tr><td width="230" valign="top"><img src="sketches/strava/comment.svg" width="210" alt="Sketch of Strava&#x27;s email: New comment"></td><td valign="top">

**Kind:** [Comment or mention](by-type.md#comment-or-mention)

**Sent when:** Someone comments on an activity

**Timing:** At once, at most five emails for each activity of someone else<br><sub>Seen in emails we received</sub>

**Subject:** {person} commented on {activity}!

**From top to bottom:** logo, round picture, 2 paragraphs (the comment), button, footer

**Source:** an email we received, 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

</td></tr></table>

### Mention

**Kind:** [Comment or mention](by-type.md#comment-or-mention)

**Sent when:** Someone names the reader in a comment

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

### Monthly numbers

<table><tr><td width="230" valign="top"><img src="../pictures/strava-monthly-recap.webp" width="210" alt="Unofficial example of Strava&#x27;s email: Monthly numbers"></td><td valign="top">

**Kind:** [Monthly recap](by-type.md#monthly-recap)

**Sent when:** A month is over

**Timing:** In the last days of the month or the first of the next<br><sub>Our guess from the words of the email</sub>

**Subject:** Your monthly stats recap has arrived

**Differs from the brand's usual look:** behind the email `#0b1527`, the email `#0b1527`, text `#ffffff`

**From top to bottom:** background turns `#0b1527`, logo, heading of 48 px, 1 paragraph, button, full-width picture, 420 px high (the numbers), button, background turns `#f3f2ed`, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-monthly-stats-recap-has-arrived), 30 January 2025

**Unofficial example:** [a whole email built like this one](../templates/strava-monthly-recap.html), with a sender, words and pictures of our own

</td></tr></table>

### Year so far

<table><tr><td width="230" valign="top"><img src="sketches/strava/year-so-far.svg" width="210" alt="Sketch of Strava&#x27;s email: Year so far"></td><td valign="top">

**Kind:** [Year in review](by-type.md#year-in-review)

**Sent when:** The year has started

**Timing:** Early in the year<br><sub>Our guess from the words of the email</sub>

**Subject:** Your year on Strava so far

**Differs from the brand's usual look:** behind the email `#1b1a20`, the email `#1b1a20`, text `#ffffff`

**From top to bottom:** background turns `#1b1a20`, logo, heading of 102 px (one number), 1 paragraph, background turns `#4d0680`, 3 large numbers, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-year-on-strava-so-far), 5 February 2018

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### Someone took your title

<table><tr><td width="230" valign="top"><img src="sketches/strava/record-lost.svg" width="210" alt="Sketch of Strava&#x27;s email: Someone took your title"></td><td valign="top">

**Kind:** [Milestone](by-type.md#milestone)

**Sent when:** Another person beats the reader

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** There it goes! {person} took your title

**From top to bottom:** logo, smaller picture, 260 px high, heading of 34 px, 3 fact rows (the effort), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/there-it-goes-smiles-davis-nabbed-your-local-legend-title), 25 July 2022

</td></tr></table>

### Trial ends

<table><tr><td width="230" valign="top"><img src="sketches/strava/trial-ends.svg" width="210" alt="Sketch of Strava&#x27;s email: Trial ends"></td><td valign="top">

**Kind:** [Trial ending](by-type.md#trial-ending)

**Sent when:** A free preview is running out

**Timing:** 4 days before<br><sub>The email itself says so</sub>

**Subject:** 4 days left. Do not miss out

**From top to bottom:** logo, smaller picture, 440 px high, heading of 36 px, 2 paragraphs, button, grid of 2 by 3 (what is included, with icons), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/subscription-preview-4-days-left-dont-miss-out), 7 August 2024

**Start from:** [Slack trial ending](../templates/slack-trial-ends.html)

</td></tr></table>

### Receipt

<table><tr><td width="230" valign="top"><img src="sketches/strava/receipt.svg" width="210" alt="Sketch of Strava&#x27;s email: Receipt"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** A subscription is paid

**Timing:** Right after paying<br><sub>Seen in emails we received</sub>

**Subject:** Your Strava receipt

**From top to bottom:** logo, heading, 5 fact rows (name, date, method, item, amount), 2 paragraphs, footer

**Source:** an email we received, 2026

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Account will be deleted

<table><tr><td width="230" valign="top"><img src="sketches/strava/account-deleted.svg" width="210" alt="Sketch of Strava&#x27;s email: Account will be deleted"></td><td valign="top">

**Kind:** [Account about to close](by-type.md#account-about-to-close)

**Sent when:** The account has not been used for a long time

**Timing:** Before it is deleted<br><sub>Our guess from the words of the email</sub>

**Subject:** Log in to keep your account from being deleted

**From top to bottom:** logo, heading of 38 px, 3 paragraphs, button, heading of 32 px, 4 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/log-in-to-keep-your-account-from-being-deleted), 21 November 2022

</td></tr></table>

---

Not connected to Strava. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
