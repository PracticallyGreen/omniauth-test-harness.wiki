Old process for testing saml using this repository - 

1. Create folder in Dropbox for clients
  * create `Practically Green Client Materials/BrandName/engineering/brandname-saml.txt`, use previous clients as example.
  * file must contain contact info of business contact and IT contacts (names, emails, and phone numbers)
1. Ask for and receive client metadata for integration/development environment
1. Add DNS entry for integration
  * brand_subdomain.int.practicallygreen.com, TTL 30 seconds, CNAME TBD after creating app, temporarily use **value** of CNAME of *.int.practicallygreen.com as the rdata of the new entry
1. Heroku app setup (must be done as admin@wespire.com account)
  1. create new app: name: prgrn-int-brand_subdomain
  1. add collaborators: Corey, Brendan, John
  1. in heroku app settings, add the domain of your new DNS entry (brand_subdomain.int.practicallygreen.com)
  1. Add add-ons to new app (Resources > Get Add-ons > Log-in)
    * Heroku Postgres (Hobby-dev)
    * Logentries (Tryit)
    * PG Backups (Auto one-month retention)
    * Papertrail (Choklad)
    * SSL (Endpoint)
1. in command line run `heroku certs:add /Volumes/PG_INFRA/ssl/star_int/201404/certs/star_int_practicallygreen_com.crt /Volumes/PG_INFRA/ssl/practicallygreen_com-20140408.key_clear -a APP_NAME`
  * directories can change based on staging vs. int etc.
1. Retrieve SSL endpoint from previous step and update zone CNAME
  * `heroku certs -a APP_NAME` if you need to retrieve the endpoint again
1. Clone omniauth-test-harness (if not already a local repo)
1. Checkout new branch off of omniauth-test-harness origin/omniauth-saml for brand_subdomain
  * `git checkout -b brand_subdomain origin/omniauth-saml --no-track`
  * **this branch should never be pushed to github**
1. run `bundle install`
1. run `rake db:migrate`
1. verify `rails server` runs without error and you can login as a developer (any credentials)
1. add `gem 'rails_12factor'` to production group in gemfile
1. run `bundle install`
1.  Update the brand_subdomain-saml.txt file in DropBox with information read or parsed from client metadata
  * Parser exists at http://idp.staging.practicallygreen.com/simplesamlphp > metadata converter
  * SSO Initiator: `SP` or `IdP`; determine on phone call with client IT
  * Assertion Consumer Service URL: `https://brand_subdomain.int.practicallygreen.com/auth/saml/callback`
  * SP Metadata URL: `https://brand_subdomain.int.practicallygreen.com/auth/saml/metadata`
  * SAML Issuer: `brand_subdomain.int.practicallygreen.com`
  * IdP SSO Target URL:
    * Find block saml#.#-idp-remote (if multiple blocks)
    * Locate the 'SingleSignOnService' array and extract the correct location:
      * SP initiated auth uses HTTP-POST location url
      * IdP initiated auth uses HTTP-Redirect location url
  * SAML IdP Certificate Fingerprint:
    * Find the certificate in the metadata OR request separately from client that corresponds with signing: true
    * In client engineering folder, create new file `brandname-cert.pem`. If client uses multiple environments (i.e. dev/staging and production) name the file in a way that indicates which environment the certificate is for
    * If not already formatted this way, the .pem file contents must begin with `-----BEGIN CERTIFICATE-----` and end with `-----END CERTIFICATE-----`, each on their own line
    * The certificate must be formatted so that each line of the certificate is 65 characters long (except for the last line, which will likely have less)
    * Run `openssl x509 -in .pem_file_location -text -fingerprint | pbcopy` and then paste into your cert file and save
    * Grab the SHA1 Fingerprint and add it to the text file
  * SAML Name Identifier Format: `rn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` (always this)
1. Make the following changes:
 ```diff
diff --git a/config/initializers/omniauth.rb b/config/initializers/omniauth.rb
index 11cea08..0cf5d07 100644
--- a/config/initializers/omniauth.rb
+++ b/config/initializers/omniauth.rb
@@ -1,5 +1,11 @@
 OmniAuth.config.logger = Rails.logger

 Rails.application.config.middleware.use OmniAuth::Builder do
-  provider :developer unless Rails.env.production?
+  provider :saml, {
+    :assertion_consumer_service_url => 'https://client.int.practicallygreen.com/auth/saml/callback',
+    :issuer                         => 'client.int.practicallygreen.com',
+    :idp_sso_target_url             => 'https://client.example.com/sso/url',
+    :idp_cert_fingerprint           => '00:00:00:00:00',
+    :name_identifier_format         => 'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress'
+  }
 end
```
1. Commit changes
1. Push to **Heroku** not Github `git push prgrn-int-brand_subdomain branch_name:master`
1. Run `rake db:migrate` and `heroku ps:restart -a APP_NAME`
1. Visit app url (manually force to https), click log in with SAML, and verify that page loads (you will not be able to log in)
1. Alert client tech contact that SAML server is ready for testing. If SP initiated, tell them to visit test harness and click link and ask them to send you a screen shot of the output of the test harness. If IdP initiated, ask them to test login after giving them our metadata and get a screenshot of the results.
1. Send client our metadata (if not done so already):
  * visit /auth/saml/metadata on your new app
  * copy out xml and save in new file in client engineering folder
1. Once integration testing is complete, be sure to delete your integration app


WeSpire SAML test server:
Our test SAML server is currently running on our staging environment. To access it, create a test brand with SAML auth-scheme and subdomain of "saml" with the following attributes:
```
SSO Initiator: IdP
Assertion Consumer Service URL: https://saml.staging.practicallygreen.com/auth/saml/callback
SAML Issuer: saml.int.practicallygreen.com
IdP SSO Target URL: http://idp.staging.practicallygreen.com/simplesamlphp/saml2/idp/SSOService.php?spentityid=saml.int.practicallygreen.com
SAML IdP Certificate Fingerprint: 77:36:F7:7D:BB:33:39:FE:38:9A:B3:81:2E:C6:45:71:39:1C:9E:6E
SAML Name Identifier Format: urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress
```
If you want to test attributes, the attribute for primary_team_id is `property` and for employee number is `employee_id`

https://www.samltool.com/fingerprint.php