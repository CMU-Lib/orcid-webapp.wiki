# orcid-webapp wiki

 Web application to create or link ORCID accounts with campus identity management system.

 -PHP and HTML files
 -PHP curl library needs to be installed -- used to send/get info from ORCID
 -Shibboleth protects app pages
 -uses Shib credentials to lookup user in LDAP
 -check user [we don't register undergrad students for FERPA reasons. ]
             [also, check if user already has an ORCID in campus LDAP]
 - create XML file based on user info from LDAP.
   this is currently VERY minimal - you can add fields easily.
  (allow user to confirm/choose info  e.g. multiple names)
   - XML includes callback URL to tell us when user claims record
 - PHP curl module to POST XML file to create new user
 - log everything

 -after creation, get ORCID ID# from reply & add to campus identity management (IDM) system for user
    - external perl program w/ stomp module to create message & add to idm Apache ActiveMQ queue
     (this program is not included here.  You probably do things differently anyway)

 - for testing, mailinator.com addresses generated for sandbox -
    orcid specifies this as only supported test mail service.
    When testing, we use app-generated e-mail address based on date/time
    so ORCID sandbox doesn't complain that the user already exists.
