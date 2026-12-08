# The Manor Tattoo SLC — Artist Hub (staging)

One-page static demo of the shop's back-end hub, signed in with invented
sample data only (no real logins or client info):

- **Artist view:** Dashboard, Calendar (Day/Week/Month, release baked into
  each appointment, chat inside the booking), Requests & Bids, Messages,
  Payment Form, Touch-Ups, My Page, My Earnings.
- **Payment Form** is the real connected form (ported from the payment-form
  build), running in TEST mode: submissions file to a TEST copy of the
  payroll sheet and emails go to the office only. TEST labeling stays on
  the page until the live cutover.
- **Office view:** Messages, Calendar (all artists, filterable), Requests,
  Releases, Payroll, Content.

- **Staging host:** GitHub Pages (this repo, `main` branch, root).
- **Later:** `render.yaml` in this repo deploys the same files to Render as a
  static site when the unified system moves there. The live hub will use the
  shop's existing office/artist login; this staging copy's sign-in is a demo
  doorway only.
