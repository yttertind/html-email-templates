# Linear emails: which ones they send, when, and how they look

Issue tracker. 2 emails described. The same facts for code: [`linear.json`](linear.json).

<table><tr><td valign="top" width="170"><a href="#welcome"><img src="sketches/linear/welcome.svg" width="150" alt="Picture: Welcome"></a><br>Welcome</td><td valign="top" width="170"><a href="#unread-notifications"><img src="sketches/linear/digest.svg" width="150" alt="Picture: Unread notifications"></a><br>Unread notifications</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Welcome](#welcome) | Someone makes a workspace | Right after signing up | Our guess |
| [Unread notifications](#unread-notifications) | There are notifications you have not read | In the morning, and later when new ones wait. The wait depends on how urgent they are | Brand's help pages |

## How they look

| | |
|---|---|
| **Width** | 620 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#3c4149` |
| **Accent** | `#5e6ad2` |
| **Font** | SF Pro Display, then -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif |
| **Heading** | 22/31 px, weight 500, `#282a30`, left |
| **Body text** | 15/21 px, `#3c4149` |
| **Button** | `#5e6ad2` with `#ffffff` words, 41 px high, corners 4 px, 15 px words |
| **Logo** | The round mark at 42 pixels, top left. |
| **Pictures** | None. |

What makes an email look like Linear:

- Small words, medium weight and much air. Nothing is bold.
- One violet button of 133 by 41.
- Many notices become one email, and it is not sent if they are read in the app first.

## The emails

### Welcome

<table><tr><td width="230" valign="top"><img src="sketches/linear/welcome.svg" width="210" alt="Sketch of Linear&#x27;s email: Welcome"></td><td valign="top">

**Kind:** [Welcome](by-type.md#welcome)

**Sent when:** Someone makes a workspace

**Timing:** Right after signing up<br><sub>Our guess from the words of the email</sub>

**Subject:** Welcome to Linear

**From top to bottom:** logo, heading, 4 paragraphs, button, 3 paragraphs, line, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/welcome-to-linear), 10 January 2023

**Start from:** [Discord welcome](../templates/discord-welcome.html)

</td></tr></table>

### Unread notifications

<table><tr><td width="230" valign="top"><img src="sketches/linear/digest.svg" width="210" alt="Sketch of Linear&#x27;s email: Unread notifications"></td><td valign="top">

**Kind:** [Activity digest](by-type.md#activity-digest)

**Sent when:** There are notifications you have not read

**Timing:** In the morning, and later when new ones wait. The wait depends on how urgent they are<br><sub>The brand's help pages say so</sub>

**Subject:** {n} unread notifications on {workspace}

**From top to bottom:** logo, heading, 5 list items (issue number, title, who did what), button, footer

**Source:** an email we received, 2026; [the brand's help page](https://linear.app/docs/notifications), read 27 December 2026

**Start from:** [LinkedIn post numbers](../templates/linkedin-post-numbers.html)

</td></tr></table>

---

Not connected to Linear. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
