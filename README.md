# Gaming Store for WordPress — setup & owner guide

A complete online store for new and pre-owned games, consoles, accessories and PC parts, built on WordPress + WooCommerce.

> 📖 **Already set up? Read the [Store Owner's Manual](MANUAL.md)** — daily order handling, adding products, changing the homepage, settings and troubleshooting.

**Try the demo first (no login, runs in your browser):**
https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/Arpit-7175/naman/main/blueprint.json
The first launch takes about a minute. It's a private copy that resets when you close the tab.

## What's in this repo

| File | What it is |
|---|---|
| `playhub.zip` | The theme: the store's look (white design, homepage, product pages, footer) |
| `playhub-store.zip` | The Store Kit plugin: UPI QR payments, WhatsApp payment confirmation, order tracking, Store Panel |
| `blueprint.json` | Only used by the demo link above |

## How customers buy

1. They tap **Buy Now** on a product and enter their **name + mobile number**.
2. They see a **UPI QR with the exact amount** (and your UPI ID) and pay from any UPI app.
3. They tap **Confirm my payment on WhatsApp**. WhatsApp opens to your number with a ready-made message (order number, item, amount, name, phone). They attach their payment screenshot and send it.
4. You check the screenshot, ask for their delivery address in the same chat, and approve the payment in **Store Panel**.

Customers can also add several items to the cart. The **Checkout page asks only for name + mobile number** too, then shows the same QR and WhatsApp button. Address, PIN code and email are not asked; you collect the address on WhatsApp. (To bring back the full address form: Store Panel → Store settings → Payments → untick "Cart checkout: ask only name + mobile number".) Unpaid orders cancel automatically after 48 hours and the stock goes back on sale.

---

## Part 1 — Put the store online (one time, about 30 minutes plus domain wait)

You need **hosting** (a server that runs WordPress) and your **domain**. GitHub only stores these files; it can't run the website.

### 1. Hosting
- **Free:** [InfinityFree](https://www.infinityfree.com) works for a start but is slow.
- **Recommended for real orders:** a cheap paid WordPress plan, e.g. Hostinger.

Create the hosting account **with your own email**.

### 2. Connect your domain
- In the hosting panel, add your domain to the hosting account. On InfinityFree: hosting account → **Domains → Add Domain → Custom Domain**.
- In your domain registrar (where you bought the domain), set the **nameservers** to the ones your host gives you. For InfinityFree these are `ns1.infinityfree.com` and `ns2.infinityfree.com`.
- It can take a few hours (sometimes a day or two) before the domain starts working.
- Turn on the free **SSL** certificate in the hosting panel so the site opens with `https://`.

### 3. Install WordPress
- Hosting control panel → **Softaculous** (or "WordPress installer") → **Install**.
- Pick your domain, and set **your own admin username, a strong password and your email**. Keep these safe.

### 4. Install the store
Log in at `https://yourdomain.com/wp-admin`, then:
1. **Plugins → Add New** → search **WooCommerce** → **Install → Activate**. You can skip its setup wizard.
2. Download `playhub.zip` from this repo (click the file → **Download**). **Appearance → Themes → Add New → Upload Theme** → choose it → **Install → Activate**.
3. Download `playhub-store.zip`. **Plugins → Add New → Upload Plugin** → choose it → **Install → Activate**.
4. **Settings → Permalinks** → choose **Post name** → **Save**.
5. **Appearance → PlayHub Setup** → **Run setup**. This creates the categories (Games, Consoles, Accessories, PC Components, Pre-Order), the Sell / Track order / policy pages, ₹ INR pricing and some demo products so you can see how things look.

### 5. Make it yours — Store Panel → Store settings
- **Store info:** store name, logo, support email, phone, city, **WhatsApp number** (with 91, e.g. `919876543210`). Payment confirmations arrive on this number.
- **Payments:** your **UPI ID** (e.g. `yourshop@okaxis`) and the name shown in UPI apps. Or upload your own **QR image** and tick "Show my QR image". You can also edit the WhatsApp message here, and turn Cash on Delivery on or off.
- **Delivery:** charge per order (e.g. ₹49) and free delivery above (e.g. ₹999).
- **Store status:** tick **Store is live**.
- **Homepage:** banners, category photos, Google reviews, reels, FAQ — see "Making changes yourself" below.
- Press **Save settings**. The checklist at the top of **Store Panel** shows anything still missing.

Use a **business UPI ID** (PhonePe Business, Paytm for Business, Google Pay for Business, BharatPe). Personal UPI IDs can hit limits and show "unverified" warnings to customers.

### 6. Before going live
- **Emails:** install the free **WP Mail SMTP** plugin and connect your Gmail. Without it, order emails often never arrive. Free hosts usually block normal email sending.
- **Backups:** install **UpdraftPlus** (free) and schedule weekly backups.
- Add your real products (below), then delete the demo ones: **Appearance → PlayHub Setup → Remove demo content**.
- Place a small test order yourself from your phone, from Buy Now through WhatsApp to approval.

---

## Part 2 — Running the store day to day

### Add a product
**Products → Add New:**
- Name (e.g. `Spider-Man 2 - PS5 (Pre-owned)`), photo (**Product image** on the right), short description.
- **Regular price** = MRP. **Sale price** = your price. The site shows the MRP crossed out and "Save X%".
- **Inventory → Stock quantity** (e.g. 1 for a single pre-owned disc).
- **Categories:** Games / Consoles / Accessories / PC Components. Add **Pre-Order** for upcoming games.
- **Tags:** add `pre-owned` for used items. This shows the gold PRE OWNED badge; everything else shows NEW.
- Star a product in **Products → All Products** to put it in the homepage "Top Picks" row.

### When an order comes in — Store Panel → Orders to handle
1. **Payments to verify:** the order shows **Confirmed on WhatsApp** (or a transaction ID). Check the screenshot in WhatsApp and that the money reached your account, then click **Payment received ✓**. If it didn't arrive, click **Not received**.
2. **Get the address** in the WhatsApp chat (Buy Now orders only ask for name + phone). Click the order number and add the shipping address.
3. **Ready to ship:** enter the courier and tracking number, then click **Mark shipped**. The customer can see tracking on their order page.
4. **On the way:** click **Mark delivered** when it arrives.

### Staff
**Users → Add New**, role **Shop Manager**. Staff log straight into Store Panel and can handle orders and products, but can't change plugins, themes or users.

### Making changes yourself (no coding)
Almost everything is in **Store Panel → Store settings** (left menu in WordPress admin). Change what you want, then press **Save settings** at the bottom.

| What you want to change | Where |
|---|---|
| Store name, logo, phone, email, WhatsApp number, footer text | Store settings → **Store info** |
| UPI ID, payee name, QR image, WhatsApp message text, Cash on Delivery | Store settings → **Payments** |
| Delivery charge / free delivery above | Store settings → **Delivery** |
| Logo centre or left, homepage banners | Store settings → **Homepage** |
| Which category shows first / second on the homepage, show or hide product rows | Store settings → **Homepage → Product rows** |
| Category tiles: photo, name, which category they open (up to 8) | Store settings → **Categories** |
| Google reviews: rating, count, reviews, link | Store settings → **Google reviews** |
| Reels: paste Instagram reel links or upload videos | Store settings → **Reels** |
| "We assure" boxes (24 hour delivery, best price…) | Store settings → **We assure** |
| Badges under Add to cart on product pages (Free shipping, Easy return…) | Store settings → **Product page** |
| FAQ questions and answers (up to 8) | Store settings → **FAQ** |
| Colours, white/black background, section titles | Appearance → **Customize → PlayHub Store** |
| Products, prices, photos, stock | **Products** |
| Side menu links | Appearance → **Menus** (create a menu and assign it to "Side drawer menu") |

**Google reviews:** either copy your real reviews from your Google Business profile into the list (one per line: `Name | 5 | review text | date`), or install the free plugin **Widgets for Google Reviews** (Plugins → Add New), connect your business, and paste its shortcode into the shortcode box. The shortcode then shows your live Google reviews automatically.

**Reels:** paste Instagram reel links (e.g. `https://www.instagram.com/reel/ABC123/`), one per line. Or click **Upload / choose a video** to add your own short videos; they play automatically on the page. Keep videos small (under ~10 MB) on free hosting.

**Category photos:** use square or 4:3 photos, around 800 px wide.

The reviews and reels sections stay hidden from customers until you add something. While empty, only you (logged in) see a note showing where to add them.

---

## Updating later
When a new version of `playhub.zip` or `playhub-store.zip` is available, upload it the same way (Upload Theme / Upload Plugin) and choose **Replace current with uploaded**. Your products, orders and settings are kept.
