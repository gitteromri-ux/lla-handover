# LLA checkout fix, staged 11 Dec 2026 (NOT RELEASED)

Base: Longevity-Academy/Longevity-Academy.github.io `main` at de35402 (the live site).
Target branch: `fix/20261211-checkout-returning-buyers`. Nothing here is live. Release only on Omri's word.

Apply:

    git checkout -b fix/20261211-checkout-returning-buyers de35402
    git am checkout-fix-20261211.patch

Files changed: checkout.html, nov/eteacher-ecomm.js, index.html (90 lines added, 7 changed).
Not changed: any tracking file, price, the order payload, the Airwallex options, the CRM payment report.

What it does:
1. A buyer who comes back in the same tab after the order timed out gets a new order and a card form (was: same dead order for the life of the tab).
2. Timed-out order on the payment page shows "Reserve my seat again" with details saved (was: "contact advisor").
3. The payment-details read has a 15 s limit per attempt and a "Try again" button (was: no time limit).
4. A completed payment is remembered on the device for 24 h: reload or reopen shows the confirmation.
5. Includes three fixes that were built on branches and never released: paid-order reply match (eae8b66), bank-verification wording (0a8396b), month tab selects a date (b6b56d1).

Tested locally only, with the order service and the card form mocked (see local-test-results.json, live version vs this branch). Not tested against eTeacher production or with a real card.
