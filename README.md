# HTML email templates, and what emails brands send

- **[24 free HTML email templates](#use-one)** for sign-in codes, receipts, orders, newsletters and launches. Each one is a single HTML file with a plain text version beside it. There is no build step, no framework and no picture to host. [See them in the browser](https://htmlviewercat.dev/email-templates).
- **[221 emails from 37 brands](brands/README.md)**, described as facts: which emails Netflix, Airbnb, Uber, Apple, GitHub and others send, when they send them, and how they look.

Using a coding agent? Point it at [`AGENTS.md`](AGENTS.md).

## What brands send

<table><tr><td valign="top" width="170"><a href="brands/netflix.md"><img src="brands/sketches/netflix/new-device.svg" width="150" alt="Sketch: Netflix"></a><br>Netflix</td><td valign="top" width="170"><a href="brands/airbnb.md"><img src="brands/sketches/airbnb/welcome.svg" width="150" alt="Sketch: Airbnb"></a><br>Airbnb</td><td valign="top" width="170"><a href="brands/uber.md"><img src="brands/sketches/uber/trip-receipt.svg" width="150" alt="Sketch: Uber"></a><br>Uber</td><td valign="top" width="170"><a href="brands/github.md"><img src="brands/sketches/github/passkey-added.svg" width="150" alt="Sketch: GitHub"></a><br>GitHub</td><td valign="top" width="170"><a href="brands/spotify.md"><img src="brands/sketches/spotify/playlists.svg" width="150" alt="Sketch: Spotify"></a><br>Spotify</td></tr></table>

These are sketches in the brands' own colors and measures, without their logos, pictures or words. Each brand has a page and a JSON file with the trigger, the timing, the subject, the order of the parts, and the colors, type and buttons.

- [By kind of email](brands/by-type.md): 49 kinds, with who sends them and when
- [By brand](brands/README.md): [Airbnb](brands/airbnb.md), [Amazon](brands/amazon.md), [Apple](brands/apple.md), [Asana](brands/asana.md), [Booking.com](brands/booking-com.md), [Delta Air Lines](brands/delta.md), [Discord](brands/discord.md), [DoorDash](brands/doordash.md), [Dropbox](brands/dropbox.md), [Duolingo](brands/duolingo.md), [Etsy](brands/etsy.md), [Eventbrite](brands/eventbrite.md), [Figma](brands/figma.md), [GitHub](brands/github.md), [Google](brands/google.md), [Headspace](brands/headspace.md), [Instacart](brands/instacart.md), [Linear](brands/linear.md), [LinkedIn](brands/linkedin.md), [Loom](brands/loom.md), [Lyft](brands/lyft.md), [Medium](brands/medium.md), [Netflix](brands/netflix.md), [Nike](brands/nike.md), [Notion](brands/notion.md), [PayPal](brands/paypal.md), [Pinterest](brands/pinterest.md), [Shopify](brands/shopify.md), [Slack](brands/slack.md), [Spotify](brands/spotify.md), [Starbucks](brands/starbucks.md), [Strava](brands/strava.md), [Stripe](brands/stripe.md), [Substack](brands/substack.md), [Uber](brands/uber.md), [Venmo](brands/venmo.md), [Vercel](brands/vercel.md)
- [For code](brands/index.json): every email on one line

## Use one

1. Take a file from [`templates`](templates), or press **Edit in the browser** below to change it and see the result at once.
2. Replace the example words. [`templates.json`](templates.json) has the subject, the preview text and every word to replace for each template.
3. In the marketing templates, put your postal address in place of `{{company_address}}` and your email service's unsubscribe link in place of `{{unsubscribe_url}}`.
4. Send a test to yourself in the mail programs that your readers use.

[This free check](https://htmlviewercat.dev/html-email-preview) lists what Gmail, Outlook and Apple Mail drop from an email, with the line.

## Transactional (12)

<table>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/password-reset"><img src="pictures/password-reset.webp" width="260" alt="Password reset"></a><br><b>Password reset</b><br><a href="templates/password-reset.html">HTML</a> · <a href="templates/password-reset.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=password-reset">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/welcome"><img src="pictures/welcome.webp" width="260" alt="Welcome &amp; first steps"></a><br><b>Welcome &amp; first steps</b><br><a href="templates/welcome.html">HTML</a> · <a href="templates/welcome.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=welcome">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/payment-receipt"><img src="pictures/payment-receipt.webp" width="260" alt="Payment receipt"></a><br><b>Payment receipt</b><br><a href="templates/payment-receipt.html">HTML</a> · <a href="templates/payment-receipt.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=payment-receipt">Edit in the browser</a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/verify-email"><img src="pictures/verify-email.webp" width="260" alt="Email verification"></a><br><b>Email verification</b><br><a href="templates/verify-email.html">HTML</a> · <a href="templates/verify-email.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=verify-email">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/magic-link"><img src="pictures/magic-link.webp" width="260" alt="Magic sign-in link"></a><br><b>Magic sign-in link</b><br><a href="templates/magic-link.html">HTML</a> · <a href="templates/magic-link.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=magic-link">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/login-code"><img src="pictures/login-code.webp" width="260" alt="One-time login code"></a><br><b>One-time login code</b><br><a href="templates/login-code.html">HTML</a> · <a href="templates/login-code.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=login-code">Edit in the browser</a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/team-invitation"><img src="pictures/team-invitation.webp" width="260" alt="Team invitation"></a><br><b>Team invitation</b><br><a href="templates/team-invitation.html">HTML</a> · <a href="templates/team-invitation.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=team-invitation">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/order-confirmation"><img src="pictures/order-confirmation.webp" width="260" alt="Order confirmation"></a><br><b>Order confirmation</b><br><a href="templates/order-confirmation.html">HTML</a> · <a href="templates/order-confirmation.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=order-confirmation">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/invoice"><img src="pictures/invoice.webp" width="260" alt="Invoice &amp; payment request"></a><br><b>Invoice &amp; payment request</b><br><a href="templates/invoice.html">HTML</a> · <a href="templates/invoice.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=invoice">Edit in the browser</a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/failed-payment"><img src="pictures/failed-payment.webp" width="260" alt="Failed payment"></a><br><b>Failed payment</b><br><a href="templates/failed-payment.html">HTML</a> · <a href="templates/failed-payment.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=failed-payment">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/subscription-renewal"><img src="pictures/subscription-renewal.webp" width="260" alt="Subscription renewal"></a><br><b>Subscription renewal</b><br><a href="templates/subscription-renewal.html">HTML</a> · <a href="templates/subscription-renewal.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=subscription-renewal">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/shipping-notification"><img src="pictures/shipping-notification.webp" width="260" alt="Shipping notification"></a><br><b>Shipping notification</b><br><a href="templates/shipping-notification.html">HTML</a> · <a href="templates/shipping-notification.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=shipping-notification">Edit in the browser</a></td>
</tr>
</table>

## Marketing (12)

<table>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/newsletter"><img src="pictures/newsletter.webp" width="260" alt="Editorial newsletter"></a><br><b>Editorial newsletter</b><br><a href="templates/newsletter.html">HTML</a> · <a href="templates/newsletter.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=newsletter">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/product-launch"><img src="pictures/product-launch.webp" width="260" alt="Product launch"></a><br><b>Product launch</b><br><a href="templates/product-launch.html">HTML</a> · <a href="templates/product-launch.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=product-launch">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/seasonal-collection"><img src="pictures/seasonal-collection.webp" width="260" alt="Seasonal collection"></a><br><b>Seasonal collection</b><br><a href="templates/seasonal-collection.html">HTML</a> · <a href="templates/seasonal-collection.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=seasonal-collection">Edit in the browser</a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/feature-announcement"><img src="pictures/feature-announcement.webp" width="260" alt="Feature announcement"></a><br><b>Feature announcement</b><br><a href="templates/feature-announcement.html">HTML</a> · <a href="templates/feature-announcement.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=feature-announcement">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/promotional-offer"><img src="pictures/promotional-offer.webp" width="260" alt="Promotional offer"></a><br><b>Promotional offer</b><br><a href="templates/promotional-offer.html">HTML</a> · <a href="templates/promotional-offer.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=promotional-offer">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/abandoned-cart"><img src="pictures/abandoned-cart.webp" width="260" alt="Abandoned cart"></a><br><b>Abandoned cart</b><br><a href="templates/abandoned-cart.html">HTML</a> · <a href="templates/abandoned-cart.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=abandoned-cart">Edit in the browser</a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/back-in-stock"><img src="pictures/back-in-stock.webp" width="260" alt="Back in stock"></a><br><b>Back in stock</b><br><a href="templates/back-in-stock.html">HTML</a> · <a href="templates/back-in-stock.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=back-in-stock">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/win-back"><img src="pictures/win-back.webp" width="260" alt="Win-back campaign"></a><br><b>Win-back campaign</b><br><a href="templates/win-back.html">HTML</a> · <a href="templates/win-back.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=win-back">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/webinar-invitation"><img src="pictures/webinar-invitation.webp" width="260" alt="Webinar invitation"></a><br><b>Webinar invitation</b><br><a href="templates/webinar-invitation.html">HTML</a> · <a href="templates/webinar-invitation.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=webinar-invitation">Edit in the browser</a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/event-reminder"><img src="pictures/event-reminder.webp" width="260" alt="Event reminder"></a><br><b>Event reminder</b><br><a href="templates/event-reminder.html">HTML</a> · <a href="templates/event-reminder.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=event-reminder">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/customer-story"><img src="pictures/customer-story.webp" width="260" alt="Customer story"></a><br><b>Customer story</b><br><a href="templates/customer-story.html">HTML</a> · <a href="templates/customer-story.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=customer-story">Edit in the browser</a></td>
<td width="33%" valign="top"><a href="https://htmlviewercat.dev/email-templates/review-request"><img src="pictures/review-request.webp" width="260" alt="Review request"></a><br><b>Review request</b><br><a href="templates/review-request.html">HTML</a> · <a href="templates/review-request.txt">Text</a> · <a href="https://htmlviewercat.dev/#template=review-request">Edit in the browser</a></td>
</tr>
</table>

## What is tested

- **In browsers:** the layout in Chromium 151 and WebKit 26.5, at 320, 375, 600 and 900 pixels, in light and dark mode, and with long names. Last done on 10 September 2026.
- **Against the tables from [Can I email](https://www.caniemail.com):** classic Outlook on Windows draws the buttons with square corners. Nothing else that a reader sees is dropped, by the tables from 13 May 2026.
- **In the mail programs themselves:** not yet. If something looks wrong in yours, please [tell us](https://github.com/yttertind/html-email-templates/issues/new/choose), with a screenshot.

## License

[MIT](LICENSE). We are not connected to any of the brands in the catalogue. Use them in your own and your customers' work. Keep the license text that stands at the end of each HTML file.

Made by [HTML Viewer Cat](https://htmlviewercat.dev), a [free HTML viewer](https://github.com/yttertind/html-viewer-cat) that opens any page or email you paste.
