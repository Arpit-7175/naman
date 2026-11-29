# PlayHub — gaming store demo (WordPress + WooCommerce)

**Try it live (no login, runs in your browser):**
https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/Arpit-7175/naman/main/blueprint.json

The first launch takes about a minute. Each visitor gets their own private copy that resets when the tab is closed.

## What to try
1. Open any product and press **Buy Now**. Place the order with any made-up name and address.
2. You'll see a UPI QR with the exact amount. Enter any 12-digit number (e.g. `412345678901`) as the transaction ID.
3. Open `/wp-admin` → **Store Panel**. Click **Payment received ✓**, then add a courier and tracking number and click **Mark shipped**.
4. Go back to the order page and you'll see the tracker on **Shipped**.

Demo UPI ID `demostore@okaxis` is not a real account, so don't pay to it.

## Files
- `playhub.zip` — the theme
- `playhub-store.zip` — the Store Kit plugin (UPI QR payments with manual verification, order tracking, Buy Now, Store Panel)
- `blueprint.json` — WordPress Playground setup used by the demo link
