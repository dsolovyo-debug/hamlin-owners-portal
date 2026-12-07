# The Elizabeth Condominium — Owners Portal

Private portal for owners at 31 Hamlin Lane, Needham, MA.

**Open it:** https://dsolovyo-debug.github.io/hamlin-owners-portal/ (password needed — ask a Trustee or management).

What's inside:

- **Finances** — ten years of operating spend by category, revenue, cash and reserves, and the FY2027 budget proposal
- **Electricity** — monthly kWh on the two common Eversource meters, and annual cost
- **Water & sewer** — quarterly usage and cost from the Town of Needham's public bill records
- **Documents** — clean, searchable transcriptions of the Master Deed, Declaration of Trust & By-Laws, Rules & Regulations and amendments
- **Projects & News**, and **Building** facts
- **Building plans** (`plans.html`) — the building's 1967 construction drawings, redrawn as clean, zoomable sheets (shown to owners once they have been checked)

## How it's protected

The whole site is encrypted (AES-256, [StatiCrypt](https://github.com/robinmoisson/staticrypt)). This repository only holds the encrypted pages (`index.html` and `plans.html`); the source data and build scripts are kept privately with the Board. The page decrypts in the browser after the password is entered.
