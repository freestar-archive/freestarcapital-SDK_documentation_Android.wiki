# GDPR
Freestar SDK is GDPR compliant.  In order for your users to be able to receive any ad fills in GDPR-affected countries, you, as a publisher, will need to implement a 3rd party Consent Management Platform (CMP).  Freestar SDK will automatically detect user interactions with the CMP and act accordingly. Please see our <a target="_blank" href="https://freestar.atlassian.net/wiki/spaces/FD/pages/1556709377/Freestar+App+SDK+-+GDPR+FAQ">Freestar GDPR Frequently Asked Questions</a> for complete details and our recommended list of CMP service providers.

# Testing

For Android, please use our test key **XqjhRR** for all your testing runs and enable test mode true.  You will usually get 100% fill on all ad units.  It is not recommended to use your production key for testing runs as that is strictly prohibited by our partners and bad things may happen to us on the business side of things.  
Do not forget to uninstall and re-install your app when changing keys on your device.

When you are satisfied with your testing, please make a release build with your production key, and turn test mode off.  Publish to store.

# Release Build

Final note when creating your release build: if you use **proguard or minify**, please add our <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/proguard-rules.pro">proguard rules</a> to your app proguard file.

 ![](https://freestar.com/wp-content/themes/freestar/assets/meta/favicon-64.png)