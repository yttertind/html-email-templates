# Dropbox emails: which ones they send, when, and how they look

File storage. 5 emails described. The same facts for code: [`dropbox.json`](dropbox.json).

<table><tr><td valign="top" width="170"><a href="#payment-received"><img src="sketches/dropbox/payment.svg" width="150" alt="Picture: Payment received"></a><br>Payment received</td><td valign="top" width="170"><a href="#comments-on-a-file"><img src="sketches/dropbox/comment.svg" width="150" alt="Picture: Comments on a file"></a><br>Comments on a file</td></tr></table>

| Email | Sent when | Timing | How we know |
|---|---|---|---|
| [Payment received](#payment-received) | A plan is paid | Right after paying | Our guess |
| [Comments on a file](#comments-on-a-file) | Someone comments on a shared file | Soon after | Our guess |
| [New device or place](#new-device-or-place) | The account opens somewhere new | The first time only | Brand's help pages |
| [Unused account](#unused-account) | The account has not been used for 12 months | Several times, each with the last date. Files are deleted within 90 days after it closes | Brand's help pages |
| [Terms update](#terms-update) | The terms change | Once for each change | Emails received |

## How they look

| | |
|---|---|
| **Width** | 528 px |
| **Behind the email** | `#ffffff` |
| **The email itself** | `#ffffff` |
| **Text** | `#444444` |
| **Small print** | `#a8b9c6` |
| **Accent** | `#007ee6` |
| **Font** | Proxima Nova, then Open Sans, Lucida Grande, sans-serif |
| **Body text** | 15/25 px, `#444444` |
| **Button** | `#007ee6` with `#ffffff` words, 55 px high, corners 3 px, 15 px words |
| **Logo** | The blue box, small, centered above the text. |
| **Pictures** | Almost none in account emails. |

What makes an email look like Dropbox:

- Reads like a letter: a greeting, two short paragraphs, one blue button.
- The width is only 528 pixels.

## The emails

### Payment received

<table><tr><td width="230" valign="top"><img src="sketches/dropbox/payment.svg" width="210" alt="Sketch of Dropbox&#x27;s email: Payment received"></td><td valign="top">

**Kind:** [Payment receipt](by-type.md#payment-receipt)

**Sent when:** A plan is paid

**Timing:** Right after paying<br><sub>Our guess from the words of the email</sub>

**Subject:** Payment received, account upgraded

**From top to bottom:** logo, 3 paragraphs, button, 2 paragraphs, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/dropbox-payment-received-account-upgraded), 25 July 2019

**Start from:** [Invoice](../templates/invoice.html)

</td></tr></table>

### Comments on a file

<table><tr><td width="230" valign="top"><img src="sketches/dropbox/comment.svg" width="210" alt="Sketch of Dropbox&#x27;s email: Comments on a file"></td><td valign="top">

**Kind:** [Comment or mention](by-type.md#comment-or-mention)

**Sent when:** Someone comments on a shared file

**Timing:** Soon after<br><sub>Our guess from the words of the email</sub>

**Subject:** Comments on {file}

**Differs from the brand's usual look:** width 696 px

**From top to bottom:** logo, tinted box (file name), round picture, 2 paragraphs (the comment), button, footer

**Source:** [the email on Really Good Emails](https://reallygoodemails.com/emails/comments-on-screenshot-xxxxx-png), 19 December 2016

**Start from:** [Comment notification](../templates/comment-notification.html)

</td></tr></table>

### New device or place

**Kind:** [New sign-in](by-type.md#new-sign-in)

**Sent when:** The account opens somewhere new

**Timing:** The first time only<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://help.dropbox.com/accounts-billing/security/accessed-new-location), read 27 December 2026

**Start from:** [New sign-in alert](../templates/new-sign-in.html)

### Unused account

**Kind:** [Account about to close](by-type.md#account-about-to-close)

**Sent when:** The account has not been used for 12 months

**Timing:** Several times, each with the last date. Files are deleted within 90 days after it closes<br><sub>The brand's help pages say so</sub>

**Source:** [the brand's help page](https://help.dropbox.com/account-access/email-about-inactive-account), read 27 December 2026

### Terms update

**Kind:** [Terms update](by-type.md#terms-update)

**Sent when:** The terms change

**Timing:** Once for each change<br><sub>Seen in emails we received</sub>

**Source:** an email we received, 2026

---

Not connected to Dropbox. The sketches are simplified. Sketches and examples show no logo, picture or text of theirs. [All brands](README.md) · [By kind of email](by-type.md)
