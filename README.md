# Nail Dip Catalog

A free, single-page web app for keeping track of your nail dip colors, liquids, and tools. Log what you own, save a wishlist, rate colors, and compare shades side by side. It runs entirely in your browser, so there is nothing to install and no account to make.

**Live site:** `https://YOUR-USERNAME.github.io/YOUR-REPO/` (replace with your own link once Pages is turned on)

## Features

### Colors
- Photo, name, brand, color number, and a color picker for each color
- Color family (picked automatically from the color if you leave it blank)
- Texture (glossy, matte, shimmer, glitter, chrome) and type (dip powder, acrylic, builder gel, gel polish)
- Size purchased, plus an estimated size for colors a friend shared with you
- Purchase date, last used, and release date
- Retired and special collection flag
- Like or dislike, and used or unused
- Search, plus filters for family, texture, brand, and used or unused
- Warning when a new color name looks like one you already have
- Details switch to hide the extra fields for a simpler view

### Wishlist
- Its own tab for colors you want
- One tap moves a color between your wishlist and your collection

### Liquids
- Company, size, type (base, activator, top coat, sealer, and more), and price
- Whether you have tried it, how easy it is to use, whether it tints a color, and how it smells
- Notes on peel base: how long it lasted and how many layers

### Accessories
- Quantity and a note for buffers, UV lamps, files, e-files, acrylic pens, tape, stamp plates, stampers, stickers, orange sticks, precision tools, swatch sticks, cuticle oils, cuticle remover, and cuticle pushers and clippers

### Remove and undo
- Remove button on every color, liquid, and accessory
- Undo button at the top of the page (or Ctrl+Z) brings back your last change, up to 15 steps back, including removals, imports, and cleared examples
- A quick Undo pop-up appears after each removal
- Undo history lasts until you close or reload the page

### Accounts and sync (optional)
- Sign in or create an account with an email and password, reset a forgotten password by email, and keep working without an account if you prefer
- Your catalog saves to your account a couple of seconds after each change, and loads on any phone or computer you sign in on
- Your paid plan follows your account, so it works on every device
- **Sign out and clear this device** is there for shared phones and computers
- Needs a free Supabase project. See "Turning on sign-in" below. Until it is set up, the Account tab says sign-in is not turned on and the site works as before.

### Plans and subscription
Three tiers, set in one block near the top of `index.html`:

| | Free | Pro ($10/month) | Studio ($20/month) |
| --- | --- | --- | --- |
| Colors (owned and wishlist) | 25 | Unlimited | Unlimited |
| Liquids | 10 | Unlimited | Unlimited |
| Color photos | 5 | 100 | Unlimited |
| Spreadsheet import | No | Yes | Yes |
| Color palettes and combos | No | No | Yes |
| Custom banner photo | No | No | Yes |

- A Plans tab with usage meters, and a plan badge in the header
- Prices and limits are easy to change (see "Subscriptions" below)

### Palettes (Studio)
- Group colors from your catalog into named palettes, like a wedding set or a fall look
- See each palette as a strip of swatches, with notes

### Compare
- Pick any two colors and view them side by side

### Import from a spreadsheet
- Upload an Excel file (.xlsx, .xls, or .csv) to add many colors, wishlist colors, liquids, or accessories at once
- Download a template with the right column headers for each one
- Only the name column is required, column order does not matter, and rows that already exist are skipped
- Reads the first sheet of the file

### Backup
- Download your whole catalog as a file, and restore it later
- Set your own banner photo
- Add or clear the example entries

## Run it

No build step. It is one file.

1. Download `index.html`.
2. Open it in any modern browser.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html` and `README.md` to the main branch.
3. Open **Settings**, then **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.
5. After a minute or two, your site is live at the link shown on that page.

## Turning on sign-in

Accounts use [Supabase](https://supabase.com), which has a free plan. You do this once.

1. Create a free Supabase account and a new project.
2. In the project, open **SQL Editor**, paste this, and click **Run**:

```sql
create table public.catalogs (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
alter table public.catalogs enable row level security;
create policy "own catalog read" on public.catalogs for select using (auth.uid() = user_id);
create policy "own catalog insert" on public.catalogs for insert with check (auth.uid() = user_id);
create policy "own catalog update" on public.catalogs for update using (auth.uid() = user_id) with check (auth.uid() = user_id);

create table public.subscriptions (
  user_id uuid primary key references auth.users(id) on delete cascade,
  tier text not null check (tier in ('pro','studio')),
  updated_at timestamptz not null default now()
);
alter table public.subscriptions enable row level security;
create policy "own subscription read" on public.subscriptions for select using (auth.uid() = user_id);
```

   The first table holds each person's catalog. The second holds who has paid. People can read their own plan but cannot change it, so only you can switch someone to Pro or Studio.
3. Open **Authentication, URL Configuration** and set **Site URL** to your site address, for example `https://YOUR-USERNAME.github.io/YOUR-REPO/`. Password reset and email confirmation links use this.
4. Open **Project Settings, API**. Copy the **Project URL** and the **anon public** key.
5. In `index.html`, find `const CLOUD={url:"",anonKey:""};` and paste them in between the quotes. The anon key is meant to be public, and the rules above are what protect each person's data. Never paste the `service_role` key anywhere in this file.
6. Upload the new `index.html` to your repo.

Under **Authentication, Providers, Email** you can choose whether new accounts must confirm their email first (recommended).

## Subscriptions

The plan settings are in the `BILLING` and `LIMITS` blocks near the top of the script in `index.html`. Change `prices` to change what the page shows, and `LIMITS` to change what each tier allows.

**Test mode (the default).** `testMode:true` lets anyone switch between plans for free, and shows price boxes so you can try different prices with friends. No money moves.

**Going live.** The site cannot see Stripe payments by itself, so you switch people on by hand:

1. In [Stripe](https://stripe.com), create a recurring product for each paid tier and make a **Payment Link** for each. Paste them into `paymentLinks` (`pro` and `studio`).
2. Set `testMode:false` and make sure the prices in `prices` match your Stripe products.
3. With sign-in turned on (see above), customers sign in before they subscribe. The payment link is filled in with their email, so you can match each payment in Stripe to an account.
4. After a payment, open Supabase, go to **Table Editor, subscriptions**, and insert a row: the customer's `user_id` (copy it from **Authentication, Users**) and `tier` set to `pro` or `studio`. Delete or change the row when they cancel.
5. The customer taps **I have paid: refresh my plan** on the Plans tab, or just reloads, and their tier turns on, on every device.

If you are not using sign-in, the older method still works: temporarily set `testMode:true`, click **Make a Pro code** or **Make a Studio code** on the Plans tab, email the code to the customer, paste the long fingerprint into the matching list in `codeHashes`, and upload the new `index.html`. The customer types the code on the Plans tab.

This works well for a small group. With sign-in on, the paid tier is stored on the server, so people cannot give themselves Pro by editing the page. Activation codes are less secure, since a shared code works for anyone. Either way you still track renewals and cancellations yourself in Stripe. Automatic billing would need a small server (or Stripe webhooks) that updates the subscriptions table for you.

## Your data

- Everything is saved in your own browser (local storage). Nothing is sent to a server unless you sign in to an account, in which case your catalog is also saved to your account.
- Each person who opens the site gets their own separate catalog.
- Clearing your browser data, or switching phones or browsers, removes the catalog. Use **Backup, Download backup** regularly, and **Restore backup** to load it again.
- Photos are shrunk before saving so more of them fit. If the browser reports that storage is full, download a backup and remove some photos.

## Example entries

A new catalog starts with a few labeled example colors, liquids, and accessories so you can see how it works. Use **Clear examples** on the Colors, Wishlist, Liquids, or Accessories tab to remove them. If you edit an example and save it, it becomes yours and stays. **Backup, Add example entries** brings them back.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: page, styles, and code |
| `README.md` | This file |

## Ideas for later

These came from the planning notes and are not built yet:

- Color palettes and color combos
- Customer-submitted swatches with admin approval, rewards, and trust levels
- Swatches on different skin tones
- Notes on how long a manicure lasted
- Saving ideas from social posts
- Sales, back-in-stock, and wishlist notifications
- Following nail ambassadors
- Importing new orders from email
- Marketplace for trading and selling
- Accounts and sign-in, with iOS and Android apps
- Vendor tools, such as brandable apps and order tracking

Most of these need a server and accounts, so they would mean moving beyond a browser-only page.

## Built with

Plain HTML, CSS, and JavaScript with no frameworks and no tracking. The only outside library is [SheetJS](https://sheetjs.com), loaded from cdnjs, which reads and writes the spreadsheet files. Optional accounts use [Supabase](https://supabase.com) through its web API. Spreadsheet import needs an internet connection the first time the page loads.
