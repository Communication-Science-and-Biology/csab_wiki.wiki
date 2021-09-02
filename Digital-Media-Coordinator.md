# Digital Media Coordinator

This document provides information to help the Digital Media Coordinator keep track of the ICA CSaB online presence.

## DNS, Web Hosting, and CMS

The CSaB website URL is registered through [Strato](https://www.strato-hosting.co.uk/) and is donated by [Rene Weber](https://www.comm.ucsb.edu/people/rene-weber) of the [Media Neuroscience Lab](https://www.medianeuroscience.org/). If there is a DNS issue, please contact Rene Weber.

Our website is hosted using [Rochen](https://www.rochen.com/) and is donated by [Richard Huskey](https://communication.ucdavis.edu/people/rwhuskey) of the [Cognitive Communication Science Lab](https://cogcommscience.com/). If there is a host issue, please contact Richard Huskey.

The [CSaB website](https://commscience.org/) uses the [WordPress](https://WordPress.com/) CMS. To login, navigate to https://commscience.org/wp-admin and enter your credentials.

The website's back-end is managed via cPanel. To login, navigate to https://us514.directrouter.com:2083/ and enter your credentials. If you get blocked, try: http://commscience.org/cpanel

## Social Media

CSaB has a twitter account [@ICA_CSaB](https://twitter.com/ICA_CSaB). The current Digital Media Coordinator maintains the credentials for this account.

## Slack

CSaB uses Slack for messaging (icacsab.slack.com). To request Slack access, email info@commscience.org.

## GitHub

CSaB maintains a GitHub organization https://github.com/Communication-Science-and-Biology. To be added, email info@commscience.org.

## Gmail

CSaB maintains a Gmail account icacsab@Gmail.com. This account has a few functions:
* Maintain daily backups of the CSaB WordPress database, which is managed by the WP Database Backup plugin (see Plugins Section, below) 
* Receive social media updates and notifications

The reason for this Gmail address is simple. Storage is large (currently 15GB for free) and we don't want to use up expensive (and comparatively smaller) storage on our web-host. Should you need to recover the Gmail account, the recovery address is gmailrecovery@commscience.org. You can access this from cPanel (see cPanel section, below). Alternatively, you can use a recovery phone number, which is currently set to Prateekshit Pandey's cell phone.

If you create a service that sends lots of data via email (e.g., a social media account, some sort of backup service), please use the CSaB Gmail account.

## cPanel

Rochen (web host) uses cPanel to manage the CSaB website. This manages the CSaB WordPress database, emails, email forwarding, and so on. You probably won't use cPanel much. Here are some examples of when you will need cPanel (NB: text before the colon is what the service is called on cPanel):
* Email Accounts: You want to create a new email address with the @commscience.org domain
* Email Accounts: You want to check messages for an email account (e.g., get the recovery code for the CSaB Gmail account)
* Forwarders: You want to have an email directed to the @commscience.org domain forwarded to other users (e.g., forward info@commscience.org to current officers)
* Lets Encrypt SSL: You want to manage the website's SSL certificate. This is already configured and you don't need to do anything here unless it breaks since this is handled through the host (Richard)
* Databases: You want to migrate the site to a web new host. Or, you need to recover the site from a backup. In both cases, it is probably a good idea to open a ticket through the web host, who can assist in this process.

## WordPress Theme and Plugins

CSaB uses the WordPress CMS. Every so often, it is a good idea to log into the CMS and check for updates to WordPress, plugins, or translations. Keeping these up-to-date helps the site run securely and smoothly. Automatic updates are turned off because Richard was a control freak when he served as Digital Media Coordinator. Future officers in this role may be more permissive. CSaB uses a number of WordPress plugins.

The CSaB website uses the [Neve](https://themeisle.com/themes/neve/) theme for WordPress. This is a modern version of the [Zerif Lite](https://themeisle.com/themes/zelle-lite/) which is no longer supported. Neve is more responsive, works better on mobile devices, has better security features, and enables modern WordPress features. Neve also lets us maintain the visual look-and-feel of Zerif Lite, so that returning users can easily find content on the site.


Below is a brief list of the plugins and what they do:
* Akismet Anti-Spam: As the name implies, this is an anti-spam plugin. It doesn't do too much right now given that comments are disabled, but if comments become enabled, Akismet is a GREAT tool.
* Elementor: This is part of our WordPress theme. Without Elementor, the theme doesn't work
* Google Analytics Dashboard for WP (GADWP): Shows basic website usage statistics. More details are available on [Google Analytics](https://analytics.google.com/analytics/)
* iframe: Helps with some visual styling, makes it possible to embed things like Juputer Notebooks into a web-page
* Jetpack by WordPress.com: All in one-plugin. Includes the most basic features you need to run a website safely, securely, and efficiently
* Really Simple SSL: Manages the SSL certificate for the CSaB website
* Sucuri Security - Auditing, Malware Scanner and Hardening: Helps prevent brute-force attacks (the site gets plenty). Sends email notifications when users login, or change settings. Helps detect if unwanted changes have been applied to the site, or if someone has hacked into the site
* WP Database Backup: Daily backups of the WordPress database. These are sent to the CSaB Gmail account. You only really need this if you have to recover the site. It is also good practice to make a backup of the database before making major changes to the website
* WP Responsive Recent Post Slider/Carousel: Manages the "news" section on the CSaB homepage
* WP Super Cache: In the off chance that CSaB goes viral, this helps keep the site up during increased traffic loads
* WP-Optimize - Clean, Compress, Cache: General housekeeping utility for the site. Clears old data from the database, can slightly increase site performance
