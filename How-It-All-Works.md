The main index.html file lets you choose to create an ORCID or link an existing one.
These go to **app/create.php** & **app/link.php**

**app/** is Shibboleth-protected, so the pages there will have access to your
Shibboleth credentials.  These are used to lookup your info in LDAP.

## ORCID-webapp structure:
* **index.html**            homepage & choose create or link
* **claimed.php**          called by orcid server when user uses orcid first time -out of Shibboleth
* **app/**
  * **index.html**       redirect to top
  *       **_config.php**      parameters & log functions
  *       **callback.php**     page to go to after link success
  *       **create.php**       user confirm data to create
  *       **create_done.php**  use create data, POST to ORCID, add info to IDM & report results
  *       **link.php**         link user with their existing orcid, goto callback.php after

## create a new ORCID
The create.php page displays the info that will be submitted to ORCID.
When you click 'submit to orcid' the info goes to our app/create_done.php
file, which creates an XML file with your info & uses PHP's CURL functions
to submit the data to orcid.   Results are logged & displayed.
create_done.php contains a function 'add_to_IDM', which calls an external program
with the campus ID and ORCID ID as parameters -- this is where you add your program
to add the new information to your campus system.

## logging that the record is claimed
 The new record is also given a 'webhook' URL that is called when the user claims
the record -- this is just a URL on our server that the ORCID server calls.
It is a php program which simply logs the fact that the user claimed the record -- NOTE:
this webhook page needs to exist _OUTSIDE_ the Shibboleth-protected app since it is
being called by ORCID's server at the time of the claim - possibly days from now.
This is setup in _config.php, so you'll want to change the line
> define('WEBAPP_LOCATION', 'orcid.university.edu');

to the server (and path if necessary) of your app.
That will update the claim URL since it is defined as
>   define('CLAIM_WEBHOOK', 'http://'.WEBAPP_LOCATION.'/claimed.php?orcid=');

## link an existing ORCID to your IDM system
  **app/link.php** uses your Shibboleth credentials to get your LDAP info.
 linking is a bit trickier, since it requires you to then login at ORCID
 to get your ORCID info.  This is done by specifying a callback URL
 in the ORCID login form so control  comes back to our app from ORCID after login.
 Note: **_This URL needs to be registered with your app credentials_** at ORCID,
 because they won't redirect to just any old URL.
>  [ Redirect URI 1 at https://orcid.org/content/register-client-application-sandbox  ]

 In our case it goes to **app/callback.php**, which just logs the ORCID ID & Shib credentials
 and adds them to the campus identity management system using an external program.

## Configuration
 In an attempt to clean things up a bit, I tried moving most of the
configuration variables to **app/_config.php** -- most importantly, your ORCID credentials go there.
This simplifies things since the whole system now uses the same parameters & the whole system is
either using the sandbox or not.  (prevents you from creating fake 'real' ORCID IDs.)
So once you have your sandbox credentials in there you can start using the app.

