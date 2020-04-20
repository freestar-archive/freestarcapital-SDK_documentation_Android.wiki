4/20/2020 - Freestar Native Android
* freestar 3.2.3: Ads sdk initialization can now take any Context.  Previously, initialization required Activity.  AdRequest now allows adding custom targeting parameters.  These will be passed along to the Google Ads Manager mediation adapter.

4/8/2020 - Freestar Xamarin Android
* Added Facebook Ads
* Ingest changes from Freestar Native Android from 4/1/2020
* Freestar Xamarin Sample updated

4/1/2020 - Freestar Native Android
* freestar 3.2.2:  Simplified AdRequest methods by removing cumbersome enums and replacing with primitives; this will make the core sdk more portable with other platforms.  Previous integrations utilizing affected methods will encounter these protocol breaking changes, but the necessary adjustments are trivial.

* freestar-adcolony-adapter 4.1.1.1:  previous version 4.1.1. Conforms to the core changes.

* freestar-mopub-adapter 5.8.0.1: previous version 5.8.0. Conforms to the core changes.

* freestar-applovin-adapter  9.11.6: previous version 9.8.5.  Upgraded from AppLovin 5.8.0 sdk.  Requires adding applovin app id to <code>AndroidManifest.xml</code>

* freestar-facebook-adapter 5.8.0: previous version 4.9.  Upgraded from Facebook Audience Network sdk 4.9 to 5.8.0.

* freestar-admob-adapter 17.2.0.1: previous version 17.0.2. Conforms to the core changes.

* freestar-google-adapter 17.2.0.1: previous version 17.0.2. Conforms to the core changes.

* Tapjoy - was previously using Tapjoy 12.2.1.  Now can use Tapjoy 12.4.2.
