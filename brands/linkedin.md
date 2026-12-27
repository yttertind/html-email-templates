# LinkedIn emails: which ones they send, when, and how they look

Work network. 5 emails described. The same facts for code: [`linkedin.json`](linkedin.json).

<table><tr><td valign="top" width="170"><a href="#how-your-posts-did"><img src="../pictures/linkedin-post-numbers.webp" width="150" alt="Picture: How your posts did"></a><br>How your posts did</td><td valign="top" width="170"><a href="#new-message"><img src="sketches/linkedin/message.svg" width="150" alt="Picture: New message"></a><br>New message</td><td valign="top" width="170"><a href="#unread-messages"><img src="sketches/linkedin/messages-digest.svg" width="150" alt="Picture: Unread messages"></a><br>Unread messages</td><td valign="top" width="170"><a href="#new-jobs"><img src="sketches/linkedin/jobs.svg" width="150" alt="Picture: New jobs"></a><br>New jobs</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [New message](#new-message) | Someone writes | At once | Emails received |
| [Unread messages](#unread-messages) | Several messages wait | Later the same day | Emails received |
| [How your posts did](#how-your-posts-did) | The reader has posted | Weekly, on Tuesdays | Emails received |
| [New jobs](#new-jobs) | A saved job search has new hits | As often as the reader chooses | Our guess |
| [Comment on a post](#comment-on-a-post) | Someone comments on a post | At once | Emails received |

## How they look

| | |
|---|---|
| **Width** | 512 px |
| **Behind the email** | `#f3f2f0` |
| **The email itself** | `#ffffff` |
| **Text** | `#000000` |
| **Accent** | `#0a66c2` |
| **Font** | System font, then -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif |
| **Heading** | 24/30 px, weight 600, `#282828`, left |
| **Body text** | 14 px, `#000000` |
| **Button** | `#0a66c2` with `#ffffff` words, 46 px high, corners 24 px, 16 px words |
| **Logo** | At the top left, with the picture of the reader at the top right. |
| **Pictures** | Round portraits and square company logos of 48 to 56 pixels. |

What makes an email look like LinkedIn:

- The reader’s own face is in the corner, which shows that the email is real.
- Rows of people or jobs: small picture, bold name, one gray line.
- Only 512 pixels wide on a warm gray ground (#f3f2f0).

## The emails

### New message

<table><tr><td width="230" valign="top"><img src="sketches/linkedin/message.svg" width="210" alt="Sketch of LinkedIn&#x27;s email: New message"></td><td valign="top">

**Kind:** [New message](by-type.md#new-message)

**Sent when:** Someone writes

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** {person} just messaged you

**From top to bottom:** logo, heading, round picture, 2 paragraphs (who they are), button, footer

**Source:** an email we received, 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

</td></tr></table>

### Unread messages

<table><tr><td width="230" valign="top"><img src="sketches/linkedin/messages-digest.svg" width="210" alt="Sketch of LinkedIn&#x27;s email: Unread messages"></td><td valign="top">

**Kind:** [Activity digest](by-type.md#activity-digest)

**Sent when:** Several messages wait

**Timing:** Later the same day<br><sub>Seen in emails we received</sub>

**Subject:** {person} and {person} sent new messages

**From top to bottom:** logo, heading, 3 list items (people), button, footer

**Source:** an email we received, 2026

**Start from:** [LinkedIn post numbers](../templates/linkedin-post-numbers.html)

</td></tr></table>

### How your posts did

<table><tr><td width="230" valign="top"><img src="../pictures/linkedin-post-numbers.webp" width="210" alt="Unofficial example of LinkedIn&#x27;s email: How your posts did"></td><td valign="top">

**Kind:** [Weekly summary](by-type.md#weekly-summary)

**Sent when:** The reader has posted

**Timing:** Weekly, on Tuesdays<br><sub>Seen in emails we received</sub>

**Subject:** Last week your posts got {n} views

**Differs from the brand's usual look:** button `#01754f`

**From top to bottom:** logo, heading, 4 large numbers (in boxes), outlined button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/last-week-your-posts-got-60175-views), 14 January 2026; an email we received, 2026

**Unofficial example:** [a whole email built like this one](../templates/linkedin-post-numbers.html), with a sender, words and pictures of our own

</td></tr></table>

### New jobs

<table><tr><td width="230" valign="top"><img src="sketches/linkedin/jobs.svg" width="210" alt="Sketch of LinkedIn&#x27;s email: New jobs"></td><td valign="top">

**Kind:** [Recommendations](by-type.md#recommendations)

**Sent when:** A saved job search has new hits

**Timing:** As often as the reader chooses<br><sub>Our guess from the words of the email</sub>

**Subject:** {n} new jobs for {role}

**From top to bottom:** logo, heading of 24 px, 6 list items (company logo, title, place), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/9-new-jobs-for-customer-success-manager), 17 March 2022

**Start from:** [Spotify concerts near you](../templates/spotify-concerts-near-you.html)

</td></tr></table>

### Comment on a post

**Kind:** [Comment or mention](by-type.md#comment-or-mention)

**Sent when:** Someone comments on a post

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

---

Not connected to LinkedIn. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
