# LE Digest

![LE Digest administration: subscriber totals and the delivery table of the last weekly digests with topic, time, status and recipients (lab copy, invented data)](assets/le-digest-delivery-status.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs on logicencoder.com and sends its weekly digests.

LE Digest is the newsletter plugin of logicencoder.com. Readers choose a topic on the page of a tool or an article, confirm it by email, and on Mondays get a digest made from that tool's own data: new exploited vulnerabilities, the week's rocket launches, military aircraft seen, air quality and electricity prices. The plugin also delivers downloads through personal links, keeps the subscriber list and records every digest it sent.

## Tech stack

| Layer | Technologies |
|---|---|
| Core stack | PHP; WordPress; Python; SQLite |

## Subscribe to a relevant topic

Readers subscribe with their email address from a form on a tool or article page. The form is protected by a hidden honeypot field and a limit of five sign-ups per hour per IP address, requires consent, and uses double opt-in: the subscription stays pending until the reader clicks the confirmation link in the first email. Seven topics exist: five data tools (CVE Watch, Launch Tracker, Military Flights, Air Quality Slovakia and Electricity Prices), the satellite-TV tools and the WSL guides, and a sign-up inherits the topic of the page or download that prompted it.

![LE Digest sign-up form inside an article: headline, short offer, email field, button and consent box (lab copy, invented data)](assets/le-digest-sign-up-form.png)

## Offer a useful download

A download offer (a lead magnet) is placed with the `[le_magnet]` shortcode. After confirming, the reader receives a mail with a personal link; the files live in a protected folder and are served only through the plugin, so they cannot be fetched by guessing a URL. Existing subscribers who request another download get it immediately without confirming again. Some packs are rebuilt automatically from the site's own data and uploaded to the plugin.

## Turn observations into readable reports

A weekly digest is sent on Mondays for each of the five data topics. Its content comes from the topic's own data history: new exploited vulnerabilities and the highest severity scores, the week's launches and the next ones, unique aircraft per category, the worst air-quality readings, and electricity prices. Mails use a branded HTML layout with a plain-text alternative, and a report is not sent if its data could not be read completely.

## Manage the subscriber relationship

Every mail carries an unsubscribe link and a subscriber moves from pending to active to unsubscribed. The administration page lists topics with their active subscribers and downloads, the downloads with slug, title, file and size, and the subscribers with email, topics, status and the dates of sign-up and confirmation, with a CSV export.

![LE Digest topics with active subscribers, downloads with file and size, and the subscriber list with hidden addresses (lab copy, invented data)](assets/le-digest-topics-downloads-subscribers.png)

## Maintain the publishing routine

A delivery ledger lists the most recent digests with topic, creation time, status and number of recipients, so the operator can see whether a weekly send went out. A known failure is tried again after five minutes, up to three attempts. When it is unclear whether a mail left, it is held for review and never sent twice by itself. Each report links back to the tool it describes.

---

Private code: [le-digest-plugin](https://github.com/logicencoder/le-digest-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
