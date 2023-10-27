## Setup Plesk Subscription

* Login to Plesk
* Create the new plesk subscription using the eventual main domain name as the primary domain - even if we don't have access to it yet.
* For TOD Projects, be sure to make the "Subscriber" be Alicia Pritt, Theory One Design - so their reseller level user has access.
* Ideally point staging.mynewsite.org to the server
* If DNS access is not available yet, use staging.mynewsite.sqcdy.com for the staging site

## Install WordPress
* Install WordPress via the Plesk WP Toolkit installer
  * Be sure not to install in a subdirectory
  * Change the title to the client site's name
  * No plugin set
  * username: squarecandy_plesk
  * password: auto generate 
  * email: wordpress@squarecandy.net
  * Open the Database accordion
    * !!! Important: change the database name to the format `wp_clientslug_stage_0000`  where `clientslug` is an easily recognizable abbreviation for the client/site, and `0000` is any random 4 digits.
    * table prefix, username and pass can be left as default
  * Open Auto Updates Settings accordion
    * Update WP? Yes, but only for minor (security) updates
    * Plugins: defined individually, but security updates are autoinstalled
    * Plugins and themes: defined individually
  * Proceed with the install
  * If it offers to install more plugins when it's done, say "no, thanks"
  * Go to Security > Security Measures and update everything. (Why is this not the default in Plesk!!!???)
  * !!! Important: Turn off Search Engine Indexing for staging sites.
  * Turn off wp-cron takeover default setting (only runs every 30 minutes!)
  * Setup SSL Cert: free Let's Encrypt. Both www and non-www is needed for production sites. www is not needed for staging sites. 

## First Login
* Login using the initial admin user you created.  (or use the "Login" button from Plesk)
* Address anything unusual before proceeding

## Setup Scripts
* Add your own public SSH key to the Plesk Subscription
* Login via SSH as the Plesk subscription user
* navigate to the staging site root dir
* run `wp-install`
* Follow the prompts in the script to install what's need for the current project.
* Do a quick check to make sure everything installed correctly
* run `tod-placeholder-content` for TOD projects (if appropriate); Go grab a coffee this will take a while.

## More WP Setup
* You may need to install the SearchWP license manually
* Update SearchWP after this is complete

## Setup External Systems

### EWWW (Image Optimization and CDN)

Setup of this system can be run as part of the `wp-install` command. But in some cases you may want to skip it when you first setup. You can run the process later with the `ewww-install` command. 

The command line script is all really just means to make things that can be done in the GUI more efficient. To do the setup manually:

**EWWW Web GUI**

* Login to https://ewww.io/ (in 1Password shared vault)
* Add a new Subkey under [Keys](https://ewww.io/manage-keys/) - give it a recognizable Label and allow it 2 sites (for staging and prod)
* Add the staging site under [Sites](https://ewww.io/manage-sites/) - as long as the staging url starts with "staging" it will automatically be recognized as a dev site. This means it won't be billed for any bandwidth, but also means you can't use a custom CDN url with it (which is fine for staging as we don't care about SEO or how things look to end users.)
* Add the production domain under Sites as well. Edit the CDN domain and change it to a subdomain that matches the main domain. So for example.com just add cdn.example.com. Use cdn + the primary domain unless there's a conflict or reason not to do that. Once you add the custom domain you will need to add one new CNAME record to the DNS. Please add this if you have access to the DNS. Once this record populates it will show as active in the ewww dashboard.
* Once both sites are setup - click the gear/settings icon next to both the staging and production sites. Make sure that WebP and AVIF are both turned on. (Leave Watermarking and Allow Ahrefs both unchecked). 

**WordPress**

In WordPress, you can add the license key and edit the settings in **Settings > EWWW Image Optimizer**

But the better approach that would be more consistent with the sites that use the the script to setup, would be to just apply all of the settings we need in wp-config.php

```
    # Set the license subkey
    EWWW_SUBKEY=ABCDEFG123  ## The subkey you created on ewww.io above...
    wp config set EWWW_IMAGE_OPTIMIZER_CLOUD_KEY $EWWW_SUBKEY

    # Set our default/preferred EWWW settings
    wp config set EWWW_IMAGE_OPTIMIZER_AVIF_QUALITY 88 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_BACKGROUND_OPTIMIZATION 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_BACKUP_FILES local
    wp config set EWWW_IMAGE_OPTIMIZER_DISABLE_EDITOR true --raw
    wp config set EWWW_IMAGE_OPTIMIZER_DISABLE_PNGOUT 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_DISABLE_SVGCLEANER 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_DISMISS_REVIEW_NOTICE 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_EXACTDN 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_EXACTDN_PLAN_ID 2 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_EXACTDN_VERIFIED 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_EXACTDN_VERIFY_METHOD -1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_FORCE_GIF2WEBP 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_GIF_LEVEL 10 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_GIF_TO_PNG 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_JPG_LEVEL 20 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_JPG_QUALITY 88 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_LOCAL_MODE 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_METADATA_REMOVE 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_PDF_LEVEL 0 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_PNGOUT_LEVEL 2 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_PNG_LEVEL 20 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_SHARPEN 1 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_SVG_LEVEL 0 --raw
    wp config set EWWW_IMAGE_OPTIMIZER_WEBP_QUALITY 88 --raw
```

Remember to prime the global CDN cache by visiting the pages before running any speed tests or even just inspecting the site manually/intuitively for speed. The first time each image file ever gets hit, it will need to generate the AVIF and WebP versions and the compressed JPG versions on the fly, so it will be very slow compared to your existing images. But once they are generated and propagate throughout the network it will result in substantial performance gains.

### AWS: SES (Transactional Email) & S3 (Backup)

### Fathom (Analytics)

### Cloudflare (DNS, Security, ProxyServer)