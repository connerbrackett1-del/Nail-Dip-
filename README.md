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

## Your data

- Everything is saved in your own browser (local storage). Nothing is sent to a server.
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

Plain HTML, CSS, and JavaScript with no frameworks and no tracking. The only outside library is [SheetJS](https://sheetjs.com), loaded from cdnjs, which reads and writes the spreadsheet files. Spreadsheet import needs an internet connection the first time the page loads.
