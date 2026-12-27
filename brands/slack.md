# Slack emails: which ones they send, when, and how they look

Chat for teams. 6 emails described. The same facts for code: [`slack.json`](slack.json).

<table><tr><td valign="top" width="170"><a href="#trial-ends"><img src="../pictures/slack-trial-ends.webp" width="150" alt="Picture: Trial ends"></a><br>Trial ends</td><td valign="top" width="170"><a href="#confirmation-code"><img src="sketches/slack/code.svg" width="150" alt="Picture: Confirmation code"></a><br>Confirmation code</td><td valign="top" width="170"><a href="#invitation-to-a-workspace"><img src="sketches/slack/invite.svg" width="150" alt="Picture: Invitation to a workspace"></a><br>Invitation to a workspace</td><td valign="top" width="170"><a href="#old-messages-go"><img src="sketches/slack/messages-deleted.svg" width="150" alt="Picture: Old messages go"></a><br>Old messages go</td><td valign="top" width="170"><a href="#we-miss-you"><img src="sketches/slack/come-back.svg" width="150" alt="Picture: We miss you"></a><br>We miss you</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Confirmation code](#confirmation-code) | Someone signs in or signs up | At once | Our guess |
| [Invitation to a workspace](#invitation-to-a-workspace) | A member invites someone | At once | Our guess |
| [Messages you missed](#messages-you-missed) | Someone mentions you, writes to you or answers in a thread while you are away | Gathered every 15 minutes or once an hour, as the reader chooses | Brand's help pages |
| [Trial ends](#trial-ends) | A free trial of a paid plan runs out | 7 days before | The email says so |
| [Old messages go](#old-messages-go) | A free workspace reaches the limit for old messages | Before the messages go | The email says so |
| [We miss you](#we-miss-you) | A workspace has gone quiet | Not known | Our guess |

## How they look

| | |
|---|---|
| **Width** | 600 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#434245` |
| **Small print** | `#696969` |
| **Accent** | `#611f69` |
| **Font** | Lato (before), Slack Circular, then Helvetica Neue, Helvetica, Arial, sans-serif |
| **Heading** | 32/38 px, weight 800, `#1d1c1d`, left |
| **Body text** | 18/28 px, `#434245` |
| **Button** | `#611f69` with `#ffffff` words, 52 px high, corners 4 px, 16 px words |
| **Logo** | The mark with the word, about 110 to 150 wide, at the top left. |
| **Pictures** | Few. One picture of the product in emails about plans. |

What makes an email look like Slack:

- A code stands alone in a pale box (#f5f4f5) at 30 pixels.
- The subject carries the code, so many readers never open the email.
- Buttons are aubergine (#611f69), 52 high, with a 4 pixel corner.

## The emails

### Confirmation code

<table><tr><td width="230" valign="top"><img src="sketches/slack/code.svg" width="210" alt="Sketch of Slack&#x27;s email: Confirmation code"></td><td valign="top">

**Kind:** [Login code](by-type.md#login-code)

**Sent when:** Someone signs in or signs up

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** Slack confirmation code: {code}

**From top to bottom:** logo, heading of 36 px, 2 paragraphs, code, 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/slack-confirmation-code), 11 September 2025

**Start from:** [Login code](../templates/login-code.html)

</td></tr></table>

### Invitation to a workspace

<table><tr><td width="230" valign="top"><img src="sketches/slack/invite.svg" width="210" alt="Sketch of Slack&#x27;s email: Invitation to a workspace"></td><td valign="top">

**Kind:** [Team invitation](by-type.md#team-invitation)

**Sent when:** A member invites someone

**Timing:** At once<br><sub>Our guess from the words of the email</sub>

**Subject:** {person} has invited you to join a Slack workspace

**Differs from the brand's usual look:** button `#2ea664`

**From top to bottom:** logo, heading of 30 px, 2 paragraphs, button, 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/smiles-davis-has-invited-you-to-join-a-slack-workspace), 23 May 2018

**Start from:** [GitHub team invitation](../templates/github-team-invitation.html)

</td></tr></table>

### Messages you missed

**Kind:** [New message](by-type.md#new-message)

**Sent when:** Someone mentions you, writes to you or answers in a thread while you are away

**Timing:** Gathered every 15 minutes or once an hour, as the reader chooses<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://slack.com/intl/en-ca/help/articles/360042339754-Guide-to-email-notifications), read 27 December 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

### Trial ends

<table><tr><td width="230" valign="top"><img src="../pictures/slack-trial-ends.webp" width="210" alt="Unofficial example of Slack&#x27;s email: Trial ends"></td><td valign="top">

**Kind:** [Trial ending](by-type.md#trial-ending)

**Sent when:** A free trial of a paid plan runs out

**Timing:** 7 days before<br><sub>The email itself says so</sub>

**Subject:** {workspace}: the free trial ends in 7 days

**From top to bottom:** logo, heading of 36 px, 3 paragraphs, smaller picture, 294 px high, heading of 24 px, button, 2 list items (what you lose), footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/rges-free-trial-of-slack-pro-ends-in-7-days), 8 January 2026

**Unofficial example:** [a whole email built like this one](../templates/slack-trial-ends.html), with a sender, words and pictures of our own

</td></tr></table>

### Old messages go

<table><tr><td width="230" valign="top"><img src="sketches/slack/messages-deleted.svg" width="210" alt="Sketch of Slack&#x27;s email: Old messages go"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** A free workspace reaches the limit for old messages

**Timing:** Before the messages go<br><sub>The email itself says so</sub>

**Subject:** Your messages will be deleted soon. Upgrade with 50% off

**From top to bottom:** logo, heading of 36 px, button, 3 paragraphs, heading of 24 px, 4 list items, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-messages-will-be-deleted-soon-upgrade-with-50-off-slack-pro), 30 January 2025

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### We miss you

<table><tr><td width="230" valign="top"><img src="sketches/slack/come-back.svg" width="210" alt="Sketch of Slack&#x27;s email: We miss you"></td><td valign="top">

**Kind:** [Win-back](by-type.md#win-back)

**Sent when:** A workspace has gone quiet

**Timing:** Not known<br><sub>Our guess from the words of the email</sub>

**Subject:** Your workspace misses you, {first name}

**From top to bottom:** logo, heading of 32 px, 1 paragraph, full-width picture, 367 px high, button, 3 list items, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/your-slack-workspace-misses-you-smiles-davis), 25 February 2025

**Start from:** [Duolingo win-back](../templates/duolingo-win-back.html)

</td></tr></table>

---

Not connected to Slack. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
