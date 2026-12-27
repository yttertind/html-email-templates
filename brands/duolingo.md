# Duolingo emails: which ones they send, when, and how they look

Language learning. 10 emails described. The same facts for code: [`duolingo.json`](duolingo.json).

<table><tr><td valign="top" width="170"><a href="#you-made-the-owl-sad"><img src="../pictures/duolingo-win-back.webp" width="150" alt="Picture: You made the owl sad"></a><br>You made the owl sad</td><td valign="top" width="170"><a href="#welcome-with-a-tip"><img src="sketches/duolingo/welcome.svg" width="150" alt="Picture: Welcome with a tip"></a><br>Welcome with a tip</td><td valign="top" width="170"><a href="#welcome-to-the-paid-plan"><img src="sketches/duolingo/super-welcome.svg" width="150" alt="Picture: Welcome to the paid plan"></a><br>Welcome to the paid plan</td><td valign="top" width="170"><a href="#weekly-report"><img src="sketches/duolingo/weekly-report.svg" width="150" alt="Picture: Weekly report"></a><br>Weekly report</td><td valign="top" width="170"><a href="#reminders-stop"><img src="sketches/duolingo/reminders-stop.svg" width="150" alt="Picture: Reminders stop"></a><br>Reminders stop</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Welcome with a tip](#welcome-with-a-tip) | Someone starts to learn | In the first days | Our guess |
| [Welcome to the paid plan](#welcome-to-the-paid-plan) | Someone starts Super Duolingo | Right after paying | Our guess |
| [Weekly report](#weekly-report) | The reader practised during the week | Weekly | The email says so |
| [Reminders stop](#reminders-stop) | The reader ignores the reminders | After days without practice | Our guess |
| [You made the owl sad](#you-made-the-owl-sad) | The reader has been away for a long time | After about a month away | Our guess |
| [Do not give up](#do-not-give-up) | A course was started and then left | Not known | Our guess |
| [Anniversary](#anniversary) | It is a year since the reader joined | Yearly | Our guess |
| [Year in review](#year-in-review) | The year is ending | Early December | The email says so |
| [New follower](#new-follower) | Someone follows the reader | At once | Our guess |
| [Password found elsewhere](#password-found-elsewhere) | A password shows up in a leak from another site | When the leak is found | Emails received |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#777777` |
| **Small print** | `#a7a7a7` |
| **Accent** | `#1cb0f6` |
| **Font** | Arial, then Helvetica, sans-serif |
| **Heading** | 28/38 px, weight 700, `#4b4b4b`, center |
| **Body text** | 16/26 px, `#777777` |
| **Button** | `#1cb0f6` with `#ffffff` words, 43 px high, corners 9 px, 16 px words |
| **Logo** | The word, 100 by 23, centered at the top. |
| **Pictures** | A drawn character, 170 to 260 pixels, right under the logo. It carries the feeling of the email. |
| **Dark** | Emails about the paid plan are deep navy (#000437). The weekly report has its own version for dark mode (#1c1c1e). |

What makes an email look like Duolingo:

- One character, one short line, one button, all centered.
- Buttons are blue (#1cb0f6), 215 to 240 wide, with bold capitals at 16 pixels.
- Numbers that celebrate grow to 47 to 62 pixels.
- The words show feelings: proud, sad, a little guilty.

## The emails

### Welcome with a tip

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/welcome.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Welcome with a tip"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone starts to learn

**Timing:** In the first days<br><sub>Our guess from the words of the email</sub>

**Subject:** Our top tip to get you started

**From top to bottom:** logo, smaller picture, 220 px high (character), heading, 2 paragraphs, button, 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-duolingo-our-top-tip-to-get-you-started), 29 May 2022

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Welcome to the paid plan

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/super-welcome.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Welcome to the paid plan"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone starts Super Duolingo

**Timing:** Right after paying<br><sub>Our guess from the words of the email</sub>

**Subject:** Welcome to Super Duolingo

**Differs from the brand's usual look:** behind the email `#000437`, the email `#000437`, text `#ffffff`, button `#3c4dff`

**From top to bottom:** background turns `#000437`, logo, smaller picture, 220 px high, heading, 4 list items (what is included), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-super-duolingo), 29 August 2022

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Weekly report

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/weekly-report.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Weekly report"></td><td valign="top">

**Kind:** [Weekly summary](by-type.md#weekly-summary)

**Sent when:** The reader practised during the week

**Timing:** Weekly<br><sub>The email itself says so</sub>

**Subject:** Good job this week, {first name}! Your stats

**From top to bottom:** logo, smaller picture, 200 px high, heading of 28 px, button, 1 fact row (days active), 3 large numbers, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/good-job-this-week-smiles-davis-your-stats), 10 January 2023

**Start from:** [Weekly summary](../templates/weekly-summary.html)

</td></tr></table>

### Reminders stop

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/reminders-stop.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Reminders stop"></td><td valign="top">

**Kind:** [Win-back](by-type.md#win-back)

**Sent when:** The reader ignores the reminders

**Timing:** After days without practice<br><sub>Our guess from the words of the email</sub>

**Subject:** These reminders do not seem to work

**Differs from the brand's usual look:** button `#ff9600`

**From top to bottom:** logo, smaller picture, 220 px high, heading, 1 paragraph, button, progress line (the streak), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/these-reminders-dont-seem-to-be-working), 22 January 2024

**Start from:** [Duolingo win-back](../templates/duolingo-win-back.html)

</td></tr></table>

### You made the owl sad

<table><tr><td width="230" valign="top"><img src="../pictures/duolingo-win-back.webp" width="210" alt="Unofficial example of Duolingo&#x27;s email: You made the owl sad"></td><td valign="top">

**Kind:** [Win-back](by-type.md#win-back)

**Sent when:** The reader has been away for a long time

**Timing:** After about a month away<br><sub>Our guess from the words of the email</sub>

**Subject:** You made Duo sad

**From top to bottom:** logo, heading of 34 px, smaller picture, 260 px high (character in tears), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/you-made-duo-sad), 9 October 2023

**Unofficial example:** [a whole email built like this one](../templates/duolingo-win-back.html), with a sender, words and pictures of our own

</td></tr></table>

### Do not give up

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/dont-give-up.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Do not give up"></td><td valign="top">

**Kind:** [Win-back](by-type.md#win-back)

**Sent when:** A course was started and then left

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** Do not give up on learning {language}

**From top to bottom:** logo, smaller picture, 220 px high, heading, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/dont-give-up-on-learning-italian), 30 January 2025

**Start from:** [Duolingo win-back](../templates/duolingo-win-back.html)

</td></tr></table>

### Anniversary

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/anniversary.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Anniversary"></td><td valign="top">

**Kind:** [Milestone](by-type.md#milestone)

**Sent when:** It is a year since the reader joined

**Timing:** Yearly<br><sub>Our guess from the words of the email</sub>

**Subject:** A play on the word anniversary

**From top to bottom:** logo, smaller picture, 220 px high, heading of 47 px, 2 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/its-your-duoversary), 13 May 2024

</td></tr></table>

### Year in review

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/year-in-review.svg" width="210" alt="Sketch of Duolingo&#x27;s email: Year in review"></td><td valign="top">

**Kind:** [Year in review](by-type.md#year-in-review)

**Sent when:** The year is ending

**Timing:** Early December<br><sub>The email itself says so</sub>

**Subject:** Your Year in Review is ready

**From top to bottom:** logo, full-width picture, 386 px high (the results as a picture), heading of 25 px, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-year-in-review-is-ready), 10 December 2025

**Start from:** [Strava monthly recap](../templates/strava-monthly-recap.html)

</td></tr></table>

### New follower

<table><tr><td width="230" valign="top"><img src="sketches/duolingo/new-follower.svg" width="210" alt="Sketch of Duolingo&#x27;s email: New follower"></td><td valign="top">

**Kind:** [New follower](by-type.md#new-follower)

**Sent when:** Someone follows the reader

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** {person} is now following you

**From top to bottom:** logo, round picture, heading, 2 large numbers, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-is-now-following-you), 29 August 2022

</td></tr></table>

### Password found elsewhere

**Kind:** [Security alert](by-type.md#security-alert)

**Sent when:** A password shows up in a leak from another site

**Timing:** When the leak is found<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

---

Not connected to Duolingo. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
