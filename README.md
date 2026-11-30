# Really Simple Disable Comments

[![WordPress](https://img.shields.io/wordpress/v/really-simple-disable-comments.svg)](https://wordpress.org/plugins/really-simple-disable-comments/)
[![PHP](https://img.shields.io/badge/php-%3E%3D7.4-8892BF.svg)](https://php.net/)
[![License](https://img.shields.io/badge/license-GPL--2.0%2B-blue.svg)](https://www.gnu.org/licenses/gpl-2.0.html)

Effortlessly disable all comments and trackback functionality across your entire WordPress site by activating this plugin.

## Description

Really Simple Disable Comments is a lightweight plugin that completely disables WordPress comments functionality with a single activation. No configuration needed!

### Features

* Disables comments on all post types
* Removes comment-related UI elements
* Disables trackbacks and pingbacks
* Blocks direct comment submission to wp-comments-post.php (403 response)
* Blocks the comment REST API endpoints (/wp/v2/comments), while keeping editorial comments working: Notes (WordPress 6.9+) and their Reactions (WordPress 7.2+)
* Stops comment blocks rendering at all on block themes, so comment text never reaches the page source
* Disables comment feeds and removes their autodiscovery links
* Disables XML-RPC pingback methods
* Strips X-Pingback response header
* Removes comment-related admin menu items and dashboard widgets
* Hides comment counts from dashboard "At a Glance" widget
* Hides "Recent Comments" section from dashboard Activity widget
* Disables all comment-related Gutenberg blocks
* Clean and efficient code with no settings required

### What Gets Disabled?

* Comment forms and displays
* Direct comment submission via wp-comments-post.php
* Comment REST API reads and writes (/wp/v2/comments), except Notes and Reactions from logged-in users
* Comment block output on block themes (markup is removed, not just hidden)
* Comment feeds (/comments/feed/ and per-post comment feeds) and their `<head>` links
* XML-RPC pingback methods
* X-Pingback response header
* Admin menu items and dashboard widgets
* Comment-related Gutenberg blocks
* Trackbacks and pingbacks
* Comment-related UI elements in themes

### Developer Friendly

The plugin includes various filters and actions for developers to customize its behavior:

* `rsdc_post_type` - Filter the post type before removing comment support
* `rsdc_comments_status` - Filter the comments status
* `rsdc_hide_existing_comments` - Filter the hidden comments array
* `rsdc_hide_ui_styles` - Filter the CSS used to hide comment UI elements
* `rsdc_block_editor_settings` - Filter the block editor settings
* `rsdc_allowed_blocks` - Filter the allowed Gutenberg blocks
* `rsdc_block_comment_submission` - Control whether direct comment submission is blocked (return false to allow)
* `rsdc_rest_endpoints` - Filter the REST endpoints array during REST bootstrap (comment endpoints are only unset when `rsdc_allow_editorial_notes` returns false)
* `rsdc_xmlrpc_methods` - Filter the XML-RPC methods array after pingback methods are removed
* `rsdc_rest_post_response` - Filter the normalized WP_REST_Response for post objects
* `rsdc_allow_editorial_notes` - Return false to unregister the comment REST routes entirely, as in 0.4.0 (also disables Notes and Reactions)
* `rsdc_disable_comment_feeds` - Return false to leave comment feeds and their autodiscovery links alone
* `rsdc_disable_comment_block_output` - Return false to let comment-related blocks render their markup again
* `rsdc_comment_block_types` - Filter the list of comment-related block types the plugin hides and suppresses (register it on `plugins_loaded` so it applies before the first lookup)

## Installation

1. Upload the plugin files to the `/wp-content/plugins/really-simple-disable-comments` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress
3. That's it! No configuration needed.

## Frequently Asked Questions

### Does this plugin remove existing comments?

No, this plugin only hides existing comments and prevents new comments. It does not delete any data from your database.

### Will this plugin disable comments on specific post types only?

No, this plugin is designed to completely disable comments across all post types for simplicity.

### Does this affect my site's performance?

No, the plugin is very lightweight and only adds the necessary hooks to disable comment functionality.

### Does this break Notes?

No. Notes (WordPress 6.9+) are private annotations collaborators leave on a post, and Reactions (WordPress 7.2+) are emoji responses to those Notes. WordPress serves both over the same REST route as public comments. The plugin keeps that route open to logged-in users for Notes and Reactions only, so they keep working while public comment data stays blocked. Use the `rsdc_allow_editorial_notes` filter to turn both off. The route itself stays registered, so it is still listed at `/wp-json/wp/v2` and still answers `OPTIONS` with the comment schema. Every other request, including logged-out requests and requests the user is not allowed to make, gets the same `404 rest_no_route`, so asking for a single comment no longer reveals whether a Note with that ID exists.

### What happens to my comment feeds?

`/comments/feed/` and per-post comment feeds return 404, and their autodiscovery links are removed from the page head. Anyone still subscribed to a comment feed will stop receiving it. Your main content feed at `/feed/` is untouched. Use the `rsdc_disable_comment_feeds` filter to keep comment feeds enabled.

### My theme's comment markup used to be in the page source. Where did it go?

On block themes the plugin now stops comment blocks producing output at all, rather than only hiding them with CSS. Commenter names, comment text and avatar URLs no longer ship with the page, so scrapers and crawlers cannot read them. Use the `rsdc_disable_comment_block_output` filter to restore the old behavior.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for detailed version history and release notes.

## License

This project is licensed under the GPL v2 or later - see the [LICENSE](LICENSE) file for details.

## Author

[NEXTFLY® Web Design](https://www.nextflywebdesign.com/)
