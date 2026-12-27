# For coding agents

This project answers three questions about email:

1. **Which emails should this product send, and when?** Read [`brands/index.json`](brands/index.json): 225 emails from 41 brands, one per line, with `type`, `trigger`, `timing` and `subject`. As a page: [`brands/by-type.md`](brands/by-type.md).
2. **How do good ones look?** Read `brands/<brand>.json`: `style` has width, colors, fonts, heading, body and button. `emails[].layout` has the parts from top to bottom, and `emails[].style` has what differs in that email. `signature` says what makes it recognizable.
3. **What do I start from?** [`templates.json`](templates.json) lists 40 finished HTML emails in [`templates`](templates), each with its subject, preview text and the example words to replace. `follows` names the brand email that it is built like. `example` in `brands/index.json` leads the other way.

## Make an email

1. Find the kind in `brands/index.json` under `types`. `template` there is the file to start from, when there is one.
2. Compare how two or three brands do it. Take the timing and the order of the parts from them.
3. Fill in the template. Replace every `find` in `templates.json`. Use the product's own name, colors and words.
4. Put in your own pictures and host them yourself. The example pictures load from this project through jsDelivr.
5. Keep the tables and inline styles: classic Outlook needs them. Keep the plain text version in step with the HTML.
6. Marketing emails need a postal address and an unsubscribe link: `{{company_address}}` and `{{unsubscribe_url}}`.

## Read the facts right

- `basis` says how sure the timing is: `documented`, `observed` and `stated` have a source. `inferred` is a guess, so say so if you pass it on.
- `sources[].date` is when the email was collected. Several are years old.
- Subjects are patterns. `{person}` and the like stand for what the brand fills in.
- Never copy a brand's name, logo, pictures or wording into an email that you send. It misleads the reader and it is what phishing looks like.

## Get one file without cloning

`https://raw.githubusercontent.com/yttertind/html-email-templates/main/brands/index.json`, `https://raw.githubusercontent.com/yttertind/html-email-templates/main/brands/netflix.json`, `https://raw.githubusercontent.com/yttertind/html-email-templates/main/templates/password-reset.html`

## Change something

The files here are generated. Open an issue and say what is wrong, with a source.
