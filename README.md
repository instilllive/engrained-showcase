# Engrained Ticketing Co.

Fair-price ticketing for small and mid-size live shows. Live site (test mode): [engrainedtickets.com](https://engrainedtickets.com).

This repo is a public showcase only. It has no source code. The app repositories stay private. I'm happy to grant read access on request: email [hello@engrainedtickets.com](mailto:hello@engrainedtickets.com).

Built by Mark Flores ([Instill.Live](https://github.com/instilllive)) in Virginia.

## What it does

Live-event ticketing often shows a low price, then adds fees at checkout, and lets tickets resell above face value. Engrained is built the other way around:

- **One all-in price.** The first price a fan sees includes our fee. The card charge and any city admissions tax each get their own line. Our fee is the smaller of 5.75% + 20¢ or 3.6% + $1.25 per ticket.
- **Capped resale.** The organizer picks a resale cap between 100% and 200% of face (default 110%). The cap counts fees, so a buyer never pays more than it. The artist earns a royalty on every resale.
- **A door pass that can't be copied.** The door code rotates every 20 seconds, so a screenshot stops working.
- **Fan-friendly extras.** Free transfer to a friend, a souvenir after check-in, and an optional collectible badge that can be saved to a wallet. Nobody needs a wallet to buy a ticket.
- **Hosts are paid directly.** Hosts sign up through Stripe Connect. Each sale lands in the host's own Stripe account, and Engrained only collects its service fee, so it never holds fans' money.

It runs in **test mode** today (Stripe test keys only, no real charges and no real tickets) behind an invite gate while launch checks finish.

## Screenshots

Demo show pages and checkout. Nothing here is a live charge, a real attendee, or a working door pass.

**Home (desktop and phone)**

![Engrained home page on desktop, with the all-in price, capped resale, and rotating door-code promises](screenshots/home-desktop.png)

![Engrained home page on a phone](screenshots/home-phone.png)

**A demo event, with the all-in price broken out**

![Demo event page for VIP Night, showing General Admission at $47.79 all-in, a 110% resale cap, and a ticket / fee / total breakdown](screenshots/event-desktop.png)

**Checkout: card, bank, one crypto option, and a free demo ticket**

![Demo checkout with Card / Apple Pay / Google Pay, bank, a folded Pay with crypto option, and a Demo ticket selected for $0.00](screenshots/checkout-demo.png)

![The same checkout with Pay with crypto expanded, showing DOGE, BTC, ETH, SOL, USDC and a $26.64 total on a $25 ticket](screenshots/checkout-crypto.png)

**Organize: host sales and royalties (example figures)**

![Organize page preview with example ticket sales, resale royalties, and a sign-in prompt](screenshots/organize-desktop.png)

## How it's built

- Full-stack web app: React front end, serverless API on Netlify.
- Payments: Stripe Checkout (card, Apple Pay, Google Pay, ACH) and crypto as a single checkout option. Hosts connect with Stripe Connect so charges go to their account.
- Tests: 941 automated tests, plus rule-breaking fuzz tests for core promises (for example, single check-in, resale under the cap, and money out never above money in). The product also had a red-team pass.
- Short how-it-works videos for each of the six roles live on the site under "How it works."

## Code access

The source repositories are private. If you're a reviewer, collaborator, or just curious and want read access, email [hello@engrainedtickets.com](mailto:hello@engrainedtickets.com).

## Links

- Site: [engrainedtickets.com](https://engrainedtickets.com)
- Profile: [github.com/instilllive](https://github.com/instilllive)
- X: [x.com/Dxter113](https://x.com/Dxter113)
