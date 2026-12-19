# MAT Newsroom

Newsletter drafting + archive for Michigan Algorithmic Traders.
Overleaf-style split editor (markdown left, live email preview right), Brevo-ready HTML export,
sent/not-sent tracker, password gate. Zero dependencies, single file.

**Live:** https://zyrxun.github.io/mat-newsroom/

## Using it with Brevo
1. Draft/edit the newsletter (preview shows the branded email with a sample first name).
2. Click **Copy Brevo HTML** (or Download).
3. In Brevo: Campaigns → Create an email → paste into the HTML editor → send to "MAT Applicants".
   `{{ contact.FIRSTNAME }}` is preserved so Brevo personalizes the greeting per contact.
4. Flip the newsletter's chip to **SENT** so the archive stays truthful.

## Storage & auth (DB-ready seams)
- Data lives behind the `Store` object (localStorage today) — swap it for a DB-backed adapter without touching the UI.
- The password gate sits behind `Auth` (`CONFIG.gatePassword`, placeholder `mat-officers`) — client-side only until DB-backed sessions land.
- Self-test: open `?selftest=1` (runs 18 assertions on the markdown renderer, template, issue numbering, and store).
