# Android SDK - Artifactory Update

Freestar has moved Android SDK binaries distribution to Jfrog Artifactory from Bintray since JFrog sunsetting the Bintray product. Therefore, it requires publishers to make minor changes to their existing gradle file (Project level gradle file) to switch from Bintray to Jfrog Artifactory. If publishers don't make this change they will not be able to access our SDK/Adapters after Jun 30th. All of our new versions of Freestar SDK (from 4.x.x) will be available only in the Jfrog Artifactory. If you are looking to switch to a newer version of Freestar Android SDK it is mandatory to switch to Jfrog Artifactory.

For details please refer to the following link - https://github.com/freestarcapital/SDK_documentation_Android/wiki/Freestar-Ads-Mediation---Android#project-setup

# GDPR
Freestar SDK is GDPR compliant.  In order for your users to be able to receive any ad fills in GDPR-affected countries, you, as a publisher, will need to implement a 3rd party Consent Management Platform (CMP).  Freestar SDK will automatically detect user interactions with the CMP and act accordingly. Please see our <a target="_blank" href="https://freestar.atlassian.net/wiki/spaces/FD/pages/1556709377/Freestar+App+SDK+-+GDPR+FAQ">Freestar GDPR Frequently Asked Questions</a> for complete details and our recommended list of CMP service providers.

# Testing

For Android, please use our test key **XqjhRR** for all your testing runs and enable test mode true.  You will usually get 100% fill on all ad units.  It is not recommended to use your production key for testing runs as that is strictly prohibited by our partners and bad things may happen to us on the business side of things.  
Do not forget to uninstall and re-install your app when changing keys on your device.

When you are satisfied with your testing, please make a release build with your production key, and turn test mode off.  Publish to store.

# Automated Testing

Are your automated tests failing after integrating Freestar Mediation Ads into your mobile application or game?  Are you not sure it could be due to Freestar or something else?  We have a feature called **Automated Test Mode** where you can run your automated tests to bypass Freestar or run Freestar in 'Limited Mediation' mode without making drastic changes to your code:

In your automated test suite code, **before** FreeStarAds.init is called:
```
FreeStarAds.setAutomatedTestMode( FreeStarAds.AutomatedTestMode.BYPASS_ALL_ADS )  
  //OR
FreeStarAds.setAutomatedTestMode( FreeStarAds.AutomatedTestMode.LIMITED_MEDIATION )    //only runs Admob & GAM
```

Again, this is only for your automated tests and not for production use.

# Release Build

Final note when creating your release build: if you use **proguard or minify**, please add our <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/proguard-rules.pro">proguard rules</a> to your app proguard file.

 ![](https://freestar.com/wp-content/themes/freestar/assets/meta/favicon-64.png)