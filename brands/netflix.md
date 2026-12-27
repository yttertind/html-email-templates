# Netflix emails: which ones they send, when, and how they look

Film and series streaming. 12 emails described. The same facts for code: [`netflix.json`](netflix.json).

<table><tr><td valign="top" width="170"><a href="#new-season-coming"><img src="../pictures/netflix-new-season.webp" width="150" alt="Picture: New season coming"></a><br>New season coming</td><td valign="top" width="170"><a href="#new-device-signed-in"><img src="sketches/netflix/new-device.svg" width="150" alt="Picture: New device signed in"></a><br>New device signed in</td><td valign="top" width="170"><a href="#password-changed"><img src="sketches/netflix/password-changed.svg" width="150" alt="Picture: Password changed"></a><br>Password changed</td><td valign="top" width="170"><a href="#welcome"><img src="sketches/netflix/welcome.svg" width="150" alt="Picture: Welcome"></a><br>Welcome</td><td valign="top" width="170"><a href="#price-change"><img src="sketches/netflix/price-change.svg" width="150" alt="Picture: Price change"></a><br>Price change</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [New device signed in](#new-device-signed-in) | Someone signs in from a device the account has not used | At once, also when it is a new person in the household | Brand's help pages |
| [Password changed](#password-changed) | The password was changed | At once | Our guess |
| [Welcome](#welcome) | Someone starts a membership | Right after signing up | Our guess |
| [Price change](#price-change) | The price of the plan goes up | One month before the first bill with the new price | Brand's help pages |
| [Membership cancelled](#membership-cancelled) | A member cancels | Right after cancelling | Our guess |
| [Come back](#come-back) | A former member has been away for a while | Not known | Our guess |
| [Finish what you started](#finish-what-you-started) | A series was started and then left | Not known | Our guess |
| [Because you watched](#because-you-watched) | The reader finishes a title and something similar exists | Not known | Our guess |
| [New season coming](#new-season-coming) | A title the reader may like gets a release date | Weeks before the release | Our guess |
| [What did you think](#what-did-you-think) | The reader has watched a film | Not known | Our guess |
| [What the children watched](#what-the-children-watched) | A children's profile is in use | Weekly | The email says so |
| [New feature](#new-feature) | Something new works for all members | Once, at the launch | Our guess |

## How they look

| | |
|---|---|
| **Width** | 500 px |
| **Behind the email** | `#eaeaea` |
| **The email itself** | `#ffffff` |
| **Text** | `#221f1f` |
| **Small print** | `#a4a4a4` |
| **Accent** | `#e50914` |
| **Font** | Netflix Sans, then Helvetica, Roboto, sans-serif |
| **Heading** | 36/42 px, weight 700, `#221f1f`, left |
| **Body text** | 16/21 px, `#221f1f` |
| **Button** | `#e50914` with `#ffffff` words, 45 px high, corners 4 px, 16 px words |
| **Logo** | A 24 by 44 pixel N at the top left, and once more in the footer. |
| **Pictures** | None in account emails. Key art and posters fill suggestion emails: 500 by 704 to 781 for one title, 149 by 209 three across. |
| **Dark** | Account emails are white. Emails about films are black (#000000 or #191a1b) with gray buttons (#414141). |

What makes an email look like Netflix:

- One short bold line at 36 pixels says the whole message.
- Account emails hold no picture and at most one red button.
- A security email answers three readers in turn: it was me, it was not me, I do not know.

## The emails

### New device signed in

<table><tr><td width="230" valign="top"><img src="sketches/netflix/new-device.svg" width="210" alt="Sketch of Netflix&#x27;s email: New device signed in"></td><td valign="top">

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** Someone signs in from a device the account has not used

**Timing:** At once, also when it is a new person in the household<br><sub>The brand's help pages say so</sub>

**Subject:** A new device is using your account

**From top to bottom:** logo, heading, 1 paragraph, 3 fact rows (device, place, time), 2 paragraphs (it was me), 2 paragraphs (it was not me), 2 paragraphs (I do not know), outlined button across the full width (change the password), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/a-new-device-is-using-your-account), 14 July 2022; [the brand's help page](https://help.netflix.com/en/node/100775), read 27 December 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Password changed

<table><tr><td width="230" valign="top"><img src="sketches/netflix/password-changed.svg" width="210" alt="Sketch of Netflix&#x27;s email: Password changed"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** The password was changed

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Your password has been changed

**From top to bottom:** logo, heading, 3 paragraphs, 3 paragraphs (what to do if it was not you), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-password-has-been-changed), 25 February 2023

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Welcome

<table><tr><td width="230" valign="top"><img src="sketches/netflix/welcome.svg" width="210" alt="Sketch of Netflix&#x27;s email: Welcome"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone starts a membership

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Welcome to Netflix, {first name}

**Differs from the brand's usual look:** width 600 px

**From top to bottom:** logo, heading, 2 paragraphs, button, line, 6 fact rows (account details), 1 list item (help), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-netflix-smiles-davis), 16 June 2017

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Price change

<table><tr><td width="230" valign="top"><img src="sketches/netflix/price-change.svg" width="210" alt="Sketch of Netflix&#x27;s email: Price change"></td><td valign="top">

**Kind:** [Price change](by-type.md#price-change)

**Sent when:** The price of the plan goes up

**Timing:** One month before the first bill with the new price<br><sub>The brand's help pages say so</sub>

**Subject:** Confirmation of changes to your membership

**Differs from the brand's usual look:** width 600 px

**From top to bottom:** logo, heading, 2 paragraphs, 3 fact rows (old price, new price, date), 4 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/confirmation-of-changes-to-your-membership), 21 March 2018; [the brand's help page](https://help.netflix.com/en/node/62990), read 27 December 2026

**Start from:** [Amazon Prime renewal notice](../templates/amazon-membership-renewal.html)

</td></tr></table>

### Membership cancelled

<table><tr><td width="230" valign="top"><img src="sketches/netflix/cancelled.svg" width="210" alt="Sketch of Netflix&#x27;s email: Membership cancelled"></td><td valign="top">

**Kind:** [Cancellation confirmed](by-type.md#cancellation-confirmed)

**Sent when:** A member cancels

**Timing:** Right after cancelling<br><sub>Our guess from the words of the email</sub>

**Subject:** We are sorry to say goodbye

**From top to bottom:** logo, heading, 3 paragraphs (last day with access), button (restart), 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/were-sorry-to-say-goodbye), 29 June 2023

**Start from:** [Duolingo win-back](../templates/duolingo-win-back.html)

</td></tr></table>

### Come back

<table><tr><td width="230" valign="top"><img src="sketches/netflix/come-back.svg" width="210" alt="Sketch of Netflix&#x27;s email: Come back"></td><td valign="top">

**Kind:** [Win-back](by-type.md#win-back)

**Sent when:** A former member has been away for a while

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** {weekday} greeting that asks the reader to come back

**Differs from the brand's usual look:** behind the email `#000000`, the email `#000000`, text `#ffffff`

**From top to bottom:** background turns `#000000`, grid of 3 by 4 (wall of posters around the logo), 2 paragraphs, button (rejoin), footer on `#000000`

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/happy-friday-smiles-davis-time-to-come-back-to-netflix), 20 May 2020

**Start from:** [Duolingo win-back](../templates/duolingo-win-back.html)

</td></tr></table>

### Finish what you started

<table><tr><td width="230" valign="top"><img src="sketches/netflix/finish-watching.svg" width="210" alt="Sketch of Netflix&#x27;s email: Finish what you started"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** A series was started and then left

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** Names the series and asks the reader to finish it

**Differs from the brand's usual look:** behind the email `#222222`, the email `#000000`, text `#ffffff`

**From top to bottom:** background turns `#000000`, full-width picture, 380 px high (key art), heading, 2 buttons, 4 list items (episodes, the current one in red), heading of 18 px, grid of 3 by 2 (posters), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/dont-forget-to-finish-altered-carbon), 25 January 2021

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### Because you watched

<table><tr><td width="230" valign="top"><img src="sketches/netflix/because-you-watched.svg" width="210" alt="Sketch of Netflix&#x27;s email: Because you watched"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** The reader finishes a title and something similar exists

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** New suggestion because you watched {title}

**Differs from the brand's usual look:** behind the email `#333333`, the email `#191a1b`, text `#ffffff`

**From top to bottom:** background turns `#191a1b`, logo, 1 paragraph, full-width picture, 360 px high (key art), 1 fact row (match, year, age limit), 3 paragraphs, grid of 2 by 1 (trailers), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/-new-suggestion-because-you-watched-project-power), 26 January 2021

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### New season coming

<table><tr><td width="230" valign="top"><img src="../pictures/netflix-new-season.webp" width="210" alt="Unofficial example of Netflix&#x27;s email: New season coming"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** A title the reader may like gets a release date

**Timing:** Weeks before the release<br><sub>Our guess from the words of the email</sub>

**Subject:** Names the day and the series

**Differs from the brand's usual look:** behind the email `#222222`, the email `#000000`, text `#ffffff`

**From top to bottom:** background turns `#000000`, full-width picture, 390 px high (key art), 2 paragraphs, outlined button (remind me), heading of 24 px, grid of 3 by 3 (posters), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/coming-friday-july-31st-the-umbrella-academy-season-2), 3 September 2021

**Unofficial example:** [a whole email built like this one](../templates/netflix-new-season.html), with a sender, words and pictures of our own

</td></tr></table>

### What did you think

<table><tr><td width="230" valign="top"><img src="sketches/netflix/rate-title.svg" width="210" alt="Sketch of Netflix&#x27;s email: What did you think"></td><td valign="top">

**Kind:** [Review request](by-type.md#review-request)

**Sent when:** The reader has watched a film

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** What did you think of {title}?

**Differs from the brand's usual look:** behind the email `#222222`, the email `#000000`, text `#ffffff`

**From top to bottom:** smaller picture, 319 px high (poster), heading of 24 px, grid of 2 by 1 (thumbs up, thumbs down), heading of 24 px, grid of 3 by 3 (posters), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/what-did-you-think-of-mile-22), 8 March 2021

**Start from:** [Etsy review request](../templates/etsy-review-request.html)

</td></tr></table>

### What the children watched

<table><tr><td width="230" valign="top"><img src="sketches/netflix/kids-recap.svg" width="210" alt="Sketch of Netflix&#x27;s email: What the children watched"></td><td valign="top">

**Kind:** [Weekly summary](by-type.md#weekly-summary)

**Sent when:** A children's profile is in use

**Timing:** Weekly<br><sub>The email itself says so</sub>

**Subject:** Weekly recap for {profile}

**From top to bottom:** logo, 2 paragraphs, full-width picture, 259 px high, heading of 24 px, 3 list items (themes as bars), grid of 2 by 1, smaller picture, 200 px high, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/kids-update-weekly-recap-for-kids), 4 May 2021

**Start from:** [Weekly summary](../templates/weekly-summary.html)

</td></tr></table>

### New feature

<table><tr><td width="230" valign="top"><img src="sketches/netflix/new-feature.svg" width="210" alt="Sketch of Netflix&#x27;s email: New feature"></td><td valign="top">

**Kind:** [New feature](by-type.md#new-feature)

**Sent when:** Something new works for all members

**Timing:** Once, at the launch<br><sub>Our guess from the words of the email</sub>

**Subject:** New: introducing {feature}

**From top to bottom:** full-width picture, 264 px high (drawing), heading, 6 paragraphs, button, 3 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/new-introducing-profile-transfer), 26 October 2022

**Start from:** [Figma release notes](../templates/figma-release-notes.html)

</td></tr></table>

---

Not connected to Netflix. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
