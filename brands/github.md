# GitHub emails: which ones they send, when, and how they look

Code hosting. 14 emails described. The same facts for code: [`github.json`](github.json).

<table><tr><td valign="top" width="170"><a href="#invitation-to-an-organization"><img src="../pictures/github-team-invitation.webp" width="150" alt="Picture: Invitation to an organization"></a><br>Invitation to an organization</td><td valign="top" width="170"><a href="#passkey-added"><img src="sketches/github/passkey-added.svg" width="150" alt="Picture: Passkey added"></a><br>Passkey added</td><td valign="top" width="170"><a href="#app-asks-for-more"><img src="sketches/github/app-permissions.svg" width="150" alt="Picture: App asks for more"></a><br>App asks for more</td><td valign="top" width="170"><a href="#removed-from-an-organization"><img src="sketches/github/org-removed.svg" width="150" alt="Picture: Removed from an organization"></a><br>Removed from an organization</td><td valign="top" width="170"><a href="#organization-deleted"><img src="sketches/github/org-deleted.svg" width="150" alt="Picture: Organization deleted"></a><br>Organization deleted</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Passkey added](#passkey-added) | A passkey is added to the account | At once | Emails received |
| [Address added](#address-added) | An email address is added to the account | At once | Emails received |
| [App got access](#app-got-access) | Someone lets another app read the account | At once | Emails received |
| [App asks for more](#app-asks-for-more) | An installed app wants wider access | At once, and again when the app changes its request | Emails received |
| [Invitation to an organization](#invitation-to-an-organization) | An owner invites someone | At once | Emails received |
| [Removed from an organization](#removed-from-an-organization) | An owner removes a member | At once | Emails received |
| [Organization deleted](#organization-deleted) | An owner deletes an organization | At once | Emails received |
| [Repository moved](#repository-moved) | A repository gets a new owner | At once | Emails received |
| [A member asks for a paid product](#a-member-asks-for-a-paid-product) | A member asks the owner to buy something | At once, gathered for each product | Emails received |
| [Issue or pull request](#issue-or-pull-request) | You are mentioned, assigned, asked for a review, or watch the repository | At once. One thread for each issue, and an answer to the email becomes a comment | Brand's help pages |
| [Vulnerable package](#vulnerable-package) | A package in one of your repositories has a known hole | At once for high and critical ones, or a digest once a day or week for up to 10 repositories | Brand's help pages |
| [Conference tickets](#conference-tickets) | The yearly conference opens for sign-up | Three months before | The email says so |
| [Conference discount](#conference-discount) | Tickets are still for sale | Two weeks before | The email says so |
| [Newsletter for companies](#newsletter-for-companies) | The reader works at a company that uses GitHub | Monthly | The email says so |

## How they look

| | |
|---|---|
| **Width** | 544 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#24292e` |
| **Small print** | `#6a737d` |
| **Accent** | `#2ea44f` |
| **Font** | System font, then -apple-system, Segoe UI, Helvetica, Arial, sans-serif |
| **Heading** | 24/30 px, weight 400, `#24292e`, center |
| **Body text** | 14/21 px, `#24292e` |
| **Button** | `#2ea44f` with `#ffffff` words, 40 px high, corners 6 px, 14 px words |
| **Logo** | The cat at 32 pixels, centered above the heading. |
| **Pictures** | None in service emails. Drawings of 3D shapes for the Universe conference. |
| **Dark** | Event emails are black. Service emails are white. |

What makes an email look like GitHub:

- A centered logo and heading, then one box with a thin border and a 6 pixel corner that holds the text, left aligned.
- Under the box, a gray line says why the reader got the email.
- The most routine notices are plain text with no design at all.
- Every subject starts with [GitHub] or the name of the repository, so filters are easy to make.

## The emails

### Passkey added

<table><tr><td width="230" valign="top"><img src="sketches/github/passkey-added.svg" width="210" alt="Sketch of GitHub&#x27;s email: Passkey added"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** A passkey is added to the account

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] A passkey was added to your account

**From top to bottom:** round picture (logo), heading, a bordered box starts, 5 paragraphs (what was added, recovery codes, how to undo it), the box ends, 1 paragraph (why you got this), footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Address added

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** An email address is added to the account

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] An email address was added to your account.

**From top to bottom:** plain text, no design, 5 paragraphs

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### App got access

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** Someone lets another app read the account

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] A third-party OAuth application has been added to your account

**From top to bottom:** plain text, no design, 5 paragraphs

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### App asks for more

<table><tr><td width="230" valign="top"><img src="sketches/github/app-permissions.svg" width="210" alt="Sketch of GitHub&#x27;s email: App asks for more"></td><td valign="top">

**Kind:** [Security alert](by-type.md#security-alert)

**Sent when:** An installed app wants wider access

**Timing:** At once, and again when the app changes its request<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] {app} is requesting updated permissions

**From top to bottom:** round picture (logo), heading, a bordered box starts, 4 paragraphs, button, the box ends, footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Invitation to an organization

<table><tr><td width="230" valign="top"><img src="../pictures/github-team-invitation.webp" width="210" alt="Unofficial example of GitHub&#x27;s email: Invitation to an organization"></td><td valign="top">

**Kind:** [Team invitation](by-type.md#team-invitation)

**Sent when:** An owner invites someone

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] @{person} has invited you to join the @{organization} organization

**From top to bottom:** round picture (logo), heading, a bordered box starts, 3 paragraphs, button, 2 paragraphs, the box ends, footer

**Source:** an email we received, 2026

**Unofficial example:** [a whole email built like this one](../templates/github-team-invitation.html), with a sender, words and pictures of our own

</td></tr></table>

### Removed from an organization

<table><tr><td width="230" valign="top"><img src="sketches/github/org-removed.svg" width="210" alt="Sketch of GitHub&#x27;s email: Removed from an organization"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** An owner removes a member

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] You have been removed from the "{organization}" organization

**From top to bottom:** round picture (logo), heading, a bordered box starts, 2 paragraphs, the box ends, footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Organization deleted

<table><tr><td width="230" valign="top"><img src="sketches/github/org-deleted.svg" width="210" alt="Sketch of GitHub&#x27;s email: Organization deleted"></td><td valign="top">

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** An owner deletes an organization

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] Organization deletion

**From top to bottom:** round picture (logo), heading, a bordered box starts, 4 paragraphs, the box ends, footer

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

</td></tr></table>

### Repository moved

**Kind:** [Account change](by-type.md#account-change)

**Sent when:** A repository gets a new owner

**Timing:** At once<br><sub>Seen in emails we received</sub>

**Subject:** [GitHub] Repository transfer from @{person} ({owner}/{repository})

**From top to bottom:** plain text, no design, 3 paragraphs

**Source:** an email we received, 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### A member asks for a paid product

<table><tr><td width="230" valign="top"><img src="sketches/github/member-request.svg" width="210" alt="Sketch of GitHub&#x27;s email: A member asks for a paid product"></td><td valign="top">

**Kind:** [Comment or mention](by-type.md#comment-or-mention)

**Sent when:** A member asks the owner to buy something

**Timing:** At once, gathered for each product<br><sub>Seen in emails we received</sub>

**Subject:** [{organization}] New requests from members for {product}

**From top to bottom:** round picture (logo), heading, a bordered box starts, 2 fact rows, 2 paragraphs, button, the box ends, footer

**Source:** an email we received, 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

</td></tr></table>

### Issue or pull request

**Kind:** [Comment or mention](by-type.md#comment-or-mention)

**Sent when:** You are mentioned, assigned, asked for a review, or watch the repository

**Timing:** At once. One thread for each issue, and an answer to the email becomes a comment<br><sub>The brand's help pages say so</sub>

**Subject:** [{owner}/{repository}] {title} (#{number})

**From top to bottom:** plain text, no design, 4 paragraphs (the comment), 1 paragraph (reply to this email or view it on GitHub)

**Source:** [the brand's help page](https://docs.github.com/en/account-and-profile/managing-subscriptions-and-notifications-on-github/setting-up-notifications/configuring-notifications), read 27 December 2026

**Start from:** [Comment notification](../templates/comment-notification.html)

### Vulnerable package

**Kind:** [Security alert](by-type.md#security-alert)

**Sent when:** A package in one of your repositories has a known hole

**Timing:** At once for high and critical ones, or a digest once a day or week for up to 10 repositories<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/configure-dependabot-notifications), read 27 December 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### Conference tickets

<table><tr><td width="230" valign="top"><img src="sketches/github/universe.svg" width="210" alt="Sketch of GitHub&#x27;s email: Conference tickets"></td><td valign="top">

**Kind:** [Event invitation](by-type.md#event-invitation)

**Sent when:** The yearly conference opens for sign-up

**Timing:** Three months before<br><sub>The email itself says so</sub>

**Subject:** Registration for GitHub Universe is live

**Differs from the brand's usual look:** behind the email `#000000`, the email `#000000`, text `#ffffff`, button `#ffffff`, words on the button `#000000`, width 612 px

**From top to bottom:** background turns `#000000`, logo, full-width picture, 250 px high, heading of 32 px, 3 paragraphs (date, place), button, 3 paragraphs, grid of 3 by 1, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/registration-for-github-universe-23-is-live), 17 August 2023

**Start from:** [Vimeo webinar invitation](../templates/vimeo-webinar-invitation.html)

</td></tr></table>

### Conference discount

<table><tr><td width="230" valign="top"><img src="sketches/github/universe-offer.svg" width="210" alt="Sketch of GitHub&#x27;s email: Conference discount"></td><td valign="top">

**Kind:** [Offer](by-type.md#offer)

**Sent when:** Tickets are still for sale

**Timing:** Two weeks before<br><sub>The email itself says so</sub>

**Subject:** 20% off GitHub Universe tickets

**Differs from the brand's usual look:** behind the email `#e3e3e3`, width 660 px, button `#1f883d`

**From top to bottom:** full-width picture, 284 px high, heading of 28 px, 1 paragraph, button, 4 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/heads-up-20-off-github-universe-tickets), 16 October 2024

**Start from:** [DoorDash grocery offer](../templates/doordash-grocery-offer.html)

</td></tr></table>

### Newsletter for companies

<table><tr><td width="230" valign="top"><img src="sketches/github/enterprise-news.svg" width="210" alt="Sketch of GitHub&#x27;s email: Newsletter for companies"></td><td valign="top">

**Kind:** [Newsletter](by-type.md#newsletter)

**Sent when:** The reader works at a company that uses GitHub

**Timing:** Monthly<br><sub>The email itself says so</sub>

**Subject:** GitHub Enterprise Newsletter, {month}

**Differs from the brand's usual look:** width 600 px, button `#2188ff`, behind the email `#eff1f4`

**From top to bottom:** logo, 1 paragraph, full-width picture, 250 px high, heading of 25 px, 3 paragraphs, button, heading of 20 px, 3 paragraphs, button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/github-enterprise-newsletter-november), 7 November 2022

**Start from:** [Medium weekly digest](../templates/medium-weekly-digest.html)

</td></tr></table>

---

Not connected to GitHub. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
