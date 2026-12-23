=== Reviewbird Product Reviews for WooCommerce ===
Contributors: reviewbird, clifgriffin
Tags: woocommerce, woocommerce product reviews, woocommerce reviews, judge.me, rich snippets, review snippets, SEO
Requires at least: 6.0
Tested up to: 7.1
Stable tag: 1.3.8
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Reviewbird collects, manages and displays reviews for your shop, including photo reviews, in-email review, reminders, rich snippets, and much more.

== Description ==

Reviewbird helps you collect and display star ratings and reviews about your products and WooCommerce store. Social proof from reviews and other user-generated content like photos and videos increases your conversion rate, organic traffic, and buyer engagement. [Create an account](https://reviewbird.com) to get started.

## Collect reviews on autopilot

* Automated review requests: schedule automatic requests after fulfillment or delivery, set the delay time for domestic and international orders.
* Email templates: fully-customizable email templates (including in-email review forms)
* Automatic reminders: send email reminders to customers who haven’t left a review yet.
* Coupons: automatically send a static/dynamic coupon to all reviewers that meet your coupon conditions.
* Advanced blacklisting: disable review requests for certain products or customers.
* Manual requests: send review requests to orders fulfilled prior to the app installation.
* Product groups and cross-shop reviews syndication: share reviews among similar products in the same product groups or shop groups.

## Create High-Quality User Content

* Photo and video reviews: ask reviewers for photos and videos on product pages and in the review request emails.
* Default translations for emails and widgets: available in 24 languages.
* Custom forms: ask custom questions in the review form to understand more about your customers and products.
* AI review summaries, up-votes, and locations for reviews.


## Build trust in your brand

* Review Widget: collect and display your product reviews and star ratings on your product pages.
* Preview Badge: display your star ratings and number of reviews as a badge below the product title on product or collection pages.
* Trust Badge: display your store rating and review count with the `[reviewbird_badge]` shortcode.
* Store reviews: collect and display customer feedback about your store.
* Reviews Showcase: feature selected reviews on your front page, or anywhere you want.
* All Reviews page: Use a review wall showcase to show-off all your reviews.
* Fully optimized for mobile and loading speed.

## Adjust your review style (unique!)

Your brand, not ours: we preserve your brand by using the fonts, styles, and colors as defined by your shop theme.

You can choose among multiple layouts and styles:

1. List view - a standard review list
2. Masonry - a bricks style list of reviews

## Boost your organic traffic

* Automatic rich snippets: add product rating schema for Google Search.
* Automatic Google Shopping XML feed: provide a Google Product Ratings feed on Plus and Everything. Google eligibility requirements apply.

## Simple migration & great support

* Import directly from Judge.me, Yotpo, WiserReview, Shopify, Stamped.io, Loox, Ryviu, Rivyo, and more.
* Use our review import tool to upload your CSV file or get in touch with our team for migration support.
* Support that cares: When you have a question or an issue, we are on it.

**🌟Key Features:**

* **Automated Review Collection** - Automatically request reviews from customers after purchase
* **Spam Protection** - Review Guard checks text, photos, and videos for spam, unsafe content, and personal information
* **Complaint Catching** - Offer support before a customer submits a review with Review Triage. Customers can still submit their review.
* **Beautiful Display** - Display your reviews with a beautiful, customizable widget that matches your store design
* **Multimedia Reviews** - Customers can submit reviews with photos and videos so customers can really see what your products look like.
* **Star Ratings** - Seamlessly integrates with WooCommerce so your ratings show up on product pages and catalog pages
* **SEO Rich Snippets** - Automatically adds JSON-LD structured data for rich Google search results
* **Showcases** - Show-off your best reviews in a variety of formats including sliders, tickers, a review wall, etc.
* **Discount Incentives** - Offers discounts to customers that leave a review - or incentivize them to add a photo or video.
* **Import/Export Reviews** - Easily import and export reviews, with all of your data.
* **Google Merchant Feed** - Provide a Google Product Ratings XML feed for eligible reviews.
* **Translated and Localized** - Translate your reviews to your user's language, automatically.
* **Google Customer Reviews** - Open Google's survey consent window on order confirmation pages, including CheckoutWC.
* **Review Editing and Replies** - Customers can edit their reviews. Plus and Everything include public replies.
* **AI Review Highlights** - Mark a sentence from a customer review on Everything.
* **Product Translations** - Share reviews and ratings between Polylang and WPML product translations.
* **Integrations** - Connect Klaviyo and WooCommerce Marketplace Review Sync on Plus and Everything.
* **MCP Access** - Connect AI tools to your reviews. Starter includes read access. Plus and Everything include write access when you enable it for the store.

**🔭 SEO Optimized**

Reviews from your customers are one of the best sources of SEO content you can get. When customers write excellent reviews, they use the same language other potential buyers are searching for - those long-tail keywords that drive qualified traffic to your store.

- Fresh, Unique Content: Customer reviews naturally include diverse keywords and phrases.
- Photos and Videos: Collect customer photos and videos to enhance your reviews
- Rich Search Results: Add product rating and review count schema for Google.

**🛠️Made for Developers by Developers**

We include the shortcodes, filters, and action hooks you need to deeply integrate Reviewbird into your store.

**📚 Documentation**

Setup guides, shortcode reference, and developer hooks are documented at [reviewbird.com/documentation](https://reviewbird.com/documentation/).

== Shortcodes ==

* `[reviewbird_widget]` — Displays the full review widget. Optional `product_id` attribute (defaults to the current product).
* `[reviewbird_showcase id="123"]` — Displays a review showcase. The `id` attribute is required (get it from your Reviewbird dashboard).
* `[reviewbird_badge]` — Displays the Trust Badge with the connected store’s rating, review count, and Reviewbird logo. Optional attributes: `layout` (`horizontal` or `seal`), `theme` (`light` or `dark`), and `alignment` (`left`, `center`, or `right`). Defaults: `horizontal`, `light`, and `left`.
* `[reviewbird_stars]` — Displays the star rating and review count. Optional `product_id` attribute (defaults to the current product).

== External Services ==

This plugin connects to the Reviewbird API to enable review collection, management, and display features. Reviewbird connects to WooCommerce using OAuth and pulls information securely via the REST API. Reviewbird extends the native REST API to add additional endpoints required for full functionality.

**Service Name:** Reviewbird API

**Service Provider:** Reviewbird
**Website:** https://reviewbird.com
**Terms of Service:** https://reviewbird.com/terms-and-conditions/
**Privacy Policy:** https://reviewbird.com/privacy-policy/
**Cookie Policy:** https://reviewbird.com/cookie-policy/

**Purpose:**
- Verify your Reviewbird account
- Prefill account and store setup when you start registration from WordPress
- Allow Reviewbird to collect order data to trigger review request emails
- Retrieve review widgets and showcases for your website
- Allow Reviewbird to collect product information for review display and product groups
- Manage review submissions and responses

**Data Transmitted:**
- **Account Verification:** Connection status
- **Registration Prefill:** Name and email address of the current WordPress user, site name, and public site URL
- **Order Data:** Order ID, customer email, customer name, line items, order date, status, locale
- **Product Data:** Product ID, name, SKU, slug, GTIN, brand, price, attributes (for variations), image URL, permalink, stock status
- **Customer Data:** Email address, name, review content and media

**When Data is Sent:**
- When a WordPress user with permission clicks Get started free on the Reviewbird Get Started page
- During OAuth connection from Reviewbird to WooCommerce
- During initial product sync after connection
- During scheduled order sync
- When you manually sync products
- When the review widget or showcases are loaded onto your website pages

By using this plugin, you agree to the Reviewbird Terms and Conditions and Privacy Policy.

**Requirements:**

* WordPress 6.0 or higher
* WooCommerce 5.0 or higher
* PHP 7.4 or higher
* A Reviewbird account with an active trial or paid plan. Existing free stores keep their access. Sign up at [reviewbird.com](https://reviewbird.com).

== Installation ==

**Automatic Installation:**

1. Log in to your WordPress admin dashboard
2. Navigate to **Plugins > Add New**
3. Search for "reviewbird"
4. Click **Install Now** and then **Activate**

**Manual Installation:**

1. Download the plugin ZIP file
2. Log in to your WordPress admin dashboard
3. Navigate to **Plugins > Add New > Upload Plugin**
4. Choose the ZIP file and click **Install Now**
5. Click **Activate Plugin**

**Configuration:**

After you activate the plugin, open **Reviewbird > Get Started**. Create an account or continue setup for an existing store. Reviewbird guides you through connection, branding, review imports, the widget, and email settings. Enter payment details at the end of setup to start your trial.

After you have connected your store to Reviewbird, this is how you configure the plugin settings:

1. Go to **Reviewbird** in your admin menu
2. Open **Settings** and use the toggle to enable the Reviewbird display widget
3. You can also enable the Google Schema JSON-LD output.
4. Settings are saved automatically.

== Frequently Asked Questions ==

= Do I need a Reviewbird account? =

Yes. Create an account at [reviewbird.com](https://reviewbird.com), set up your store, and start your trial at checkout.

= Is Reviewbird for WooCommerce free? =

The plugin is free to install. New stores need an active Reviewbird trial or paid plan to use the service. Each plan has a 30-day trial. Payment details are required to start a trial. Existing free stores keep their access.

= Can I migrate my reviews from Judge.me? =

Yes, we have a dedicated import tool to help you import reviews from Judge.me.

= Can I send review request emails to old clients?  =

You can send bulk review requests for past orders. Select the cutoff date in the Reviewbird dashboard. Each run can process up to 5000 orders.

= Is WooCommerce required? =

Yes, this plugin requires WooCommerce 5.0 or higher to function.

= What happens when I deactivate or delete the plugin? =

Deactivation cancels Reviewbird background jobs on the affected sites. Settings, connection details, and cached product ratings remain in WordPress so you can reinstall the plugin without losing them. Deleting the plugin does not delete reviews from your Reviewbird account.

= How do I display reviews on my product pages? =

Once connected, enable the widget in **Reviewbird** in your admin menu. Reviews will automatically appear on your product pages.

= Can I customize the widget appearance? =

Yes, you can customize colors and styling through your [Reviewbird dashboard](https://app.reviewbird.com/dashboard).

== Screenshots ==

1. Reviewbird settings page
2. Review widget on product page
3. Review collection widget step 1
4. Review collection widget step 2
5. Review collection widget step 3
6. Review collection widget step 4
7. Review collection widget submission step
8. Review collection widget submitted
9. Review Wall showcase
10. Other showcase styles

== Source Code ==

The built JavaScript and CSS files in `assets/build/` are compiled from source files in `assets/src/` using the WordPress Scripts (`@wordpress/scripts`) build tool.

The full source code is available at: https://github.com/Objectivco/reviewbird-plugin

To build from source:

1. Clone the repository
2. Run `pnpm install`
3. Run `pnpm run build`

For development: `pnpm run dev`

== Changelog ==

= 1.3.8 =
Fix - Show review widgets on stores where WP_ENVIRONMENT_TYPE is set to staging. The plugin now always uses the live Reviewbird service unless REVIEWBIRD_ENVIRONMENT is set.

= 1.3.7 =
New - Any showcase can now show reviews for the product page it is on. Choose "Current Product" as its review source in Reviewbird.

= 1.3.6 =
Fix - Load small product images in review walls, carousels, and the review form instead of full-size photos.

= 1.3.5 =
Fix - Remove the external link icon from the Documentation link on the Plugins screen.

= 1.3.4 =
Update - Improve page loading when Reviewbird is slow or unavailable.
Fix - Correct star ratings and review counts on products and variations, including data used by search engines.
Fix - Prevent duplicate review sections in WooCommerce block themes.
Update - Bug fixes and performance improvements.

= 1.3.3 =
Fix - Refresh missing individual review schema in the background when a product page loads.
Fix - Correct store connection, support, and integration links.
Update - Clarify Trust Badge and store review information.

= 1.3.2 =
New - Ask for a WordPress.org review after 14 days of connected use. Dismiss the notice permanently for the site.
Update - Correct the WordPress.org listing and add missing feature information.

= 1.3.1 =
New - Include CusRev review titles in the WooCommerce review API response. Preserve existing review titles.
New - Share Reviewbird product IDs across Polylang and WPML translations. Use the same reviews, ratings, and review schema for each translation.
Update - Add filters for product translation IDs, initial product IDs, and product locales. Keep Polylang and WPML support in separate compatibility classes.
Fix - Check purchases across translated products and variations. Return attributes from the purchased variation.
Fix - Preserve shared product IDs when the original translation is removed. Use a published translation for product exports when one is available.
Fix - Include all languages in Reviewbird order and review imports. Preserve known source languages. Exclude WPML review copies from imports.
Fix - Restore the WPML query language after Reviewbird requests, including nested requests and WPML 5 language scopes.

= 1.3.0 =
New - Add the [reviewbird_badge] shortcode to display the store rating and review count.
Update - Cache admin connection checks for five minutes and remove repeated browser checks. The Refresh button requests a new status.
Update - Require WordPress 6.0 or later. PHP 7.4 remains supported.
Fix - Keep Reviewbird assets out of the WP Rocket local file cache.
Fix - Allow zero review totals to clear product ratings. Prevent old ratings, review text, and review schema from appearing after a reset.
Fix - Keep the admin connection cache current after background health checks.
Fix - Reject invalid product IDs before rating updates.

= 1.2.1 =
Update - Open Google's standard consent window automatically on WooCommerce and CheckoutWC order confirmation pages when Google Customer Reviews is enabled.
Update - Remove the separate Yes/No prompt, prompt editor, and local display switch. Signed consent links remain available for email invitations.
Update - Refresh translations in 24 languages for the simplified Google Customer Reviews settings.
Fix - Show Google consent even when an order has a response from the former Reviewbird prompt.

= 1.2.0 =
New - Add a Google Customer Reviews prompt to WooCommerce and CheckoutWC order confirmation pages. Customers can open Google's survey opt-in after selecting Yes.
New - Add signed Google opt-in links to the WooCommerce order API for review request emails.
New - Add Google Customer Reviews controls, editable prompt text, and a preview to the plugin settings.
New - Report the first Yes selection and whether a customer selected No through the order API. Repeated No selections count once per order.
Update - Refresh the plugin settings layout and reduce the Google Customer Reviews widget shadow.
Update - Refresh translations in 24 languages for the new settings and Google Customer Reviews features.
Fix - Show the correct error when a Google Customer Reviews choice cannot be saved. Allow failed saves and Google loads to be retried.
Fix - Load the settings page on WordPress 5.9 without a newer React runtime.
Fix - Prevent product sync errors on WooCommerce versions before 9.1.
Fix - Keep pages working when WooCommerce is inactive on older WordPress versions.
Fix - Run legacy health job cancellation in the background during upgrades. Skip cleanup on new stores.
Fix - Check for existing health, product schema, and cleanup jobs before scheduling work. Use Action Scheduler's recurring API to check health every five minutes, including when the status cache is empty.
Fix - Replace old health schedules and remove their action history and logs in background batches after an upgrade.
Fix - Cancel scheduled jobs during deactivation. Resume health checks after reactivation.
Fix - Preserve cached review schema when an API request fails.
Fix - Keep server-rendered review fallback content hidden from shoppers.

= 1.1.4 =
New - Guide new and existing stores through setup from the Get Started page. Show connection health when setup is complete.
New - Preview the review widget during store setup.
Fix - Load the review widget on pages that embed a product with [product_page] or the WooCommerce Single Product block, including WPBakery layouts.
Fix - Use the store ID from the connection status when the saved store ID is missing.
Fix - Fetch missing star ratings from Reviewbird and cache the results to reduce API requests.
Fix - Prevent duplicate star ratings when the theme already shows them, including Astra.
Fix - Use the WordPress language for connection messages, times, and star ratings. Preserve regional languages in showcases.
Update - Refresh translations in 24 languages and enable right-to-left styles in the plugin admin screens.

= 1.1.3 =
Fix - Suppress unrelated WordPress notices on the Reviewbird Get Started page.
New - Report the widget enabled state through the WooCommerce system status REST API.

= 1.1.2 =
Fix - Stop the default WooCommerce review output and related database queries when the Reviewbird widget is active.

= 1.1.1 =
Fix - Use the current widget configuration endpoint to load the WooCommerce star color.
Update - Improve the WordPress.org listing title, tags, description, and FAQs.

= 1.1.0 =
New - Add Leave a review buttons to products in completed customer account orders, including CheckoutWC support.

= 1.0.24 =
New - Redesign the Get Started page for a clearer setup flow.
New - Prefill Reviewbird registration with the name and email address of the current WordPress user, site name, and public site URL.

= 1.0.23 =
Fix - Do not copy Reviewbird rating and schema metadata when a WooCommerce product is duplicated.

= 1.0.22 =
New - Include product tags and hierarchical categories in the products sync endpoint.
New - Report plugin version to Reviewbird via the X-Reviewbird-Version response header.
New - Add single product endpoint for on-demand widget product syncing.

= 1.0.21 =
Fix - Fix a couple of linting issues.
Fix - Fix min/tested versions.

= 1.0.20 =
New - Hook adjustments to make managing widget output locations easier.

= 1.0.19 =
New - Add new welcome screen.

= 1.0.18 =
Fix - Remove asset version from URLs to avoid caching issues.

= 1.0.17 =
Fix - Fix issue with min_rating parameter for API calls.

= 1.0.16 =
* Fix - Fix excessive health status checks with store ID is not set.

= 1.0.15 =
* New - Added [reviewbird_stars] shortcode.
* Fix - Prevent duplicate widget rendering when [reviewbird_widget] shortcode is used
* Fix - Fix issues with ReviewX review import

= 1.0.14 =
* Fix - Add support for ReviewX imports.
* Fix - Unschedule actions on deactivate.

= 1.0.13 =
* Fix - Fix URLs to include organization slug

= 1.0.12 =
* Compatibility updates for WordPress.org submission

== Upgrade Notice ==

= 1.3.8 =
Review widgets now load on stores marked as staging in WordPress.

= 1.3.7 =
Showcases can now show reviews for the product page they are on.

= 1.3.6 =
Faster review widgets: product images now load at a small size.

= 1.3.5 =
Remove the external link icon from the Documentation link on the Plugins screen.

= 1.3.4 =
Improve page loading, product ratings, and review display. Includes bug fixes and performance improvements.

= 1.3.3 =
Restore missing individual review schema and correct store connection links.

= 1.3.2 =
Adds a review notice after 14 days of connected use and updates the WordPress.org listing.

= 1.3.1 =
Adds shared product IDs for Polylang and WPML translations. Fixes translated purchase checks, review imports, and shared rating data. Includes CusRev review titles.

= 1.3.0 =
Adds the Trust Badge and fixes rating resets, connection status caching, and WP Rocket asset handling. Requires WordPress 6.0 or later and PHP 7.4 or later.

= 1.2.1 =
Google Customer Reviews now opens Google's consent window automatically when enabled. Previous prompt settings no longer control its display. Signed email links continue to work.

= 1.2.0 =
Adds Google Customer Reviews prompts and fixes duplicate health jobs. Existing health queues and their logs are cleaned up in the background after upgrade.

= 1.1.4 =
Improves store setup, fixes widget and star rating display on embedded product pages, and updates translations.
