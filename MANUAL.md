# Store Owner's Manual

How to run the store day to day and change anything yourself, with no coding. Keep this page bookmarked.

**Contents:** [Quick start](#quick-start) · [Logging in](#logging-in-and-finding-your-way) · [Before you go live](#before-you-go-live-do-once) · [Handling orders](#handling-orders) · [Products](#products) · [Changing the homepage](#changing-the-homepage) · [Store info, payments and delivery](#store-info-payments-and-delivery) · [Staff and passwords](#staff-and-passwords) · [Troubleshooting](#troubleshooting) · [Updates, backups and safety](#updates-backups-and-safety)

## Quick start

Everything you need to run the store is in one place: **Store Panel** in your WordPress admin. You don't need any coding for anything in this manual.

**How a customer buys**

1. They tap **Buy Now** on a product (or add items to the cart and go to Checkout).
2. They enter only their **name and mobile number**.
3. They see a **UPI QR with the exact amount** and pay from any UPI app (GPay, PhonePe, Paytm).
4. They tap **Confirm my payment on WhatsApp**. WhatsApp opens to your number with a ready-made message (order number, items, amount, name, phone). They attach their payment screenshot and send it.
5. You check the screenshot, approve the payment in Store Panel, and ask for their delivery address in the same chat.

**Your daily routine (5 minutes)**

1. Open **Store Panel → Orders to handle**.
2. **Payments to verify:** match each WhatsApp screenshot to the money in your bank or UPI app, then click **Payment received ✓**.
3. **Ready to ship:** pack the order, enter the courier and tracking number, then click **Mark shipped**.
4. **On the way:** click **Mark delivered** when the customer has it.
5. Add new stock under **Products → Add New**.

Unpaid orders cancel themselves after 48 hours and the stock goes back on sale, so you never need to clean them up.

## Logging in and finding your way

Log in at **yourdomain.com/wp-admin** with the admin username and password you set when installing WordPress. Bookmark it on your phone too; everything works from a mobile browser.

| Menu (left side of admin) | What it's for |
| --- | --- |
| **Store Panel → Orders to handle** | Your to-do list: payments to verify, orders to ship, orders on the way, unpaid orders |
| **Store Panel → Store settings** | Store name, logo, UPI, WhatsApp, delivery charges, homepage, reviews, reels, FAQ and more |
| **Store Panel → All orders** | Every order ever placed, with search |
| **Products** | Add, edit and remove products; **Products → Categories** for categories |
| **Appearance → Customize → PlayHub Store** | Colours, white or black background, section titles |
| **Users** | Add staff accounts, change passwords |

To see your store as customers do, click **View store** at the top of Store Panel. A red number next to **Store Panel** in the menu means payments are waiting for you to verify.

## Before you go live (do once)

Tick these off in order. The yellow **Finish setting up** box at the top of Store Panel also lists anything still missing.

- [ ] **Store name and logo:** Store settings → Store info. The logo works best as a wide PNG with a transparent background (about 300 × 88 px).
- [ ] **WhatsApp number:** Store settings → Store info, with 91 in front and digits only, e.g. 919876543210. Payment confirmations arrive here.
- [ ] **UPI ID:** Store settings → Payments, e.g. yourshop@okaxis. Use a **business** UPI ID (PhonePe Business, Paytm for Business, Google Pay for Business or BharatPe); personal IDs can hit limits and show customers an "unverified" warning.
- [ ] **Delivery charges:** Store settings → Delivery, e.g. ₹49 per order and free above ₹999. Put 0 for always free.
- [ ] **Store is live:** Store settings → Store status, tick **Store is live**. Until then visitors see a "Coming soon" page.
- [ ] **Order emails:** install the free plugin **WP Mail SMTP** (Plugins → Add New) and connect your Gmail. Without it, emails from the store often never arrive.
- [ ] **Backups:** install the free plugin **UpdraftPlus** and set weekly backups to Google Drive.
- [ ] **Your real products:** add them (see [Products](#products)), then delete the demo ones: Appearance → PlayHub Setup → **Remove demo content**.
- [ ] **Policy pages:** Pages → edit Terms of Service, Refund & Return Policy, Shipping Policy and Contact Us with your own text.
- [ ] **Test order:** on your phone, buy something cheap with Buy Now, pay, send the WhatsApp message, then approve and ship it in Store Panel. Cancel it afterwards.

## Handling orders

Approve a payment only after the money shows in your bank or UPI app; that one check protects the store.

```mermaid
flowchart LR
    A["Awaiting payment<br/><small>customer pays by UPI QR</small>"] --> B["Payments to verify<br/><small>WhatsApp proof received</small>"]
    B --> C{"Money in<br/>your bank?"}
    C -- "yes: Payment received ✓" --> D["Ready to ship<br/><small>get address, then pack</small>"]
    C -- "no: Not received, customer resends" --> A
    A -- "no payment in 48 hours" --> X["Cancelled<br/><small>stock back on sale</small>"]
    D -- "Mark shipped" --> E["On the way<br/><small>courier + tracking added</small>"]
    E -- "Mark delivered" --> F["Delivered"]
```

Every order moves through these stages in **Store Panel → Orders to handle**, one click at a time.

1. **Payments to verify.** The order shows a green "Confirmed on WhatsApp" label (or a transaction ID). Open the customer's WhatsApp message, check the screenshot, and confirm the same amount reached your bank or UPI app.
   - Money received: click **Payment received ✓**. The order moves to Ready to ship.
   - Not received: click **Not received**, optionally type a message, then **Ask customer to resubmit**. The order goes back to Awaiting payment.
2. **Get the address.** Buy Now and checkout orders only have a name and phone. Ask for the full address and PIN code in the WhatsApp chat. Then click the order number, click the pencil icon next to **Shipping**, enter the address and click **Update**.
3. **Ready to ship.** Pack the order and book the courier. Type the courier name and tracking/AWB number (tracking link optional), then click **Mark shipped**. The customer sees the tracking on their order page.
4. **On the way.** Once it arrives, click **Mark delivered**.

**Awaiting payment.** Orders placed but not paid yet. If a customer paid but forgot the WhatsApp button, check your bank and click **Mark paid**. Click **Cancel** to cancel one; its stock goes back on sale. Unpaid orders cancel themselves after 48 hours.

**Refunds.** Send the money back from your UPI app. Then open the order (All orders → order number), set Status to **Refunded** and click **Update**.

**Find any order.** Store Panel → All orders, then search by order number, name or phone.

## Products

**Add a product:** Products → Add New, fill in the fields below, then click **Publish**.

| Field (where on the page) | What to enter | What it does on the store |
| --- | --- | --- |
| Title (top) | e.g. Spider-Man 2 - PS5 (Pre-owned) | Product name everywhere |
| Product short description (below the main box) | 1–3 lines: condition, what's included | Shown next to the price |
| Product image (right side) | A clear photo, square or portrait | Main photo on cards and product page |
| Product gallery (right side) | Extra photos | Swipeable photos on the product page |
| Regular price (Product data → General) | The MRP, e.g. 4999 | Shown crossed out |
| Sale price (Product data → General) | Your selling price, e.g. 2699 | The big price + "Save X%" |
| Stock quantity (Product data → Inventory) | Tick Manage stock, enter how many, e.g. 1 | Shows SOLD OUT at 0 and stops orders |
| Product categories (right side) | Games, Consoles, Accessories, PC Components | Category pages, tiles and homepage rows |
| Product tags (right side) | **pre-owned** for used items | Gold PRE OWNED badge; otherwise NEW |

**Special cases**

- **Pre-order games:** also tick the **Pre-Order** category. They get a blue PRE-ORDER badge and appear in the Pre-Order row.
- **Top picks row:** in Products → All Products, click the ☆ star next to a product to make it Featured.
- **No discount:** leave Sale price empty; only one price shows.
- **Sold out:** set stock to 0 (keeps the page) or move the product to Trash (removes it).
- **Edit or delete:** Products → All Products, hover a product, then **Edit** or **Trash**.
- **Category photos and names:** Products → Categories. The homepage tiles have their own photos in Store settings (see [Changing the homepage](#changing-the-homepage)).

## Changing the homepage

All homepage edits are in **Store Panel → Store settings**. Use the tabs at the top to jump to a part, change it, then press **Save settings** at the bottom. Open your store in another tab and refresh to see the result.

The homepage runs top to bottom in this order: banners → category tiles → Google reviews → first category's products → Top picks → second category's products → reels → extra product rows → We assure → FAQ → about text → footer.

| I want to change… | Store settings tab | How |
| --- | --- | --- |
| Logo in the centre or on the left | Homepage | Logo position |
| Big banners at the top (up to 3) | Homepage → Banners | Upload a 1920 × 520 image, or leave it empty and type a heading for a text banner |
| Which category's products show first and second | Homepage → Product rows | Pick a category for each row; blank title = category name |
| Hide or show rows (On sale, Pre-orders, PC hardware…) | Homepage → Product rows | Tick or untick |
| Category tiles: photo, name, which category opens | Categories | Up to 8 tiles; empty name hides a tile; photo around 800 px wide, square or 4:3 |
| Google reviews | Google reviews | See below |
| Reels | Reels | See below |
| The four "We assure" boxes | We assure | Title + small text for each box |
| Badges under Add to cart (Free shipping, Easy return…) | Product page | Edit the 4 texts; empty hides one |
| FAQ questions and answers | FAQ | Up to 8; empty question removes it |
| Footer text, about text, social links | Store info | Footer tagline, slogan, about text, Instagram/YouTube/Facebook/X |
| Colours, white or black background, section titles | Appearance → Customize → PlayHub Store | Not in Store settings |

**Google reviews.** Enter your rating (e.g. 4.9), the number of reviews and your Google reviews link. Then either:

- copy your real reviews from your Google Business profile into the list, one per line, as `Name | 5 | review text | date`; or
- install the free plugin **Widgets for Google Reviews** (Plugins → Add New), connect your business, and paste its shortcode into the shortcode box. That shows your live Google reviews and updates itself.

Only use genuine reviews from your Google profile.

**Reels.** Paste Instagram reel links, one per line (e.g. `https://www.instagram.com/reel/ABC123/`), or click **Upload / choose a video** to add your own clips. Uploaded videos play automatically with the sound off; customers tap to hear them. Keep each video under about 10 MB.

The reviews and reels sections stay hidden from customers until you add something. While empty, only you (when logged in) see a dashed note marking where they go.

## Store info, payments and delivery

All in **Store Panel → Store settings**. Press **Save settings** after any change.

**Store info tab**

| Field | Example | Where it shows |
| --- | --- | --- |
| Store name | GameZone | Header (if no logo), browser tab, WhatsApp message |
| Tagline | Buy games at the best price | Google results, browser tab |
| Logo | your PNG | Header and footer |
| Support email, phone, city | support@yourshop.in | Footer "Contact us" |
| WhatsApp number | 919876543210 | Green chat button + where payment confirmations go |

**Payments tab**

| Setting | What it does |
| --- | --- |
| Accept UPI | Turns the UPI QR payment on or off |
| Your UPI ID | Generates a QR with the exact order amount and order number already filled in |
| Name shown in the UPI app | The payee name customers see before paying |
| Your QR image + "Show my QR image" | Shows your printed shop QR instead; customers then type the amount themselves |
| Require a payment screenshot | Customers who use the transaction-ID option must also upload a screenshot |
| Auto-cancel after (hours) | Unpaid orders cancel after this many hours (default 48; 0 = never) |
| Buy Now popup | Buy Now asks only name + phone, then shows the QR |
| Cart checkout: only name + mobile number | Checkout skips address, PIN and email. Untick to bring the full address form back |
| WhatsApp message customers send you | The ready-made text. Placeholders: `{store}` `{order}` `{items}` `{amount}` `{name}` `{phone}` `{address}` |
| Also allow Cash on Delivery | Adds COD as an option on the full checkout |

**Delivery tab**

- **Delivery charge per order:** e.g. 49. Put 0 to make delivery always free.
- **Free delivery on orders above:** e.g. 999. Put 0 if there's no free-delivery limit.

The charge is added automatically on both Buy Now and cart orders.

## Staff and passwords

Give each helper their own login with the **Shop Manager** role, never your admin password.

1. **Users → Add New**.
2. Enter their username and email, and set a strong password.
3. Set **Role** to **Shop Manager**, then click **Add New User**.

Shop Managers log straight into Store Panel. They can verify payments, ship orders, edit products and change Store settings, but can't install plugins, change the theme or manage users. To remove someone, go to **Users**, hover their name and click **Delete**.

**Change your own password:** Users → Profile → **Set New Password** at the bottom. **Forgot it?** Click **Lost your password?** on the login page; the reset link goes to your admin email (this needs WP Mail SMTP set up).

## Troubleshooting

Check this table before asking for help; most problems are one setting.

| Problem | Fix |
| --- | --- |
| Visitors see "Coming soon" | Store settings → Store status → tick **Store is live** → Save |
| No QR or UPI option for customers | Store settings → Payments: tick **Accept UPI** and fill in your UPI ID (or upload a QR image) |
| No "Confirm on WhatsApp" button | Store settings → Store info: fill in the WhatsApp number with 91 in front |
| Customer says the WhatsApp message didn't open | Ask them to message you directly with the order number; it's on their order page |
| Customer paid but the order still shows "Awaiting payment" | They didn't tap the WhatsApp button. Check your bank; if the money arrived, click **Mark paid** under Awaiting payment |
| Money not in your account but a screenshot was sent | Click **Not received** and add a message. The customer is asked to send it again |
| Two orders show the same transaction ID (⚠ warning) | Likely a reused screenshot. Check your bank for two separate payments before approving both |
| Order emails don't arrive | Install **WP Mail SMTP** and connect your Gmail (see [Before you go live](#before-you-go-live-do-once)) |
| A product shows SOLD OUT | Its stock is 0. Products → Edit → Inventory → raise Stock quantity |
| Prices show without the crossed-out MRP | Fill in both Regular price (MRP) and a lower Sale price |
| Homepage change doesn't show | Did you press **Save settings**? Then refresh the store page; on a phone, close and reopen the tab |
| Category tile goes to the wrong place | Store settings → Categories: check **Opens category** for that tile |
| Pages show "Not found" | Settings → Permalinks → choose **Post name** → Save |
| Site is very slow | Free hosting is the usual cause. Compress photos before uploading (under 300 KB each), or move to paid hosting |
| Something broke after installing a plugin | Plugins → deactivate the plugin you just added |

## Updates, backups and safety

**Updating the store's theme or plugin.** New versions come as two files in this repo: `playhub.zip` (theme) and `playhub-store.zip` (plugin).

1. Download the new zip.
2. Theme: Appearance → Themes → Add New → Upload Theme. Plugin: Plugins → Add New → Upload Plugin.
3. Choose the file, click **Install Now**, then **Replace current with uploaded**.

Your products, orders and settings are kept.

**WordPress and WooCommerce updates.** When Dashboard → Updates shows updates, take a backup first (UpdraftPlus → **Backup Now**), then update.

**Safety rules**

- Never share your admin password; give staff their own Shop Manager login.
- Only install plugins from Plugins → Add New with many active installs and good ratings.
- Never approve an order until you see the money in your bank or UPI app; a screenshot alone can be faked.
- Keep weekly backups switched on (UpdraftPlus to Google Drive).

**Still stuck?** Note what you clicked, what you expected and what happened, plus a screenshot, before asking for help. Most answers are in [Troubleshooting](#troubleshooting) above.
