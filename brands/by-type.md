# When brands send each kind of email

52 kinds of email, with who sends them, when, and the subject line. From 225 emails by 41 brands. [By brand](README.md) · [`index.json`](index.json) has the same for code.

- **Account:** [Welcome](#welcome), [Getting started](#getting-started), [Verify email address](#verify-email-address), [Login code](#login-code), [Sign-in link](#sign-in-link), [Password reset](#password-reset), [New sign-in](#new-sign-in), [Account change](#account-change), [Security alert](#security-alert), [Account about to close](#account-about-to-close), [Terms update](#terms-update), [Team invitation](#team-invitation)
- **Billing:** [Payment receipt](#payment-receipt), [Invoice](#invoice), [Failed payment](#failed-payment), [Card about to expire](#card-about-to-expire), [Trial ending](#trial-ending), [Renewal notice](#renewal-notice), [Price change](#price-change), [Cancellation confirmed](#cancellation-confirmed), [Money moved](#money-moved)
- **Orders:** [Order confirmation](#order-confirmation), [Order shipped](#order-shipped), [Order delivered](#order-delivered), [Food order](#food-order), [Ride receipt](#ride-receipt), [Booking confirmation](#booking-confirmation), [Trip reminder](#trip-reminder), [Event ticket](#event-ticket), [Review request](#review-request), [Gift card](#gift-card), [Abandoned cart](#abandoned-cart)
- **Activity:** [New message](#new-message), [Comment or mention](#comment-or-mention), [New follower](#new-follower), [Activity digest](#activity-digest), [Weekly summary](#weekly-summary), [Monthly recap](#monthly-recap), [Year in review](#year-in-review), [Milestone](#milestone)
- **Marketing:** [Recommendations](#recommendations), [Newsletter](#newsletter), [Product launch](#product-launch), [New feature](#new-feature), [Event invitation](#event-invitation), [Event reminder](#event-reminder), [Offer](#offer), [Invite a friend](#invite-a-friend), [Loyalty and rewards](#loyalty-and-rewards), [Win-back](#win-back), [Back in stock](#back-in-stock), [Customer story](#customer-story)

## Welcome

Greets a new customer and names one first step. Start from [Discord welcome](../templates/discord-welcome.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#welcome) | Someone makes an account | Right after signing up * | Welcome to Airbnb |
| [Asana](asana.md#welcome-to-the-trial) | A trial starts | Right after signing up * | Welcome to your Asana trial |
| [Discord](discord.md#welcome) | Someone makes an account | Right after signing up * | Welcome to Discord |
| [Duolingo](duolingo.md#welcome-with-a-tip) | Someone starts to learn | In the first days * | Our top tip to get you started |
| [Duolingo](duolingo.md#welcome-to-the-paid-plan) | Someone starts Super Duolingo | Right after paying * | Welcome to Super Duolingo |
| [Figma](figma.md#welcome) | Someone makes an account | Right after signing up * | Welcome to Figma |
| [Headspace](headspace.md#welcome-to-the-paid-plan) | Someone starts a subscription | Right after paying * | Welcome to Headspace Plus |
| [Linear](linear.md#welcome) | Someone makes a workspace | Right after signing up * | Welcome to Linear |
| [Loom](loom.md#welcome) | Someone makes an account | Right after signing up * | Welcome to Loom |
| [Netflix](netflix.md#welcome) | Someone starts a membership | Right after signing up * | Welcome to Netflix, {first name} |
| [Shopify](shopify.md#your-shop-is-ready) | Someone starts a trial | Right after signing up * | Say hello to your store |
| [Strava](strava.md#welcome) | Someone makes an account | Right after signing up * | Welcome to Strava |
| [Uber](uber.md#welcome) | Someone makes an account | Right after signing up * | Welcome to Uber, {first name} |

## Getting started

Teaches the product in the first days or weeks. Start from [Discord welcome](../templates/discord-welcome.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Apple](apple.md#welcome-to-an-app) | Someone starts to use Apple News | In the first days * | Welcome to {app} |
| [Figma](figma.md#you-joined-a-team) | Someone joins a team | Right after * | Congrats on joining your team in Figma |
| [Medium](medium.md#how-to-find-good-stories) | The reader is new | In the first weeks * | Are you reading the best stories? |
| [Notion](notion.md#your-first-week) | A week has passed since sign-up | After 7 days | Week 1 in Notion |
| [Shopify](shopify.md#after-you-open) | The shop is open | In the first weeks * | What to do after launching your store |
| [Stripe](stripe.md#finish-setting-up) | An account was opened but cannot take payments yet | Days after signing up | Continue setting up your Stripe account |
| [Vercel](vercel.md#get-started) | Someone makes a free account | Right after signing up * | Start with {plan} |

## Verify email address

Proves that the address belongs to the person who signed up. Start from [Verify email address](../templates/verify-email.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Eventbrite](eventbrite.md#verify-your-address) | Someone makes an account | At once * | Verify your email address |
| [Lyft](lyft.md#confirm-work-address) | Someone adds a work address | At once * | Confirm your email address to start riding for work |
| [Spotify](spotify.md#confirm-your-account) | Someone signs up with an email address | At once * | Confirm your account |
| [Stripe](stripe.md#verify-your-address) | A business signs up | At once * | Verify your email to start using Stripe |

## Login code

Carries a short code that works once. Start from [Login code](../templates/login-code.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Medium](medium.md#login-code) | Someone asks to sign in | At once * | Your login code |
| [Slack](slack.md#confirmation-code) | Someone signs in or signs up | At once * | Slack confirmation code: {code} |
| [Spotify](spotify.md#login-code) | Someone signs in without a password | At once. The code works once, for 20 minutes | Your Spotify login code: {code} |
| [Stripe](stripe.md#confirm-your-login) | A login looks unusual | At once * | Confirm your login |
| [Uber](uber.md#login-code) | Someone signs in with an email address | At once | {code} and nothing else |

## Sign-in link

Signs the reader in with one press. Start from [Magic link](../templates/magic-link.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Medium](medium.md#sign-in-link) | Someone asks to sign in | At once * | Sign in to Medium |
| [Spotify](spotify.md#log-in-without-a-password) | Someone asks for a sign-in link | At once * | Log in to Spotify |

## Password reset

Lets someone who is locked out choose a new password. Start from [Password reset](../templates/password-reset.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Stripe](stripe.md#reset-your-password) | Someone asks for a new password | At once * | Reset your Stripe password |

## New sign-in

Says that someone signed in from a new device or place. Start from [New sign-in alert](../templates/new-sign-in.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#code-or-new-sign-in) | Someone signs in on a new device | At once | Account activity: new login from {browser} with {system} |
| [DoorDash](doordash.md#new-login) | Someone signs in on a new device | At once * | New login to your DoorDash account |
| [Dropbox](dropbox.md#new-device-or-place) | The account opens somewhere new | The first time only |  |
| [Google](google.md#new-sign-in) | Someone signs in on a new device | At once, with a copy to the recovery address | Security alert |
| [Netflix](netflix.md#new-device-signed-in) | Someone signs in from a device the account has not used | At once, also when it is a new person in the household | A new device is using your account |
| [Spotify](spotify.md#new-login) | The account opens somewhere new | Within a minute after the login | New login to Spotify |
| [Stripe](stripe.md#unknown-device) | The account opens on a new device | At once | Unrecognized device signed in to your Stripe account |
| [Uber](uber.md#used-on-a-new-device) | The account opens on a new device | At once * | Your account was used on a new device |
| [Vercel](vercel.md#new-sign-in) | Someone signs in from a new device | At once |  |

## Account change

Confirms that a password, address, passkey, app or member was changed. Start from [New sign-in alert](../templates/new-sign-in.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [GitHub](github.md#passkey-added) | A passkey is added to the account | At once | [GitHub] A passkey was added to your account |
| [GitHub](github.md#address-added) | An email address is added to the account | At once | [GitHub] An email address was added to your account. |
| [GitHub](github.md#app-got-access) | Someone lets another app read the account | At once | [GitHub] A third-party OAuth application has been added to your account |
| [GitHub](github.md#removed-from-an-organization) | An owner removes a member | At once | [GitHub] You have been removed from the "{organization}" organization |
| [GitHub](github.md#organization-deleted) | An owner deletes an organization | At once | [GitHub] Organization deletion |
| [GitHub](github.md#repository-moved) | A repository gets a new owner | At once | [GitHub] Repository transfer from @{person} ({owner}/{repository}) |
| [Google](google.md#you-shared-data-with-a-site) | Someone uses Sign in with Google on a site for the first time | Within a minute | You shared some account data with {site} |
| [Google](google.md#new-card) | A card is added | At once * | {first name}, you added a new card to your account |
| [Netflix](netflix.md#password-changed) | The password was changed | At once * | Your password has been changed |
| [Stripe](stripe.md#address-changed) | The email address of the account is changed | At once, to the old address | Your Stripe email address has changed |
| [Vercel](vercel.md#domain-needs-setup) | A domain points to the wrong place | Gathered in one email |  |

## Security alert

Warns about a risk and says what to do. Start from [New sign-in alert](../templates/new-sign-in.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Duolingo](duolingo.md#password-found-elsewhere) | A password shows up in a leak from another site | When the leak is found |  |
| [GitHub](github.md#app-asks-for-more) | An installed app wants wider access | At once, and again when the app changes its request | [GitHub] {app} is requesting updated permissions |
| [GitHub](github.md#vulnerable-package) | A package in one of your repositories has a known hole | At once for high and critical ones, or a digest once a day or week for up to 10 repositories |  |
| [Stripe](stripe.md#payment-blocked) | Stripe stops a payment with high risk | At once * | Stripe blocked a high risk payment on your account |
| [Vercel](vercel.md#deployment-failed) | A deployment fails | At once, unless it is seen in the app first |  |
| [Vercel](vercel.md#close-to-a-limit) | Usage passes a threshold | At once |  |

## Account about to close

Gives a date for deletion and one way to stop it.

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Discord](discord.md#unused-account) | The account has not been used for two years | 30 days before it is deleted, again 13 days before, and on the last day |  |
| [Dropbox](dropbox.md#unused-account) | The account has not been used for 12 months | Several times, each with the last date. Files are deleted within 90 days after it closes |  |
| [Google](google.md#unused-account) | The account has not been used for two years | Before anything is deleted, to the account and the recovery address |  |
| [Strava](strava.md#account-will-be-deleted) | The account has not been used for a long time | Before it is deleted * | Log in to keep your account from being deleted |
| [Uber](uber.md#account-closes) | The account has not been used for a long time | 30 days before it closes | Your account closes in 30 days unless you log in |

## Terms update

Says that terms, prices or privacy rules change, and when.

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Dropbox](dropbox.md#terms-update) | The terms change | Once for each change |  |
| [PayPal](paypal.md#policy-update) | The terms change | Before the change |  |
| [Uber](uber.md#privacy-notice) | The privacy rules change | Once for each change | We have updated our privacy notices |

## Team invitation

Invites someone to a shared workspace. Start from [GitHub team invitation](../templates/github-team-invitation.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Asana](asana.md#invited-to-a-team) | Someone invites a colleague | At once * | Action required: {person} invited you to join {team} in Asana |
| [Figma](figma.md#invitations-and-requests) | Someone shares a file or asks for access | At once |  |
| [GitHub](github.md#invitation-to-an-organization) | An owner invites someone | At once | [GitHub] @{person} has invited you to join the @{organization} organization |
| [Loom](loom.md#reminder-of-an-invitation) | An invitation has not been answered | Days after the first | Reminder: {person} has invited you to join your team |
| [Notion](notion.md#invited-to-a-page) | Someone shares a page | At once * | {person} has invited you to {page} |
| [Slack](slack.md#invitation-to-a-workspace) | A member invites someone | At once * | {person} has invited you to join a Slack workspace |

## Payment receipt

Proves a payment. Start from [Invoice](../templates/invoice.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Dropbox](dropbox.md#payment-received) | A plan is paid | Right after paying * | Payment received, account upgraded |
| [Lyft](lyft.md#ride-pass-bought) | Someone buys a pass | Right after paying * | Ride pass purchase confirmed |
| [PayPal](paypal.md#receipt-for-a-payment) | A payment goes through | At once * | Receipt for your payment to {shop} |
| [Spotify](spotify.md#order-confirmation) | Someone starts Premium | At once, with the receipt attached | Order confirmation for {plan} |
| [Strava](strava.md#receipt) | A subscription is paid | Right after paying | Your Strava receipt |
| [Stripe](stripe.md#receipt-to-a-customer) | A payment to a shop succeeds and the shop has turned receipts on | When the payment succeeds, never when it fails | Your receipt from {business} #{number} |
| [Uber](uber.md#membership-payment) | Uber One is paid | Each time it renews * | Uber One payment confirmation |

## Invoice

Asks for a payment, or files one for the books. Start from [Invoice](../templates/invoice.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Stripe](stripe.md#tax-invoice-ready) | A month is over and Stripe has taken fees | Between the 3rd and the 6th of the next month | A new {business} tax invoice is available |

## Failed payment

Asks for a new card before access stops. Start from [Failed payment](../templates/failed-payment.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Stripe](stripe.md#payment-failed-to-a-customer) | A subscription payment fails | After every failed attempt |  |
| [Vercel](vercel.md#payment-failed) | An invoice cannot be paid | At once |  |

## Card about to expire

Asks for a new card before a payment fails. Start from [Failed payment](../templates/failed-payment.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Lyft](lyft.md#card-about-to-expire) | The saved card is about to expire | Before the date on the card * | Your card is about to expire |
| [Stripe](stripe.md#card-expires-to-a-customer) | The saved card is about to expire | One month before |  |

## Trial ending

Says when a trial ends and what happens then. Start from [Slack trial ending](../templates/slack-trial-ends.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Shopify](shopify.md#trial-is-over) | The free days are used up | After the trial * | Extend your trial for just $1 |
| [Slack](slack.md#trial-ends) | A free trial of a paid plan runs out | 7 days before | {workspace}: the free trial ends in 7 days |
| [Strava](strava.md#trial-ends) | A free preview is running out | 4 days before | 4 days left. Do not miss out |
| [Stripe](stripe.md#trial-ends-to-a-customer) | A free trial is about to end | 7 days before |  |

## Renewal notice

Says when a plan renews and for how much. Start from [Amazon Prime renewal notice](../templates/amazon-membership-renewal.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Amazon](amazon.md#prime-renews-soon) | The membership is about to renew | Some days before, with the date | Your Prime membership renews soon |
| [Apple](apple.md#subscription-ends) | A plan will not renew | Before the last day * | Your {service} membership |
| [Spotify](spotify.md#your-plan-goes-on) | The first month of a plan has passed | 30 days after the start | We hope you like {plan} |
| [Stripe](stripe.md#renewal-to-a-customer) | A subscription will renew | As many days before as the shop chooses |  |
| [Vercel](vercel.md#domain-renews) | A domain will renew by itself | About 30 days and 5 days before. Without automatic renewal: about 60 and 35 days before it expires |  |

## Price change

Says what the plan will cost, and from when. Start from [Amazon Prime renewal notice](../templates/amazon-membership-renewal.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Apple](apple.md#price-goes-up) | The price of an app subscription rises | Before the new price starts, together with a push message. Larger rises need a yes |  |
| [Netflix](netflix.md#price-change) | The price of the plan goes up | One month before the first bill with the new price | Confirmation of changes to your membership |

## Cancellation confirmed

Confirms the end date and leaves the door open. Start from [Duolingo win-back](../templates/duolingo-win-back.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Netflix](netflix.md#membership-cancelled) | A member cancels | Right after cancelling * | We are sorry to say goodbye |

## Money moved

Says that money was sent or is on its way. Start from [Uber trip receipt](../templates/uber-trip-receipt.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [PayPal](paypal.md#money-in-your-account) | There is unused money in the account | Not known * | There is money in your account |
| [Stripe](stripe.md#payout-on-its-way) | Money is sent to the bank | On each payout, with the day it should arrive | Your {amount} payout for {business} is on the way |
| [Venmo](venmo.md#transfer-to-the-bank) | Someone moves money to a bank account | At once * | Your bank transfer has been initiated |

## Order confirmation

Lists what was bought and what happens next. Start from [Amazon order confirmation](../templates/amazon-order-confirmation.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Amazon](amazon.md#order-confirmation) | An order is placed | At once * | Your Amazon.com order #{number} |
| [Shopify](shopify.md#order-confirmed-to-a-customer) | A customer pays in a shop | At once |  |

## Order shipped

Gives the tracking number and the delivery date. Start from [Shipping notification](../templates/shipping-notification.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Nike](nike.md#order-sent) | The parcel leaves | At once * | Order dispatched |
| [Shopify](shopify.md#order-sent-to-a-customer) | The shop marks the order as sent. Later also when the tracking changes and when it is out for delivery | At each step |  |

## Order delivered

Says that the parcel is there, and opens returns and reviews. Start from [Shipping notification](../templates/shipping-notification.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Amazon](amazon.md#your-gift-was-opened-or-delivered) | A gift you sent arrives | At once * | A gift from {person} was delivered |
| [Nike](nike.md#order-arrived) | The parcel is delivered | The same day * | Your order has arrived |
| [Shopify](shopify.md#order-delivered-to-a-customer) | The parcel is delivered | At once |  |

## Food order

Confirms a meal and when it arrives, or gives the receipt after. Start from [Instacart order confirmation](../templates/instacart-order-confirmation.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [DoorDash](doordash.md#order-confirmed) | An order is placed | At once * | Order confirmation for {first name} from {restaurant} |
| [DoorDash](doordash.md#final-receipt) | The total changed, for example when a shop lacked an item | After delivery * | Final receipt for {first name} from {shop} |
| [DoorDash](doordash.md#ready-for-pickup) | The food can be picked up | At once * | Your {restaurant} pickup order is ready |
| [Instacart](instacart.md#order-confirmed) | An order is placed | At once * | Your {shop} order is confirmed for {date} |
| [Instacart](instacart.md#receipt-after-delivery) | The goods are delivered | Right after * | Your Instacart order receipt |
| [Uber](uber.md#food-order-receipt) | A food order is placed or delivered | The same hour * | Your {weekday} {part of the day} order with Uber Eats |
| [Uber](uber.md#food-order-cancelled) | An order is stopped | At once * | The receipt subject with the word canceled |

## Ride receipt

Proves what a ride cost, with the route. Start from [Uber trip receipt](../templates/uber-trip-receipt.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Lyft](lyft.md#ride-receipts-of-the-day) | The rides of the day are over | Once, with all rides of the day | Your receipt for rides on {date} |
| [Uber](uber.md#trip-receipt) | A ride ends | Within minutes after the ride | Your {weekday} {part of the day} trip with Uber |

## Booking confirmation

Holds everything the traveller needs: place, dates, price, address. Start from [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#booking-request-sent) | A guest asks for a place that the host must approve | At once. The host has 24 hours to answer | Booking request sent to {place} |
| [Airbnb](airbnb.md#booking-confirmed-with-receipt) | The host accepts, or the place can be booked at once | Within a minute | Confirmed: here is your receipt for {dates} |
| [Delta Air Lines](delta.md#flight-booked) | A flight is paid | At once * | Your flight confirmation: {airport} |

## Trip reminder

Comes shortly before a stay or a flight with the practical facts. Start from [Airbnb booking confirmation](../templates/airbnb-booking-confirmed.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#pack-your-bags) | A stay is coming up | Two days before check-in, and also eight days before when it was booked early | Reservation reminder: {date} |
| [Airbnb](airbnb.md#welcome-to-the-place) | It is the day of arrival | In the afternoon of check-in day | Welcome to {place}, {first name} |
| [Delta Air Lines](delta.md#your-trip) | The flight is coming up | Days before * | Your {from} to {to} trip details |
| [Delta Air Lines](delta.md#what-waits-on-board) | The flight is close | Days before * | What you can look forward to on your flight to {city} |

## Event ticket

Carries the ticket, the time and the place. Start from [Eventbrite ticket confirmation](../templates/eventbrite-ticket-confirmation.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Eventbrite](eventbrite.md#your-tickets) | Someone orders tickets | At once * | Your tickets for {event} |

## Review request

Asks for a rating while the memory is fresh. Start from [Etsy review request](../templates/etsy-review-request.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#write-a-review) | The guest has checked out | On check-out day, then a reminder two days later with the last date. Reviews close 14 days after check-out | Write a review of {host} |
| [Airbnb](airbnb.md#you-got-a-review) | The other side has written a review | At once when both have written, or after 14 days | {host} wrote a review |
| [Etsy](etsy.md#review-what-you-bought) | Something bought has arrived | After delivery * | {first name}, you have new items to review |
| [Eventbrite](eventbrite.md#how-was-it) | The event is over | In the days after * | How was it? Rate {event} |
| [Netflix](netflix.md#what-did-you-think) | The reader has watched a film | Not known * | What did you think of {title}? |
| [Nike](nike.md#how-was-the-delivery) | The parcel is delivered | Soon after * | Delivery confirmed |

## Gift card

Shows a gift, who it is from and how to use it.

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#gift-card-receipt) | Someone buys a gift card | Right after paying * | Your Airbnb gift confirmation |
| [Amazon](amazon.md#gift-card) | Someone sends a gift card | On the day the sender picks * | {person} sent you an Amazon gift card |
| [Uber](uber.md#gift-from-a-friend) | Someone sends you a gift card | At once, or on the day the sender picks * | {first name} has sent you an Uber gift |

## Abandoned cart

Shows what was left behind. Start from [Nike abandoned cart](../templates/nike-abandoned-cart.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [DoorDash](doordash.md#saved-cart) | Goods were left in the cart | Not known * | We saved this {shop} cart for you |
| [Nike](nike.md#left-in-the-cart) | Goods were left in the cart | Not known * | Good stuff is in your cart |
| [Shopify](shopify.md#left-checkout-to-a-customer) | A customer gives an address in the checkout and leaves | The checkout counts as left after 10 minutes. The shop picks how long to wait |  |

## New message

Says that a person wrote, and links to the answer box. Start from [Comment notification](../templates/comment-notification.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#message-from-the-host) | Host or guest writes in the app | At once. All messages about one stay are kept in one thread | RE: Reservation for {place}, {dates} |
| [LinkedIn](linkedin.md#new-message) | Someone writes | At once | {person} just messaged you |
| [Slack](slack.md#messages-you-missed) | Someone mentions you, writes to you or answers in a thread while you are away | Gathered every 15 minutes or once an hour, as the reader chooses |  |

## Comment or mention

Says who wrote what, and where. Start from [Comment notification](../templates/comment-notification.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Dropbox](dropbox.md#comments-on-a-file) | Someone comments on a shared file | Soon after * | Comments on {file} |
| [Figma](figma.md#comments-on-a-file) | Someone comments on a file you follow | Gathered every 30 minutes for each file |  |
| [GitHub](github.md#a-member-asks-for-a-paid-product) | A member asks the owner to buy something | At once, gathered for each product | [{organization}] New requests from members for {product} |
| [GitHub](github.md#issue-or-pull-request) | You are mentioned, assigned, asked for a review, or watch the repository | At once. One thread for each issue, and an answer to the email becomes a comment | [{owner}/{repository}] {title} (#{number}) |
| [LinkedIn](linkedin.md#comment-on-a-post) | Someone comments on a post | At once |  |
| [Medium](medium.md#replies-mentions-and-followers) | Someone answers, names or follows the reader | As the reader chooses for each kind |  |
| [Notion](notion.md#mentions-and-comments) | Someone names the reader or comments | When Notion is not open, or when the notice is not read within five minutes |  |
| [Strava](strava.md#new-comment) | Someone comments on an activity | At once, at most five emails for each activity of someone else | {person} commented on {activity}! |
| [Strava](strava.md#mention) | Someone names the reader in a comment | At once |  |

## New follower

Shows the person who follows you.

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Duolingo](duolingo.md#new-follower) | Someone follows the reader | At once * | {person} is now following you |
| [Strava](strava.md#new-follower) | Someone follows the reader | At once | {person} is now following you on Strava. |
| [Strava](strava.md#a-friend-joined) | Someone from the address book makes an account | At once * | {person} joined Strava |

## Activity digest

Gathers unread activity in one email. Start from [LinkedIn post numbers](../templates/linkedin-post-numbers.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Linear](linear.md#unread-notifications) | There are notifications you have not read | In the morning, and later when new ones wait. The wait depends on how urgent they are | {n} unread notifications on {workspace} |
| [LinkedIn](linkedin.md#unread-messages) | Several messages wait | Later the same day | {person} and {person} sent new messages |

## Weekly summary

Shows what the reader did or used this week. Start from [Weekly summary](../templates/weekly-summary.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Duolingo](duolingo.md#weekly-report) | The reader practised during the week | Weekly | Good job this week, {first name}! Your stats |
| [LinkedIn](linkedin.md#how-your-posts-did) | The reader has posted | Weekly, on Tuesdays | Last week your posts got {n} views |
| [Netflix](netflix.md#what-the-children-watched) | A children's profile is in use | Weekly | Weekly recap for {profile} |
| [Vercel](vercel.md#weekly-usage) | A week of use | Weekly, on the same weekday | Weekly usage summary for {team} |

## Monthly recap

Turns a month of use into a few big numbers. Start from [Strava monthly recap](../templates/strava-monthly-recap.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Delta Air Lines](delta.md#miles-statement) | A month is over | Monthly | Your {month} SkyMiles statement is here |
| [Loom](loom.md#monthly-review) | A month is over | Monthly | Your {month} Loom review |
| [Lyft](lyft.md#your-month) | A month is over | Monthly | Your month with Lyft |
| [PayPal](paypal.md#monthly-statement) | A month is over | Monthly | Your {month} account statement is available |
| [Strava](strava.md#monthly-numbers) | A month is over | In the last days of the month or the first of the next * | Your monthly stats recap has arrived |
| [Uber](uber.md#your-recent-rides) | A month has passed | Monthly | Your recent rides with Uber |

## Year in review

Turns a year of use into something to share. Start from [Strava monthly recap](../templates/strava-monthly-recap.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Duolingo](duolingo.md#year-in-review) | The year is ending | Early December | Your Year in Review is ready |
| [Google](google.md#year-in-review) | A year with Google One is over | January | Your {year} Google One Year in Review |
| [Loom](loom.md#year-in-review) | A year is over | After the new year * | The Loom year in review is here |
| [Strava](strava.md#year-so-far) | The year has started | Early in the year * | Your year on Strava so far |
| [Substack](substack.md#your-reading-this-summer) | A season is over | September | You read {n} words this summer |
| [Vercel](vercel.md#year-in-review) | The year is ending | Mid December, with numbers up to the end of November | Your Vercel Wrapped {year} |

## Milestone

Marks an anniversary, a first time or a lost record.

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Duolingo](duolingo.md#anniversary) | It is a year since the reader joined | Yearly * | A play on the word anniversary |
| [Loom](loom.md#your-video-was-watched) | Someone watches the video for the first time | At once * | Your video has been viewed |
| [Strava](strava.md#someone-took-your-title) | Another person beats the reader | At once * | There it goes! {person} took your title |

## Recommendations

Picks things that fit the reader. Start from [Spotify concerts near you](../templates/spotify-concerts-near-you.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#places-to-dream-about) | The reader has not booked for a while | Seasonal * | Teases with a kind of trip, such as a lake |
| [Booking.com](booking-com.md#your-next-trip) | The reader has travelled before | Not known * | {first name}, your next adventure is calling |
| [Headspace](headspace.md#fits-into-any-day) | The reader has an account | Not known * | Fit Headspace into any day or night |
| [LinkedIn](linkedin.md#new-jobs) | A saved job search has new hits | As often as the reader chooses * | {n} new jobs for {role} |
| [Netflix](netflix.md#finish-what-you-started) | A series was started and then left | Not known * | Names the series and asks the reader to finish it |
| [Netflix](netflix.md#because-you-watched) | The reader finishes a title and something similar exists | Not known * | New suggestion because you watched {title} |
| [Netflix](netflix.md#new-season-coming) | A title the reader may like gets a release date | Weeks before the release * | Names the day and the series |
| [Pinterest](pinterest.md#new-pictures-for-a-board) | The reader has a board | Weekly * | 10 new Pins for your {board} board |
| [Pinterest](pinterest.md#people-to-follow) | The reader follows few people | Not known * | Here are creators you might like |
| [Spotify](spotify.md#concerts-near-you) | Artists the reader plays have dates nearby | Regular * | Names the artists or the city |
| [Spotify](spotify.md#playlists-for-you) | The season changes | Seasonal * | Ties playlists to a season |
| [Spotify](spotify.md#new-music) | Artists the reader follows release something | Weekly * | New music from artists you love, with {artist} |

## Newsletter

Comes on a fixed day with things to read. Start from [Medium weekly digest](../templates/medium-weekly-digest.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Booking.com](booking-com.md#city-guides) | The reader gets the newsletter | Not known * | 5 city guides for your next long weekend |
| [Etsy](etsy.md#theme-collection) | Something that many talk about | When it is current * | Names the collection |
| [GitHub](github.md#newsletter-for-companies) | The reader works at a company that uses GitHub | Monthly | GitHub Enterprise Newsletter, {month} |
| [Medium](medium.md#digest) | The reader has chosen topics to follow | Daily or weekly, as the reader chooses | Names the first story |
| [Stripe](stripe.md#developer-digest) | The reader builds with Stripe | Monthly * | Stripe Developer Digest: {main news} |

## Product launch

Shows something new to buy or use. Start from [Apple product launch](../templates/apple-product-launch.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#big-launch) | A new version of the service | Once, on launch day * | Says that everything is new |
| [Apple](apple.md#new-watch) | A new product can be bought | Launch day * | Introducing {product} |
| [Apple](apple.md#what-we-announced) | An Apple event is over | The day after * | A recap of everything we announced at the Apple Event |
| [Apple](apple.md#get-ready-to-order) | An order window opens soon | Five days before | Prepare for {product}, pre-order on {date} |

## New feature

Explains what is new in a product the reader has. Start from [Figma release notes](../templates/figma-release-notes.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Airbnb](airbnb.md#tip-for-hosts) | Hosts get a new tool | Once * | Names the new tool |
| [Apple](apple.md#new-in-your-plan) | Something new is part of a plan the reader pays for | Once * | Now included in your subscription: {app} |
| [Figma](figma.md#release-notes) | A month of new features | Monthly | {month} release notes from Figma |
| [Netflix](netflix.md#new-feature) | Something new works for all members | Once, at the launch * | New: introducing {feature} |
| [Notion](notion.md#new-product) | A big new feature | Once, on launch day * | Meet the new {feature} |
| [Notion](notion.md#for-developers) | Something new to build with | Once * | Names the platform |

## Event invitation

Asks the reader to come, with date and place. Start from [Vimeo webinar invitation](../templates/vimeo-webinar-invitation.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Eventbrite](eventbrite.md#get-your-tickets) | The reader looked at an event and it is coming up | Days before * | Get your tickets for {event} |
| [Figma](figma.md#conference) | The yearly conference | Around the event * | Config {year} |
| [GitHub](github.md#conference-tickets) | The yearly conference opens for sign-up | Three months before | Registration for GitHub Universe is live |
| [Vimeo](vimeo.md#webinar-invitation) | A webinar opens for sign-up | Days or weeks before * |  |

## Event reminder

Brings the people who signed up back at the right time. Start from [Canva event reminder](../templates/canva-event-reminder.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Canva](canva.md#event-is-close) | Someone signed up for the online event | Shortly before the event * | See you at {event} |

## Offer

Gives a price cut with an end date. Start from [DoorDash grocery offer](../templates/doordash-grocery-offer.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Apple](apple.md#free-months) | Someone buys a device that comes with a trial | After the purchase * | You just got 3 months of {service} for free |
| [Booking.com](booking-com.md#last-chance-of-a-sale) | A sale is about to end | On the last days | Black Friday: last chance |
| [DoorDash](doordash.md#first-order-offer) | Someone made an account and has not ordered | In the first days * | Hey, you made it. Here is 40% off |
| [Etsy](etsy.md#coupon-from-a-shop) | The reader looked at a shop or saved a thing | Again before the code ends * | Coupon reminder: {shop} sent you {n}% off |
| [GitHub](github.md#conference-discount) | Tickets are still for sale | Two weeks before | 20% off GitHub Universe tickets |
| [Slack](slack.md#old-messages-go) | A free workspace reaches the limit for old messages | Before the messages go | Your messages will be deleted soon. Upgrade with 50% off |
| [Spotify](spotify.md#for-top-fans) | The reader plays an artist a lot | When the goods come out * | For top fans: limited goods from {artist} |
| [Spotify](spotify.md#free-months) | The reader has no paid plan | A few times a year, with a last call on one of the last days | {n} free months of Premium |
| [Uber](uber.md#food-offer) | The reader has an unused discount | Not known * | Unlock your Uber Eats promo |

## Invite a friend

Gives the reader something to pass on.

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Spotify](spotify.md#give-a-friend-free-months) | The reader has a paid plan | A month before the offer ends and again on the last days | Give a friend three months for free |

## Loyalty and rewards

Shows points, status or a birthday gift. Start from [Starbucks rewards](../templates/starbucks-rewards.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Delta Air Lines](delta.md#halfway-to-your-status) | Half the year has passed | July | Your mid-year Medallion check-in |
| [Nike](nike.md#birthday-month) | The reader has a birthday this month | The first of the month * | It is your birthday month |
| [Starbucks](starbucks.md#how-the-stars-work) | Someone joins the club | In the first days * | Names the stars |
| [Starbucks](starbucks.md#summer-game) | The yearly game starts | On the first day * | The summer game is back |

## Win-back

Tries to bring back someone who left or stopped. Start from [Duolingo win-back](../templates/duolingo-win-back.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Duolingo](duolingo.md#reminders-stop) | The reader ignores the reminders | After days without practice * | These reminders do not seem to work |
| [Duolingo](duolingo.md#you-made-the-owl-sad) | The reader has been away for a long time | After about a month away * | You made Duo sad |
| [Duolingo](duolingo.md#do-not-give-up) | A course was started and then left | Not known * | Do not give up on learning {language} |
| [Netflix](netflix.md#come-back) | A former member has been away for a while | Not known * | {weekday} greeting that asks the reader to come back |
| [Shopify](shopify.md#start-your-business) | Someone looked and did not start | Not known * | Build your dream business |
| [Slack](slack.md#we-miss-you) | A workspace has gone quiet | Not known * | Your workspace misses you, {first name} |

## Back in stock

Tells people that something they missed can be bought again. Start from [AG1 back in stock](../templates/ag1-back-in-stock.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [AG1](ag1.md#back-in-stock) | A product that was gone can be bought again | When it is back * |  |

## Customer story

Shows what one customer did, and how. Start from [Klaviyo customer story](../templates/klaviyo-customer-story.html).

| Brand | Sent when | Timing | Subject |
|---|---|---|---|
| [Klaviyo](klaviyo.md#customer-story) | A new issue of the newsletter | Not known * | {shop}’s recipe for growth |

\* Our guess from the words of the email. The other timings come from the brand's help pages, from emails we received, or from the email itself.
