# Digital Media Coordinator

This document provides information to help the Digital Media Coordinator keep track of the ICA CSaB online presence.

## DNS, Web Hosting, and CMS

The CSaB website URL is registered through [Strato](https://www.strato-hosting.co.uk/) and is donated by [Rene Weber](https://www.comm.ucsb.edu/people/rene-weber) of the [Media Neuroscience Lab](https://www.medianeuroscience.org/). If there is a DNS issue, please contact Rene Weber.

Our website is hosted using [Rochen](https://www.rochen.com/) and is donated by [Richard Huskey](https://communication.ucdavis.edu/people/rwhuskey) of the [Cognitive Communication Science Lab](https://cogcommscience.com/). If there is a host issue, please contact Richard Huskey.

The [CSaB website](https://commscience.org/) uses the [Wordpress](https://wordpress.com/) CMS. To login, navigate to https://commscience.org/wp-admin and enter your credentials.

The website's backend is managed via cPanel. To login, navigate to https://us514.directrouter.com:2083/ and enter your credentials.

## Social Media

CSaB has a twitter account [@ICA_CSaB](https://twitter.com/ICA_CSaB). The current Digital Media Coordinator maintains the credentials for this account.

## GitHub

CSaB maintains a GitHub organization https://github.com/Communication-Science-and-Biology. To be added, email info@commscience.org.

## GMail

CSaB maintains a GMail account icacsab@gmail.com. This account has a few functions:
* Maintain daily backups of the CSaB Wordpress database, which is managed by the WP Database Backup plugin (see Plugins Section, below) 
* Receive social media updates and notifications

The reason for this gmail address is simple. Storage is large (currently 15GB for free) and we don't want to use up expensive (and comparatively smaller) storage on our web-host. Should you need to recover the gmail account, the recovery address is gmailrecovery@commscience.org. You can access this from cPanel (see cPanel section, below).

If you create a service that sends lots of data via email (e.g., a social media account, some sort of backup service), please use the CSaB GMail account.

## cPanel

Rochen (web host) uses cPanel to manage the CSaB website. This manages the CSaB Wordpress database, emails, email forwarding, and so on. You probably won't use cPanel much. Here are some examples of when you will need cPanel (NB: text before the colon is what the service is called on cPanel):
*Email Accounts: You want to create a new email address with the @commscience.org domain
*Email Accounts: You want to check messages for an email account (e.g., get the recovery code for the CSaB GMail account)
*Forwarders: You want to have an email directed to the @commscience.org domain forwarded to other users (e.g., forward info@commscience.org to current officers)
*Lets Encrypt SSL: You want to manage the website's SSL certificate. This is already configured and you don't need to do anything here unless it breaks since this is handled through the host (Richard)
*Databases: You want to migrate the site to a web new host. Or, you need to recover the site from a backup. In both cases, it is probably a good idea to open a ticket through the web host, who can assist in this process.

## WordPress Theme and Plugins

CSaB uses the Wordpress CMS. Every so often, it is a good idea to log into the CMS and check for updates to Wordpress, plugins, or translations. Keeping these up-to-date helps the site run securely and smoothly. Automatic updates are turned off becuase Richard was a control freak when he served as Digital Media Coordinator. Future officers in this role may be more permissive. CSaB uses a number of Wordpress plugins.

The CSaB website uses the [Neve](https://themeisle.com/themes/neve/) theme for Wordpress. This is a modern version of the [Zerif Lite](https://themeisle.com/themes/zelle-lite/) which is no longer supported. Neve is more responsive, works better on mobile devices, has better security features, and enables modern Wordpress features. Neve also lets us maintain the visual look-and-feel of Zerif Lite, so that returning users can esaily find content on the site.


Below is a brief list of the plugins and what they do:
*Akismet Anti-Spam: As the name implies, this is an anti-spam plugin. It doesn't do too much right now given that comments are disabled, but if comments become enabled, Akismet is a GREAT tool.
*Elementor: This is part of our Wordpress theme. Without Elementor, the theme doesn't work
*Google Analytics Dashboard for WP (GADWP): Shows basic website usage statistics. More details are available on [Google Analytics]*https://analytics.google.com/analytics/)
*iframe: Helps with some visual styling, makes it possible to embed things like Juputer Notebooks into a webpage
*Jetpack by WordPress.com: All in one-plugin. Includes the most basic features you need to run a website safely, securely, and efficiently
* Really Simple SSL: Manages the SSL certificate for the CSaB website
*Sucuri Security - Auditing, Malware Scanner and Hardening: Helps prevent bruteforce attacks (the site gets plenty). Sends email notifications when users login, or change settings. Helps detect if unwanted changes have been applied to the site, or if someone has hacked into the site
*WP Database Backup: Daily backups of the Wordpress database. These are sent to the CSaB GMail account. You only really need this if you have to recover the site. It is also good practice to make a backup of the databse before making major changes to the website
*WP Responsive Recent Post Slider/Carousel: Manages the "news" section on the CSaB homepage
*WP Super Cache: In the off chance that CSaB goes viral, this helps keep the site up during increased traffic loads
*WP-Optimize - Clean, Compress, Cache: General housekeeping utility for the site. Clears old data from the database, can slightly increase site performance
