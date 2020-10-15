Freestar Ads Mediation provides support for React Native 

<h2>Getting Started</h2>
Start displaying Freestar Ads in your existing React Native app running on Android today by following the simple steps below.

<h2>Requirements</h2>

• Before we begin, you must have a working React Native app running on an Android device.  This document will not show how to create a React Native app running under Android as that would be beyond the scope of Freestar Ads Mediation.  This means you will have already done an 'expo eject' to create the native Android and iOS builds.

• Make sure you have the latest version of Android Studio.

<h2>Modify Android Project</h2>

Open the Android native build project using Android Studio.  It is located in <b>[your react project]/android</b> folder.

Follow the <a href="https://github.com/freestarcapital/SDK_documentation_Android/wiki/Freestar-Ads-Mediation---Native-Android">Native Android Project Setup Guide here</a>, which is modification of the <b>build.gradle</b> and <b>AndroidManifest.xml</b> 

After making the changes to <b>build.gradle and AndroidManifest.xml</b>, return here.  It should not take very long.

<h2>Install our npm package</h2>

In your React Native project root folder, install our Freestar npm package:

<pre>
npm i freestar-plugin-react
</pre>

<h2>Copy java files</h2>

<b>Manually copy</b> 3 java files:
<pre> 
[your react project]/node_modules/freestar-plugin-react/android/FreestarReactPackage.java
[your react project]/node_modules/freestar-plugin-react/android/FreestarReactBridge.java
[your react project]/node_modules/freestar-plugin-react/android/FreestarBannerAdViewManager.java
</pre>

to the same folder where your <b>MainApplication.java</b> resides in your Android project.  You will need to modify the package names of these 3 files to the same package name as that of your MainApplication.java.  The package name is at the top of the java source file.

<h2>Modify MainApplication.java</h2>

In Android Studio, open <b>MainApplication.java</b>

In the <b>getPackages()</b> method, add our <b>FreestarReactPackage</b>:

It should look <i>something</i> like this:

<pre>
    @Override
    protected List<ReactPackage> getPackages() {
      List<ReactPackage> packages = new PackageList(this).getPackages();
      packages.add(new ModuleRegistryAdapter(mModuleRegistryProvider));
      packages.add(new FreestarReactPackage());  //Freestar - this is our only line in this method
      return packages;
    }
</pre>

In the <b>OnCreate</b> method of <b>MainApplication.java</b> initialize Freestar.  It should look <i>something</i> like this:

<pre>
  @Override
  public void onCreate() {
    super.onCreate();
    SoLoader.init(this, /* native exopackage */ false);
    initializeFlipper(this); // Remove this line if you don't want Flipper enabled

    if (!BuildConfig.DEBUG) {
      UpdatesController.initialize(this);
    }

    //Freestar begin
    FreeStarAds.enableTestAds(BuildConfig.DEBUG); //make sure these are false for production
    FreeStarAds.enableLogging(BuildConfig.DEBUG);
    AdRequest adRequest = new AdRequest(this);
    adRequest.addCustomTargeting("someParam1", "someValue1"); //optional targeting param for pre-fetched ads
    adRequest.addCustomTargeting("someParam2", "someValue2"); //optional targeting param for pre-fetched ads
    FreeStarAds.init(this, "XqjhRR", adRequest);  //You may use our test key "XqjhRR"
    //Freestar end
  }
</pre>


<h2>Modify MainActivity.java</h2>

In Android Studio, open <b>MainActivity.java</b>

In the <b>OnCreate</b> method of <b>MainActivity.java</b> initialize Freestar.  It should look <i>something</i> like this:

<pre>
  @Override
  public void onCreate() {
    super.onCreate();

    //Freestar begin
    FreeStarAds.enableTestAds(true); //set false for production
    FreeStarAds.enableLogging(true); //set false for production
    AdRequest adRequest = new AdRequest(this);
    adRequest.addCustomTargeting("someParam1", "someValue1"); //optional targeting param for pre-fetched ads
    adRequest.addCustomTargeting("someParam2", "someValue2"); //optional targeting param for pre-fetched ads
    FreeStarAds.init(this, "XqjhRR", adRequest);  //Use our test key "XqjhRR" for all testing runs
    //Freestar end
  }
</pre>



<h2>Displaying Ads</h2>

The final piece to the puzzle is displaying ads in React Native js code. 

In your application js, make sure to import our Freestar React plugin:

<pre>
import FreestarReactBridge from 'freestar-plugin-react';
import BannerAd from 'freestar-plugin-react/BannerAd';
</pre>

<h3>Interstitial Ads</h3>

We start by subscribing to the Interstitial callbacks:

<pre>
FreestarReactBridge.subscribeToInterstitialCallbacks((eventName, placement) => {
       if(eventName === "onInterstitialLoaded") {

         if (placement == 'not defined') {  //Important: Check if the placement comes in as the literal 'not defined'
             placement = null;
         }
         FreestarReactBridge.showInterstitialAd(placement);  //placement cannot be empty string '', but can be null or any string.

       } else if (eventName === "onInterstitialClicked") {

       } else if (eventName === "onInterstitialShown") {

       } else if (eventName === "onInterstitialFailed") {

           Alert.alert('Interstitial Ad not available');

       } else if (eventName === "onInterstitialDismissed") {

       } else {
          console.log("unknown event");
       }
     });
</pre>

To load an interstitial ad:

<pre>
//In this case, we use the default placement, so we pass null for the placement name.
FreestarReactBridge.loadInterstitialAd(null);
</pre>

<h3>Rewarded Ads</h3>

We start by subscribing to the Rewarded callbacks:

<pre>
FreestarReactBridge.subscribeToRewardCallbacks((eventName, placement, rewardName = '', rewardAmount = 0) => {
     if (eventName === "onRewardedFailed") {

          Alert.alert('Reward Ad not available');

     } else if (eventName === "onRewardedDismissed") {

     } else if(eventName === "onRewardedLoaded") {

         if (placement == 'not defined') {  //Important: Check if the placement comes in as the literal 'not defined'
             placement = null;  
         }
         //placement cannot be empty string '', but can be null or any string.
         FreestarReactBridge.showRewardAd(placement, "Coins", 50, "myuserId", "12345678");

     } else if (eventName === "onRewardedCompleted") {

         console.log("reward ad completed: awarded " + rewardAmount + ' ' + rewardName);

     } else if (eventName === "onRewardedShown") {

     } else if (eventName === "onRewardedShowFailed") {

          Alert.alert('Reward Ad was available but failed to show');

     } else {
        console.log("unknown event");
     }
   });
</pre>

To load a Rewarded ad:

<pre>
//In this case, we use the default placement, so we pass null for the placement name.
FreestarReactBridge.loadRewardAd(null);
</pre>

<h3>Small Banner Ad 320x50</h3>

<pre>
      &lt;BannerAd
         style={{width: 320, height: 50}}    //Do not use other values besides 320 and 50 for small banner
         requestOptions={
            {
               size:'BANNER',  //size is mandatory; everything else optional
               //placement: 'home_page_p1' //NOTE: if this placement has not been setup in the back-end, then do NOT specify placement
               targetingParams: {
                     'someparam1': 'somevalue1',
                     'someparam2': 'somevalue2',
                     'someparam3': 'somevalue3',
               },
               testDeviceIds: ['deviceId1','deviceId2', 'deviceId3']
            }
         }
         onBannerAdLoaded={someBannerLoadedHandler}
         onBannerAdFailedToLoad={someBannerFailedHandler}
      /&gt;
</pre>

<h3>Medium Rectangle Banner Ad 300x250 - MREC</h3>

<pre>
      &lt;BannerAd
         style={{width: 300, height: 250}}    //Do not use other values besides 300 and 250 for mrec banner
         requestOptions={
            {
               size:'MREC',  //size is mandatory; everything else optional
               //placement: 'home_page_p1' //NOTE: if this placement has not been setup in the back-end, then do NOT specify placement
               targetingParams: {
                     'someparam1': 'somevalue1',
                     'someparam2': 'somevalue2',
                     'someparam3': 'somevalue3',
               },
               testDeviceIds: ['deviceId1','deviceId2', 'deviceId3']
            }
         }
         onBannerAdLoaded={someBannerLoadedHandler}
         onBannerAdFailedToLoad={someBannerFailedHandler}
      /&gt;
</pre>

Please have a look at our sample code to see how it all works: <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/React_Native_Android_Sample/AwesomeProject/App.js">App.js</a>

