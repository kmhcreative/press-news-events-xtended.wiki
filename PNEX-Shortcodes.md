# PNEX
### Press, News, Events Xtended

This is my modified version of the "[Press, News, Events](https://wordpress.org/plugins/press-news-events/)" plugin for WordPress.  The original hasn't been updated in over 2 years and under WP 4.3 throws a bunch of errors.  My "extended" version fixes all of that (tested compatible on WP 4.3.1) AND it adds custom taxonomies so you can categorize, organize, and filter your Press Releases, News, and Events however you like.

For example, create categories for "Radio, Television, Newspapers, Appearances, Interviews, Seminars" and so on.  PNEX uses custom post types, which means they wouldn't show up in archive searches by category or tag even if they supported that.  So they get their OWN custom categories.

On activation the plugin will also automatically create a page titled "PR News & Events" (you can change the title) which is pre-loaded with the shortcodes to display ten PNEX posts and links for filtering PNEX posts by whatever PR categories you've defined.

### Upgrade Notice

If you are already using the original "Press, News, Events" plugin you can safely upgrade to the PNEX plugin.  It doesn't alter any of the original plugin's options.  Unless you are using "[Github Updater](https://github.com/afragen/github-updater)" you won't get auto-updates for this version of the plugin, as it is not (yet) available in the official WordPress plugins directory.


## Get PR Shortcode:
	
`[getpr type="press-release" totalposts="3" category="interview" thumbnail="true" content="full" meta="true" ]`
	
Inserts a list of the Press, News & Events posts into another page or post.  Parameters:

* **type** 	= _press-release_ | _news_ | _event_ (if omitted shows all three)
* **class_name** = optional class to apply to post
* **totalposts** = number of posts to display (omit to show all of them)
* **category**   = comma-separated list of PR Category slugs to show (omit to show from all)
* **thumbnail**  = _true_ | _false_ (show post thumbnail or not?)
* **content**
  * _link_ | (title as link)
  * _excerpt_ | (standard wp excerpt text)
  * _full_ | (full post content)
  * _140_ | (character limit of excerpt, no title or link)
* **meta**	= _true_ | _false_ (display meta information too?)
* **date**	= _true_ | _false_ (display date under title?)
* **orderby** = any legal orderby parameter (default is 'post_date')
		
## PR Filter Links Shortcode (requires WordPress 3.1 or later):
	
`[pr_filter type="news" category="radio,television,print" advanced="false"]`
	
By default it shows a horizontal list of links that let a user filter PR posts by a specific category.
	
* **type** = (optional) limit results returned to ONE of the post-types (press-release, news, event)
* **category** = (optional) comma-separated list of specific PR Category slugs to show, omit to show all of them.
* **exclude** = (optional) comma-separated list of specific PR Category slugs to exclude (over-rides category) if you include "children" in the list only top-level PR categories are displayed.
* **advanced** = (optional)
  * _"false"_ - shows links to filter by one PR category
  * _"true"_ - shows advanced search with checkboxes
  * _"expand"_ - advanced search that expands/collapases on click