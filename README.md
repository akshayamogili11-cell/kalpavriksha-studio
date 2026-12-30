# Kalpavriksha Studio

## Run locally

Open `index.html` in a current desktop browser or serve the folder with `python -m http.server 5500`. Choose **Studio admin** to set a local prototype password on first use. Product photos, homepage banners, and digital product covers can be added from Studio Admin.

The storefront uses warm ivory (`#F7F3E9`), forest green (`#304A38`), champagne gold (`#C5AD7C`), deep black (`#171A17`), and soft sage (`#A6AE98`) with Cormorant Garamond, Playfair Display, and Montserrat. The supplied brand board is preserved unchanged at `assets/kalpavriksha-brand-board.png` and is displayed in the header, footer, Our Story, and favicon. It contains multiple logo treatments rather than a standalone logo export; the website scales the full image proportionally without cropping it.

The hero lifestyle photograph is loaded from Unsplash and therefore needs an internet connection. Replace it with a studio-owned image in Studio Admin when one is ready.

## Brand identity presentation

Open `brand-identity.html` to view the separate responsive logo presentation. It uses the original primary and reversed logo artwork, the supplied lotus emblem, and local logo image assets; the existing storefront and admin dashboard remain unchanged. The page is linked from the storefront footer's Explore navigation.

## Luxury boutique homepage

The home page uses the requested brand tagline, a split editorial hero, editable collections, a searchable/filterable/sortable all-products shop, the studio story, custom-order enquiry form, contact form, optional digital-product area, and a multi-column footer. The shop only lists products published through Studio Admin; it does not invent products, prices, or customer reviews. Collection subcategories can be edited in **Studio Admin → Manage Collections** (one per line). Homepage blocks, product text, prices, collection details, and contact/social links remain editable in Studio Admin.

The custom-order and contact forms validate their fields and open a WhatsApp or email draft using the details in **Store Settings**. This standalone prototype does not store enquiries or upload/attach the reference image; a customer must attach that image manually in their messaging/email app. Add your own business contact details before inviting customers to use the forms.

## Firebase Hosting and cloud setup

The Firebase integration and deployment files are included, but cloud publishing is **not configured or verified yet**. `firebase-config.js` currently contains `null`, so the app intentionally stays in local IndexedDB prototype mode. The supplied workspace had no Firebase Web App config, Firebase CLI project association, or deployed services/rules. Do not treat local saves or uploads as cloud backups or as synchronized changes.

To enable cloud use:

1. In `firebase-config.js`, replace `null` with the Firebase Console's **public Web App config** object (`apiKey`, `authDomain`, `projectId`, `storageBucket`, and `appId`). This client config is public; never place service-account JSON, private keys, or passwords in that file.
2. Enable Email/Password in Firebase Authentication and create the administrator account there.
3. Create a Firestore document at `admins/{admin-uid}` for that account (for example `{ "role": "admin" }`). The app checks this document before opening the dashboard.
4. Review and deploy `firestore.rules` and `storage.rules` to the project. Published product documents are public-readable; draft products and the separate `privateProducts` cost-price records are admin-only. Site images are public-readable and admin-write-only; PDF files remain admin-private.
5. From a configured Firebase CLI project, deploy with `firebase deploy --only firestore:rules,storage,hosting`. Add the deployed domain to Firebase Authentication's authorized domains and test sign-in, reads, writes, image uploads/deletes, and private PDF access before using it with real content.

Once configured, Firestore is the source for site content and product data. Firebase Storage paths hold published images and admin-private PDFs. In local prototype mode, records and uploaded blobs are stored in IndexedDB and remain only in that browser profile; clearing browser data can erase them, and there is no cross-device sync or backup.

In local mode the password is hashed with Web Crypto and only gates the dashboard UI; it is **not production admin authentication**. Cloud mode uses Firebase Authentication and the deployed Firestore/Storage rules.

## Product management

In Studio Admin, use **Add New Product** to enter a product and choose one or more public collections. **Save as draft** stores it privately; **Preview product** opens a private preview; **Publish product** checks the required name, category, description, regular price, and collection, then makes it public. Published products can be edited or unpublished. The All Products, Draft Products, and Published Products pages include search, category filtering, sorting, preview, duplication, and confirmed deletion.

Product image uploads accept JPG, PNG, and WebP files up to 12 MB each. Photos can be previewed, replaced, removed, reordered, described with alt text, and assigned a main image. No product images are installed automatically. The product cost price is stored separately from customer-visible product data; the provided Firestore rules restrict that collection to authenticated admins. In local prototype mode, both remain only in the current browser profile and are not secure.

Publication scheduling, payments, customer accounts, and a real order database are not enabled. The Orders and Customer Enquiries pages are placeholders; the storefront's WhatsApp/email action sends an enquiry only and never charges a customer.

The storefront includes product search and filters, product details and galleries, a browser-local shopping bag and wishlist, quantity controls, subtotal/estimated-total calculation, and WhatsApp/email order enquiries. The enquiry button does not place an order or take payment. Customer accounts, real order processing, contact form submission, and Razorpay payment verification require a configured secure backend and are not active. The dashboard Orders and Customer Enquiries pages remain placeholders until that backend exists.

## Open the preview and Studio Admin

1. Open `index.html` in a current browser, or serve this folder locally (for example, run `py -m http.server 5500` from PowerShell in the project folder and visit `http://localhost:5500`).
2. Select **Studio admin** in the header.
3. In local prototype mode, set an admin password on first use and keep it somewhere safe. The password only gates this browser's dashboard; it is not secure authentication.
4. Use **Add New Product**, **Manage Collections**, and **Manage Homepage Sections** to edit the local preview. Data stays in that browser profile until Firebase is configured.
5. To publish or sign in securely, follow the Firebase setup above. No Firebase configuration or deployed public URL is currently present or verified.

Drag homepage blocks by their grip to reorder them. Collections can be reordered with the up/down controls. Product and collection removal asks for confirmation. Product image galleries can be reordered by dragging; use each image's alt-text field and select a main photo before saving. Homepage banners and digital covers are optional and have empty placeholders until uploaded.

## GitHub Pages publishing

This project is a static HTML/CSS/JavaScript site and can be served from GitHub Pages without a build step:

1. Push the project files to the root of the `kalpavriksha-studio` GitHub repository.
2. In **Settings → Pages**, choose the deployment branch and `/ (root)` folder, then save.
3. GitHub Pages should publish at `https://akshayamogili11-cell.github.io/kalpavriksha-studio/`. This workspace has no GitHub remote or deployment credentials, so the public URL has not been verified from here.

The site uses relative local asset paths. GitHub Pages serves the storefront, but local IndexedDB admin changes are private to each visitor's browser and are not shared online. Configure and verify Firebase before relying on shared product editing or cloud uploads.
