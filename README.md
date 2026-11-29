# PlayHub — gaming store demo (WordPress + WooCommerce)

**Try it live (no login, runs in your browser):**
https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/Arpit-7175/naman/main/blueprint.json

The first launch takes about a minute. Each visitor gets their own private copy that resets when the tab is closed.

## What to try
1. Open any product and press **Buy Now**. Enter a name and a 10-digit mobile number.
2. You'll see a UPI QR with the exact amount and a **Confirm my payment on WhatsApp** button. It opens WhatsApp with a ready-made message (order number, items, amount); the customer attaches their payment screenshot and sends it.
3. Open `/wp-admin` → **Store Panel**. The order shows **Confirmed on WhatsApp**. Click **Payment received ✓**, then add a courier and tracking number and click **Mark shipped**.

Demo UPI ID `demostore@okaxis` is not a real account, so don't pay to it.

## Files
- `playhub.zip` — the theme
- `playhub-store.zip` — the Store Kit plugin (UPI QR payments with manual verification, order tracking, Buy Now, Store Panel)
- `blueprint.json` — WordPress Playground setup used by the demo link
