## Child Themes vs. Custom Themes

Child Themes of `squarecandy` and `theoryone` will have the upgrade path code in the parent theme. And should not need to load any new CSS or JS files.

Standalone projects and custom themes will need to add the code found here:
https://github.com/squarecandy/squarecandy/blob/feature/fa6/inc/fontawesome6.php

... or for a custom project you can just permanently dequeue `squarecandy-fontawesome` and enqueue `squarecandy-fontawesome6` without checking for the ACF FA settings as we will have more control of when and how the upgrade happens for a single site.

## Editing the WordPress Settings

* ACF > FontAwesome Settings
* Switch to v6
* Enable compatibility mode
* Enter the api token (can be found here: https://fontawesome.com/account )
* you must save **twice** before the list of kits will appear
* select the `squarecandy-legacy` kit that's in "font" delivery mode that works with the ACF field inline sample icons. (However, the `squarecandy` kit in SVG mode should be loaded on the front end.)

## Confirm Child Theme Compatibility

Check the child theme and adjust CSS as needed for compatibility with the new system.

Searching for "fa-" within the theme code is a good way to identify the spots that needs to be inspected to see if there are issues.

Things that are more standard usage like `<button><i class="fa fa-youtube"></i> YouTube</button>` should work fine. More unusual uses like `<button class="fa fa-youtube"><span>YouTube</span></button>` will likely need both minor markup and CSS edits.

Anything implemented with `font-family: FontAwesome` and unicode chars like `content: "\f10d";` will definitely need to be manually upgraded. Consider using inline SVG code in cases where it's hard to modify the markup:
* https://stackoverflow.com/a/21626701/947370  
* https://fontawesome.com/icons  
* https://www.base64encode.org/  
Example:  
* https://github.com/squarecandy/squarecandy-davidtlittle/commit/e3c92ffff811fee2b9939d012a1e71b7e54eee53  
