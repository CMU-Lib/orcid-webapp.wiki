START BY

1) getting your sandbox credentials
  At https://orcid.org/content/register-client-application-sandbox
  Everything is pretty straightforward except the "OAuth2 redirect_uris or callback URLs"
 For this app, there is only one needed, the callback after linking
 This will be '**https://{webapp-location}/app/callback.php**'

_(you can hide the .php by creating an alias in your webserver if you like)_


2) EDITING app/_config.php ***
>ORCID_PRODUCTION = false means the system will use the ORCID sandbox, so you
don't have to worry about making a mess of things.  the default.

>DEBUG = true will print a bunch of debugging info before the page renders.

To get started, you need to put your sandbox credentials in:
>} else {  //sandbox credentials:                                                                     
> define('OAUTH_CLIENT_ID', 'XXXX-XXXX-XXXX-XXXX');                                              
> define('OAUTH_CLIENT_SECRET', 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'); 

and your WEBAPP_LOCATION
>define('WEBAPP_LOCATION', 'orcid.university.edu/path/to/the/location');




Shibboleth is now optional for testing, and it will use 'fake_name@university.edu' if
it is being run outside of a Shibboleth environment.

LDAP is also be optional, and fake values will be used for that, too.

_Note: Shib & LDAP are optional ONLY_ if the system is **NOT in ORCID_PRODUCTION mode**.

So you should be able to just drop these files  on a webserver, add your sandbox credentials,
set the WEBAPP_LOCATION & start playing with it.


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

