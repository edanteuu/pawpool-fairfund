# PawPool FairFund 🐾

**Your RM30/month doesn't go to the cutest cat.** PawPool FairFund splits a donor or
sponsor budget across the overlooked animals where each ringgit funds the most
shelter-days — and proves it against cute-first giving on 14,993 real listings.

Built for **PetFinder.my — AI Fur Good** (Kaggle, US$50,000). Solo, $0 capital,
no face on camera, demo checkout simulated and labelled.

## Live demo
Static single-file app (`index.html`): budget slider → fair basket of 3–10 animals,
fresh-animal scoring for judges, backtest chart, Reel-to-Fund basket card (PNG),
transparent demo ledger, EN/Bahasa Melayu toggle. All ML inference runs in-browser.

## How it works
1. **Need model** — logistic regression P(wait>30d) / P(wait>100d), grouped-by-RescuerID
   CV (anti-leakage): AUC 0.651 / **0.707**, vs age-only 0.604 / 0.636.
2. **Care-cost table** — itemised RM assumptions (food RM120/mo, vaccination RM60,
   deworming RM25, sterilisation RM150, minor health RM120, serious RM350,
   senior RM80, first photo RM15). Auditable, localisable by shelters.
3. **FairFund allocator** — rank by `2·P(wait>100d) + P(wait>30d) + care/500`,
   cap per rescuer, split ∝ care need capped per pet.
4. **Backtest** (RM30,000 pool → 500 animals, 14,993 listings): share of pool reaching
   animals that actually waited >100 days — **FairFund 58.7%** vs cute-first 9.0%,
   random 23.8%, first-come 26.1%. Rescuer coverage 455 vs 257. No-photo animals
   picked: 225 vs 0. Allocation backtest only — not a causal claim.
5. **Reel-to-Fund + matching** — shareable basket card; verified shares unlock
   sponsor matching pool (1 action/pet/day, rate limit, anomaly checks).
6. **Money path (production)** — DuitNow QR/FPX → PetFinder.my escrow → shelter/rescuer
   payout against vet receipt + listing ID; ledger pledged → verified → paid.

## Cost
Static hosting + in-browser inference = **$0.00 per 1,000 active users/month**.
At 1,000 MAU, 8% converting at RM30 → RM2,400/mo raised, ~RM24 payment fees.

## Notebook
Public Kaggle notebook (end-to-end, reproducible):
https://www.kaggle.com/code/bossasdav1/pawpool-fairfund-fair-allocation

## Honesty notes
- Demo animals in the app are synthetic and labelled; no live PetFinder.my site is
  scraped or queried; competition data is not redistributed here.
- Historical starter data; recalibrate before production. Field pilot needed for
  causal impact.

## License
Apache-2.0 (code). Documentation CC BY 4.0.
