=== Quote Blocks ===
Contributors:      abditsori
Tags:              quote, quote block, quotation, verse, highlight
Requires at least: 6.5
Tested up to:      7.2
Stable tag:        1.2.1
License:           GPL-2.0-or-later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html

This plugin allows you create a visually appealing Quote blocks and can be used to quote people, books, scriptures etc.

== Description ==

Elevate your content with our powerful and versatile WordPress plugin that revolutionizes the way you showcase quotes. The Ultimate Quote Blocks Plugin brings you a seamless experience in crafting stunning quote blocks, all within the intuitive Gutenberg editor.

Unleash your creativity with over 20+ finely-tuned settings per block, allowing you to effortlessly customize the look, feel, and layout of your quotes. Tailor each quote block to match your website's style and captivate your audience's attention. Whether you're a blogger, content marketer, or business owner, our plugin is designed to enhance your content's visual impact.

**Fonts and Third Party Services**
Fonts come from the WordPress Font Library (Appearance → Fonts, or Styles → Typography in the Site Editor). Google Fonts installed there are copied to and served from your own site, so visitors' browsers do not contact Google.

Quotes created with version 0.1.0 may use a Google font picked with the old font picker. Until that font is installed in the Font Library, the plugin keeps loading it from the Google Fonts Web API for those quotes only. In that case visitors' browsers send Google (1) their IP address, (2) the requested URL and (3) HTTP headers such as the user agent and referrer.

Terms of Service: https://developers.google.com/fonts/terms

**Key Features:**

* Sleek Design Options: Access a plethora of design options to fine-tune your quotes. From fonts and colors to border styles and backgrounds, create a visually appealing quote block that resonates with your brand identity.
* Responsive Layouts: Ensure your quotes look stunning on any device with our responsive layout settings. Choose from various layouts to optimize the appearance of your quotes across desktops, tablets, and smartphones.
* Advanced Typography: Empower your quotes with a wide range of typography settings. Pick any font from the WordPress Font Library, including Google Fonts served from your own site, and customize weights, sizes, line heights, and letter spacing to achieve the perfect visual balance.
* Copy to Clipboard: Optionally add a "Copy quote" button so readers can copy the quote and citation in one click. Built on the WordPress Interactivity API, so the script only loads on pages that use it.
* Versatile Block Alignment: Align your quotes to suit your content's layout. Opt for left, right, center, or full-width alignments for a seamless blend within your pages.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/wp-quote-blocks` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Optional: install fonts from Appearance → Fonts (or Styles → Typography in the Site Editor) to use them in your quotes.

== Screenshots ==

1. Style-1
2. Style-2
3. Style-3
4. Style-4
5. Style-5
6. Block toolbar options
7. Edit page (2)
8. Edit page (3)
9. Edit page (4)
10. Different styles in one page

== Changelog ==

= 1.2.1 =
* Compatibility: Tested with WordPress 7.2.

= 1.2 =
* Improvement: The plugin now appears as "Quote Blocks" in the plugin directory and admin screens.
* Fix: Corrected the text domain to "quote-blocks" so translations load as expected.

= 1.0 =
* New: Fonts come from the WordPress Font Library through the core typography controls. Google Fonts are served from your own site and no Google API key is needed.
* New: Optional "Copy quote" button powered by the Interactivity API.
* Improvement: Style controls moved to the block's Styles tab, inside the core Typography, Color, Dimensions and Borders panels, with Reset all support.
* Fix: Icon margin and padding controls showed the quote's values.
* Removed: The Google API key settings page.
* Compatibility: Existing quotes are migrated automatically. Their fonts keep loading from Google until installed in the Font Library.
* Requires WordPress 6.5 or later.

= 0.1.0 =
* Initial release.
