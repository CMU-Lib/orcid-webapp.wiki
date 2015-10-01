## Getting Started

1) getting your sandbox credentials
  At https://orcid.org/content/register-client-application-sandbox
  Everything is pretty straightforward except the "OAuth2 redirect_uris or callback URLs"
 For this app, there is only one needed, the callback after linking
 This will be '**https://{webapp-location}/app/callback.php**'

_(you can hide the .php by creating an alias in your webserver if you like)_


2) EDIT **app/_config.php** ***
>ORCID_PRODUCTION = false means the system will use the ORCID sandbox, so you
don't have to worry about making a mess of things.  the default.

>DEBUG = true will print a bunch of debugging info before the page renders.

To get started, you need to put your sandbox credentials in:
>} else {  //sandbox credentials:                                                                     
> define('OAUTH_CLIENT_ID', 'XXXX-XXXX-XXXX-XXXX');                                              
> define('OAUTH_CLIENT_SECRET', 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'); 

and your WEBAPP_LOCATION, the server and path to this webapp
>define('WEBAPP_LOCATION', 'orcid.university.edu/path/to/the/location');




Shibboleth is now optional for testing, and it will use 'fake_name@university.edu' if
it is being run outside of a Shibboleth environment.

LDAP is also be optional, and fake values will be used for that, too.

_Note: Shib & LDAP are optional ONLY_ if the system is **NOT in ORCID_PRODUCTION mode**.

So you should be able to just drop these files  on a webserver, add your sandbox credentials,
set the WEBAPP_LOCATION & start playing with it.

## Testing
### Create a new ORCID ID
1. click 'Create My ORCID'
2. on the create page, look for the orange warning bars to ensure you are in sandbox mmode
3. click the 'View your confirmation e-mail here' link to open mailinator.com in a new window
4. click 'Submit to ORCID' to create the new ORCID ID for Fake User
5. check for new e-mail from claim@notify.orcid.org in your mailinator window. may take a minute or so.
6. click the link in the e-mail to sandbox.orcid.org to claim your new ID
7. at sandbox.orcid.org, create a new password, accept the Terms, and click 'CLAIM'
8. check /tmp/orcid_created.txt to see the new ORCID ID and person who created it (fake_user)
9. check /tmp/idm_log.txt to see if the info was added to your Identity Management System
  * spoiler alert: it wasn't. you need to put a program at /usr/local/bin/add-orcid to do that
10. in 5-10 minutes, check the /tmp/orcid_claimed.txt file to see if orcid.org notified you of the claim.

###Link an Existing ORCID ID 
1.  copy the ORCID ID that was just created above.
2. click the 'Provide Existing ORCID' link (this will require authentication later)
3. click 'Login to ORCID' 
4. on the sandbox.orcid.org site, use the ORCID ID you just created & password to login
   It will tell you that your webapp would like to 'Read your ORCID record'
5. click 'Authorize'
6. You should be directed back to the app/callback.php file in your app (if you properly specified it when you created your sandbox credentials)
7. check /tmp/orcid_linked.txt to see that the info about the linking was logged
8. check /tmp/idm_log.txt to see if the info was added to your Identity Management System
  * spoiler alert: it wasn't. you need to put a program at /usr/local/bin/add-orcid to do that

### Next Steps
If that all works, you just need to 
* add authentication to the app directory (we use Shibboleth)
* configure to use your LDAP server in app/_config.php
* fix create_done.php & link.php to get the required info from your LDAP server
* create your /usr/local/bin/add-orcid to add the info to your Identity Management System
* test
* get production credentials & put it in production mode


## OUR CONFIGURATION
We're running on Red Hat 6.5   using PHP 5.3.3
A few extra PHP modules were added in addition to the standard PHP distribution:
curl, ldap, openssl & xml.  and their dependencies.
The complete list of modules in our PHP setup (php -m) is:
[PHP Modules]
 bz2 calendar Core ctype curl date dom ereg exif fileinfo filter ftp
 gd gettext gmp hash iconv json ldap libxml openssl pcntl pcre PDO
 pdo_sqlite Phar readline Reflection session shmop SimpleXML sockets
 SPL sqlite3 standard tokenizer wddx xml xmlreader xmlwriter xsl zip zlib

