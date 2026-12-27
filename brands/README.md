# What emails brands send, when, and how they look

225 emails from 41 brands. For each one: what makes it go out, the timing, the subject, the parts from top to bottom, and the colors, type and measures. [See them by kind of email](by-type.md) instead.

| Brand | What it is | Emails | Kinds |
|---|---|---|---|
| [AG1](ag1.md) | Greens powder | 1 | back in stock |
| [Airbnb](airbnb.md) | Places to stay | 13 | welcome, new sign-in, booking confirmation, trip reminder, new message, review request, gift card, recommendations, product launch, new feature |
| [Amazon](amazon.md) | Online shop | 4 | order confirmation, gift card, order delivered, renewal notice |
| [Apple](apple.md) | Devices, apps and subscriptions | 8 | product launch, new feature, getting started, offer, renewal notice, price change |
| [Asana](asana.md) | Work management | 2 | team invitation, welcome |
| [Booking.com](booking-com.md) | Hotels and travel | 3 | offer, recommendations, newsletter |
| [Canva](canva.md) | Design tool | 1 | event reminder |
| [Delta Air Lines](delta.md) | Flights | 5 | booking confirmation, trip reminder, monthly recap, loyalty and rewards |
| [Discord](discord.md) | Chat for communities | 2 | welcome, account about to close |
| [DoorDash](doordash.md) | Food delivery | 6 | food order, new sign-in, offer, abandoned cart |
| [Dropbox](dropbox.md) | File storage | 5 | payment receipt, comment or mention, new sign-in, account about to close, terms update |
| [Duolingo](duolingo.md) | Language learning | 10 | welcome, weekly summary, win-back, milestone, year in review, new follower, security alert |
| [Etsy](etsy.md) | Handmade things | 3 | offer, review request, newsletter |
| [Eventbrite](eventbrite.md) | Event tickets | 4 | verify email address, event ticket, event invitation, review request |
| [Figma](figma.md) | Design tool | 6 | welcome, getting started, new feature, event invitation, comment or mention, team invitation |
| [GitHub](github.md) | Code hosting | 14 | account change, security alert, team invitation, comment or mention, event invitation, offer, newsletter |
| [Google](google.md) | Accounts and services | 5 | new sign-in, account change, year in review, account about to close |
| [Headspace](headspace.md) | Meditation | 2 | welcome, recommendations |
| [Instacart](instacart.md) | Groceries delivered | 2 | food order |
| [Klaviyo](klaviyo.md) | Email tool for shops | 1 | customer story |
| [Linear](linear.md) | Issue tracker | 2 | welcome, activity digest |
| [LinkedIn](linkedin.md) | Work network | 5 | new message, activity digest, weekly summary, recommendations, comment or mention |
| [Loom](loom.md) | Video messages | 5 | team invitation, milestone, welcome, monthly recap, year in review |
| [Lyft](lyft.md) | Rides | 5 | ride receipt, payment receipt, card about to expire, monthly recap, verify email address |
| [Medium](medium.md) | Reading and writing | 5 | sign-in link, login code, newsletter, getting started, comment or mention |
| [Netflix](netflix.md) | Film and series streaming | 12 | new sign-in, account change, welcome, price change, cancellation confirmed, win-back, recommendations, review request, weekly summary, new feature |
| [Nike](nike.md) | Sports clothes | 5 | order shipped, order delivered, review request, abandoned cart, loyalty and rewards |
| [Notion](notion.md) | Notes and documents | 5 | getting started, team invitation, new feature, comment or mention |
| [PayPal](paypal.md) | Payments | 4 | payment receipt, money moved, monthly recap, terms update |
| [Pinterest](pinterest.md) | Pictures and ideas | 2 | recommendations |
| [Shopify](shopify.md) | Online shops for businesses | 8 | welcome, trial ending, getting started, win-back, order confirmation, order shipped, order delivered, abandoned cart |
| [Slack](slack.md) | Chat for teams | 6 | login code, team invitation, new message, trial ending, offer, win-back |
| [Spotify](spotify.md) | Music streaming | 12 | verify email address, sign-in link, login code, new sign-in, payment receipt, renewal notice, recommendations, offer, invite a friend |
| [Starbucks](starbucks.md) | Coffee shops | 2 | loyalty and rewards |
| [Strava](strava.md) | Training diary | 11 | welcome, new follower, comment or mention, monthly recap, year in review, milestone, trial ending, payment receipt, account about to close |
| [Stripe](stripe.md) | Payments for businesses | 15 | verify email address, password reset, login code, new sign-in, account change, getting started, security alert, money moved, invoice, newsletter, payment receipt, failed payment, trial ending, card about to expire, renewal notice |
| [Substack](substack.md) | Newsletters by writers | 1 | year in review |
| [Uber](uber.md) | Rides and food delivery | 12 | ride receipt, food order, login code, new sign-in, payment receipt, monthly recap, welcome, account about to close, gift card, offer, terms update |
| [Venmo](venmo.md) | Payments between friends | 1 | money moved |
| [Vercel](vercel.md) | Web hosting | 9 | getting started, weekly summary, year in review, new sign-in, account change, security alert, renewal notice, failed payment |
| [Vimeo](vimeo.md) | Video for companies | 1 | event invitation |

## How we know

Colors, type and measures were read from the HTML of the emails, at 760 pixels wide and in light mode. For emails that we received, the order of the parts comes from the text. The timing is marked in four ways:

| `basis` | What it means | Emails |
|---|---|---|
| `documented` | The brand's help pages say so | 28 |
| `observed` | Seen in emails we received | 49 |
| `stated` | The email itself says so | 25 |
| `inferred` | Our guess from the words of the email | 123 |

Each email has its source and the date. Brands change their emails, and some of these are several years old, so look at the date before you call it their style today.

## The files

- `<brand>.json` holds the facts. `<brand>.md` is the same as a page.
- [`index.json`](index.json) has every email on one line, with brand, kind, trigger, timing and subject.
- `example` there names a whole HTML email of ours, built like that one, when there is one.
- `sketches/<brand>/<email>.svg` is a simplified drawing of the parts, in the brand's colors and measures.

The parts in `layout`, from top to bottom:

| `block` | What it is |
|---|---|
| `logo` | The brand's mark or name |
| `heading` | A headline. `size` is its size in pixels when it differs from the brand's usual one |
| `text` | Paragraphs. `count` says how many |
| `button` | One button. `full` fills the width, `outline` has a border and no fill |
| `buttons` | Several buttons side by side |
| `image` | One picture, `height` pixels high. It fills the width, or is smaller than the text column when `inset` |
| `grid` | Pictures or tiles in `columns` and `rows` |
| `rows` | Facts, with the name at the left and the value at the right |
| `list` | Items under each other, each with an icon or a small picture |
| `steps` | Numbered steps |
| `stats` | Large numbers with a small label |
| `total` | The sum, large |
| `code` | A code to type or copy |
| `avatar` | A round picture of a person, or an icon in its place |
| `stars` | A rating to press |
| `progress` | A line that shows how far something has come |
| `map` | A map |
| `panel` | A tinted box with text |
| `box` | A thin border starts here and ends at `endbox` |
| `section` | From here on the background is another color |
| `divider` | A thin line |
| `plain` | Plain text only, with no design |
| `footer` | Address, links and why the reader got the email |

## What is left out

No logos, pictures or texts from the brands. Names of brands say whose email is described. We are not connected to any of them. Learn from the structure, and use your own name, words and pictures: a copy of a brand's email is what phishing looks like.

Something wrong or missing? [Tell us](https://github.com/yttertind/html-email-templates/issues/new/choose).
