# Wapas

**Return your cash-on-delivery parcel and get your money in your Paytm wallet before the rider leaves.**

Team **Bitbytecoders** · Paytm Build for India AI Hackathon, Bengaluru (Dec 19–20, 2026) · Theme: Wallet

## The problem
About 59% of Indian e-commerce orders are cash on delivery. When a COD buyer returns an item, the brand has no card or UPI account to refund, and it waits for the warehouse to inspect the item before paying. The refund takes 5 to 7 days.

## The idea
At the doorstep, the rider photographs the returned item (front, back, brand tag, MRP tag, return-bag seal). A vision-language model checks it against the order's catalogue images, and a risk model picks one of three outcomes:

- full refund now
- part refund now, rest after the hub check
- hold for the warehouse

The refund is paid from the brand's pending settlement into the customer's Paytm wallet. During the pilot it goes to their UPI ID until the wallet route is live.

**If the AI is removed,** no brand can refund before the warehouse check, so the refund goes back to taking 5 to 7 days.

## Fraud guards
- The camera opens only after the customer gives the return OTP.
- Live camera only, with time and GPS checks, plus image hashing to catch reused photos.
- A numbered seal bag is scanned at the hub. If the item is missing or swapped, the refund is clawed back from the courier.

## Planned stack
| Part | Tech |
|---|---|
| Rider and customer app | SwiftUI (iOS), live camera capture with blur check |
| Backend | FastAPI + Postgres, double-entry ledger (sandbox), risk rules, hub scan and clawback |
| AI | Vision-language model with JSON verdicts, image hash and screen-photo checks, test set of labelled return photos |
| Brand dashboard | Next.js |

## Repo layout (planned)
```
ios/        SwiftUI rider + customer app
backend/    FastAPI service, ledger, risk engine
ai/         prompts, verdict schema, eval set and scripts
dashboard/  brand dashboard
docs/       pitch, demo script
```

## Status
Stage 1 pitch for screening. The prototype is being built for the Dec 19–20 event. All money flows are sandbox only.
