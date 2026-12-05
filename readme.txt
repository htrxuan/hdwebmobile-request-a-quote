=== HDWebmobile Request a Quote ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: request a quote, quote request, custom pricing, negotiate price, b2b quote
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers request a custom price on any product. Only a quote you have approved in the admin can ever become a price in the customer's cart.

== Description ==

HDWebmobile Request a Quote adds a "Request a custom quote" form to every product page. The store reviews each request under WooCommerce > HDWebmobile > Request a Quote, sets a price, and the customer is emailed a link to view and accept it -- accepting adds the item to their cart at exactly the quoted price.

= Key Features =
* "Request a custom quote" form on every product page (quantity + optional message)
* Every request reviewed under WooCommerce > HDWebmobile > Request a Quote
* Set a per-unit quoted price and an optional note, or reject the request
* Customer is emailed a secure link to view the quote and accept it into their cart
* Logged-in customers also get a "Quote Requests" tab under My Account
* Honeypot spam protection, no third-party service required

= Technical & Security Highlights =
* **Private quote links.** Customers open quotes through a long random token, never a guessable number.
* **Customers see only their own quotes** under My Account.
* **Only shop managers set prices or change a quote's status.**
* **Price checked at checkout.** The quoted price is read again from the database when the order is placed.
* **Block and classic Checkout.** An accepted quote is paid through the normal checkout, and the order is recorded on both the block-based and the classic Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* One product per quote request -- no multi-item "quote basket" in this version
* No admin-configurable email templates; notifications are sent as plain text

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-request-a-quote/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-request-a-quote/) first so it can be fixed.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-request-a-quote` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. That's it -- the "Request a custom quote" form appears automatically on every product page.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. An accepted quote is paid through the normal checkout, and the order is recorded on both the block-based and the classic Checkout.

= Will it work with my theme? =
The quote button is added through WooCommerce's standard product-page hooks, so it works with classic themes and with block themes that use WooCommerce's product templates. If your theme or page builder replaces the product page with its own layout, it may not appear. Ask in the support forum and include your theme name. Quotes are listed under My Account.

= Does it send data to external services? =
No. It makes no remote requests and includes no tracking. Everything stays on your site.

== How to Use ==

= 1. Customer requests a quote =
On any product page, a customer picks a quantity, adds an optional message, and submits -- no account required.

= 2. You respond from wp-admin =
Under WooCommerce > HDWebmobile > Request a Quote, open the request, set a per-unit price and an optional note, then Send Quote (or Reject).

= 3. Customer accepts =
The customer receives an email with a secure link to view the quoted price. Accepting adds the item to their cart at exactly that price.

== Screenshots ==

1. The "Request a custom quote" form on a product page.
2. The Request a Quote list and response form under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: product-page quote request form, admin review/response screen, secure token-based customer view/accept flow, "Quote Requests" My Account tab, honeypot spam protection.
