## Setup Plesk Subscription

* Login to Plesk
* For TOD Projects, be sure to make the "Subscriber" be Alicia Pritt, Theory One Design - so their reseller level user has access.
  (to do this, click Resellers in the sidebar, then click "log in as reseller" beside Alicia Pritt before creating the subscription. Switch back to the usual admin user after creating the subscription so you have access to all other settings.)
* Go to Subscriptions > Add Subscription and choose "Blank Website"
* Enter the eventual main domain name as the "Registered domain name" - even if we don't have access to it yet.
* Important: Click "Additional subscription settings" and edit the system user (remove any additional characters Plesk added), usually to the domain without the suffix. (Seems like this can't be changed after creating the subscription)

* Set up the staging site: go to the newly created subscription page in Plesk, and click "Add Domain". Enter the staging url in "Registered domain name".

* Ideally point staging.mynewsite.org to the server
* If DNS access is not available yet, use staging.mynewsite.sqcdy.com for the staging site

## Install WordPress
* Install WordPress via the Plesk WP Toolkit installer (Click "Wordpress" in the sidebar and then the "Install" button)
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
    (? Go to Security > Security Measures, check all boxes, and click "Secure", then select "All" and click "Secure" ?)
  * !!! Important: Turn off Search Engine Indexing for staging sites.
  * Turn off wp-cron takeover default setting (only runs every 30 minutes!)
  * Setup SSL Cert: free Let's Encrypt. Both www and non-www is needed for production sites. www is not needed for staging sites. 
    (? may need to adjust the email address on this if it's a TOD site? should probably be support@squarecandy.net)
## Custom Cron Setup

In the WP Toolkit interface in Plesk

  * First, go to the settings icon under cron takeover and turn OFF "Create a replacement task when takeover is initiated"
  * Next, turn ON the "Take over wp-cron.php" toggle
  * Must be done in this order so the not-so-useful default cronjob is not added

From the Subscription home for the site go to Scheduled Tasks (upper right)

Enter one cron task for the production site (might as well set this up now even if it won't do anything yet)

* Add Task
* Run a Command
* `cd ~/httpdocs && /usr/local/bin/wp cron event run --due-now`  
* Run: Cron Style
* `*/3 * * * *`

Then repeat for the staging site:

* Add Task
* Run a Command
* `cd ~/staging.example.com && /usr/local/bin/wp cron event run --due-now`  
* Run: Cron Style
* `*/5 * * * *`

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

## Setup External Systems & Plugins

* [EWWW (Image Optimization and CDN)](https://github.com/squarecandy/developer-guidelines/wiki/05.1-EWWW-Image-Optimizer)
* [AWS: SES (Transactional Email)](https://github.com/squarecandy/developer-guidelines/wiki/05.2-AWS-%E2%80%90-SES-&-S3#aws-ses-transactional-email)
* [AWS: S3 (Backup)](https://github.com/squarecandy/developer-guidelines/wiki/05.2-AWS-%E2%80%90-SES-&-S3#aws-s3-backup)
* [Fathom (Analytics)](https://github.com/squarecandy/developer-guidelines/wiki/05.4-Fathom-Analytics)
* Cloudflare (DNS, Security, ProxyServer)
* Google Search Console
* SearchWP
* SEOPress
