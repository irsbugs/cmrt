# WordPress scripting files:

## CMRT Current plugins

Plugings as of 2026-12-20
```
[cmrailtr@s03dd plugins]$ ls -1
accordion-pro
bloom
booking
cf7-styler-for-divi
classic-widgets
contact-form-7
divi-image-helper
download-monitor
duplicate-post
error_log
gg-user-protect
give
health-check
index.php
kadence-woocommerce-email-designer
litespeed-cache
mainwp-child
pdf-embedder
really-simple-ssl
updraftplus
woocommerce
woocommerce-checkout-manager
woocommerce-gateway-stripe
woo-order-export-lite
woo-update-manager
wordfence
wordpress-seo
wp-cleansong
wp-restoresp
wt-woocommerce-sequential-order-numbers
```
====

First, a **red flag**: your list looks like a directory dump of `wp-content/plugins/` rather than a clean plugin list—and it includes **two known malware/compromise artifacts** (`wp-cleansong` and `wp-restoresp`), plus two non-plugin files (`error_log` and `index.php`).

## Urgent Security Check First

* **`wp-cleansong`** — **Known malware artifact** (not a legitimate plugin). Security reports link it to WordPress compromises (including campaigns associated with outdated LiteSpeed Cache installs) involving unauthorized admin users, redirects/injected scripts, and modified core files.
* **`wp-restoresp`** — **Suspected/known malware artifact** reported alongside `wp-cleansong` in WordPress cleanup cases.

If your site is live, treat it as potentially compromised: audit **Users → All Users** for unknown admins, rotate hosting/FTP/database/WordPress credentials, inspect core files (such as `wp-blog-header.php` and `index.php`), and do a thorough malware cleanup/restore from a known-clean backup.

---

## What Each Item Does

### E-Commerce (WooCommerce)

* **`woocommerce`** — Core e-commerce plugin (products, cart, checkout, orders).
* **`woocommerce-gateway-stripe`** — Payment gateway for accepting cards/wallets via Stripe.
* **`woo-update-manager`** — WooCommerce.com Update Manager extension for handling Marketplace/extension updates and subscriptions.
* **`woocommerce-checkout-manager`** — Customizes checkout fields (add, reorder, edit, or hide fields).
* **`woo-order-export-lite`** — Exports WooCommerce order data (typically CSV/XLS).
* **`wt-woocommerce-sequential-order-numbers`** — Replaces default order IDs with custom sequential numbering.
* **`kadence-woocommerce-email-designer`** — Visual customizer for WooCommerce transactional emails.

### Forms, Bookings & Donations

* **`contact-form-7`** — Classic form builder for contact and inquiry forms.
* **`cf7-styler-for-divi`** — Adds Divi styling controls to Contact Form 7 forms.
* **`booking`** — Adds appointment/reservation booking functionality (exact features depend on which booking plugin it is).
* **`give`** — Donation/fundraising plugin (GiveWP).
* **`bloom`** — Email opt-in and lead-capture plugin (by Elegant Themes, often paired with Divi).

### Content, Layout & Media

* **`accordion-pro`** — Creates collapsible accordion/FAQ sections.
* **`divi-image-helper`** — Utility/helper add-on for working with images in the Divi ecosystem.
* **`download-monitor`** — Manages downloadable files, versions, and download tracking.
* **`pdf-embedder`** — Embeds PDF files directly into pages/posts.
* **`duplicate-post`** — Clones posts, pages, or custom post types for faster drafting.
* **`classic-widgets`** — Restores the pre-block widget screens in Appearance → Widgets.

### Security, Backups & Site Management

* **`wordfence`** — Web application firewall, login protection, and malware scanner.
* **`really-simple-ssl`** — Helps enforce HTTPS/SSL and fix mixed-content issues.
* **`updraftplus`** — Backup and restore plugin (typically to remote storage like S3 or Drive).
* **`mainwp-child`** — Connects the site to a MainWP dashboard for centralized updates/management.
* **`health-check`** — Troubleshooting/diagnostics plugin (Health Check & Troubleshooting) for testing conflicts safely.
* **`wordpress-seo`** — Yoast SEO plugin (metadata, sitemaps, schema, on-page SEO).

### Performance

* **`litespeed-cache`** — Full-page caching and optimization plugin for LiteSpeed/OpenLiteSpeed servers (keep strictly up to date).

### Files (Not Plugins)

* **`error_log`** — A PHP/server error log file that somehow ended up inside the plugins folder.
* **`index.php`** — Typically a blank/placeholder file used to prevent directory listing (though you should verify it hasn't been tampered with).

### Needs Verification

* **`gg-user-protect`** — Not a standard WordPress.org slug; likely a custom, client-specific, or third-party user-restriction/protection plugin. Verify its source code and author before keeping it.

---

## Quick Cleanup Checklist

1. **Quarantine/inspect** `wp-cleansong`, `wp-restoresp`, and `gg-user-protect` (check file timestamps and contents).
2. **Check for redundancy**: e.g., confirm `booking` and `give` are both actively used, and check whether `really-simple-ssl` is still needed if your server/LiteSpeed already handles HTTPS cleanly.
3. **Update everything** (core, theme, and active plugins) once the compromise is addressed.

Are you seeing redirects, strange admin accounts, or slowdowns on this site right now?


