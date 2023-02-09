## Instructions for setting up React Native app for Android

<h2>Getting Started</h2>

Start displaying Freestar Ads in your existing React Native app running on Android by following the simple steps below.

<h2>Requirements</h2>

• Before we begin, you must have a working React Native app running on an Android device.  This document will not show how to create a React Native app running under Android as that would be beyond the scope of Freestar Ads Mediation. 

• Make sure you have the latest version of Android Studio.

<h2>Modify Android Project</h2>

Open the Android native build project using Android Studio.  It is located in <b>[your react project]/android</b> folder.

Follow the <a href="https://github.com/freestarcapital/SDK_documentation_Android/wiki/Freestar-Ads-Mediation---Android">Native Android Project Setup Guide here</a>, which is modification of the <b>build.gradle</b> and <b>AndroidManifest.xml</b> 

After making the changes to <b>build.gradle and AndroidManifest.xml</b>, return here.  It should not take very long.
Make sure you uncommented the following line in your app/build.gradle:
<pre>
implementation 'com.freestar.android.ads:react-native-android:1.2.0'
</pre>



<h2>Install our npm package</h2>

In your React Native project root folder, install our Freestar npm package:


<pre>
npm install --save @freestar/freestar-plugin-react-native
(the latest npm package version is 1.3.0)

NOTE: if you already have the plugin installed, you should update it:

npm update --save @freestar/freestar-plugin-react-native
</pre>

<h2>Modify MainActivity.java</h2>

In Android Studio, open <b>MainActivity.java</b>

In the <b>onCreate</b> method of <b>MainActivity.java</b> initialize Freestar.  It should look <i>something</i> like this:

<pre>

//Put these import statements at the top
import com.freestar.android.ads.AdRequest;
import com.freestar.android.ads.FreeStarAds;  
import android.os.Bundle;

  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    //Freestar begin

    /**
     * Note: When the enable-test-ads flag is set to [true], there will be a dialog prompt to choose 
     * mediation partners.  Set to [false] to remove that dialog and when getting ready to release
     * to production.
     * 
    */
    FreeStarAds.enableTestAds(true); //set false for production
    FreeStarAds.enableLogging(true); //set false for production
    AdRequest adRequest = new AdRequest(this);
    adRequest.addCustomTargeting("someParam1", "someValue1"); //optional targeting param for pre-fetched ads
    adRequest.addCustomTargeting("someParam2", "someValue2"); //optional targeting param for pre-fetched ads

    //Uncomment the following line if you wish to utilize App Open Ads in your Android app
    //FreeStarAds.requestAppOpenAds("app-open-ad-placement", true, null);   

    FreeStarAds.init(this, "XqjhRR", adRequest);  //Use our test key "XqjhRR" for all testing runs

    //The following init also works if you don't use custom targeting 
    //FreeStarAds.init(this, "XqjhRR");

    //Freestar end
  }
</pre>

<h2>Modify MainApplication.java</h2>

In Android Studio, open <b>MainApplication.java</b>

Please add FreestarReactPackage:  `packages.add(new com.freestar.android.ads.react.FreestarReactPackage());`

It may look something like the following:

<pre>
  private final ReactNativeHost mReactNativeHost =
      new ReactNativeHost(this) {
        @Override
        public boolean getUseDeveloperSupport() {
          return BuildConfig.DEBUG;
        }

        @Override
        protected List<ReactPackage> getPackages() {
          @SuppressWarnings("UnnecessaryLocalVariable")
          List<ReactPackage> packages = new PackageList(this).getPackages();
          // Packages that cannot be autolinked yet can be added manually here, for example:
          // packages.add(new MyReactNativePackage());
            packages.add(new com.freestar.android.ads.react.FreestarReactPackage());
          return packages;
        }

        @Override
        protected String getJSMainModuleName() {
          return "index";
        }
      };

</pre>


<h2>Network Security Config</h2>

Add [network_security_config.xml](https://github.com/freestarcapital/SDK_documentation_Android/blob/master/React-Native-Android-Sample/AwesomeProject/android/app/src/main/res/xml/network_security_config.xml) to the <b>[ProjectRoot]/android/app/src/main/res/xml</b> folder (If folder does not exist, please create it).



<h1>Displaying Ads</h1>

The final piece to the puzzle is displaying ads in React Native js code. 

In your application js, make sure to import our Freestar React plugin:

<pre>
import FreestarReactBridge from '@freestar/freestar-plugin-react-native';
import BannerAd from '@freestar/freestar-plugin-react-native/BannerAd';
import MrecBannerAd from '@freestar/freestar-plugin-react-native/MrecBannerAd';
import SmallNativeAd from '@freestar/freestar-plugin-react-native/SmallNativeAd';
import MediumNativeAd from '@freestar/freestar-plugin-react-native/MediumNativeAd';
</pre>


## Fullscreen Interstitial Ads

We start by subscribing to the Interstitial callbacks:

<pre>
FreestarReactBridge.subscribeToInterstitialCallbacks2((eventName, placement, eventMap) => {
       if(eventName === "onInterstitialLoaded") {

         if (placement == 'not defined') {  //Important: Check if the placement comes in as the literal 'not defined'
             placement = null;
         }

         Alert.alert('Interstitial: ' + eventMap.winningBidder);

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

Note: Please do not "prefetch" the next interstial ad on app startup or after dismissals or no-fills; we do this automatically and internally for you.

<pre>
//In this case, we use the default placement, so we pass null for the placement name.
FreestarReactBridge.loadInterstitialAd(null);
</pre>

## Fullscreen Rewarded Ads

We start by subscribing to the Rewarded callbacks:

<pre>
FreestarReactBridge.subscribeToRewardCallbacks2((eventName, placement, rewardName = '', rewardAmount = 0, eventMap) => {
     if (eventName === "onRewardedFailed") {

          Alert.alert('Reward Ad not available');

     } else if (eventName === "onRewardedDismissed") {

     } else if(eventName === "onRewardedLoaded") {

         Alert.alert('Rewarded: ' + eventMap.winningBidder);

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

Note: Please do not "prefetch" the next rewarded ad on app startup or after dismissals or no-fills; we do this automatically and internally for you.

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
               size: 'BANNER',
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

<pre>
function someBannerLoadedHandler({ nativeEvent}) {
   console.log('loaded banner ad. placement: ' + nativeEvent.placement + ' winningBidder: ' + nativeEvent.winningBidder);
}
</pre>

## Medium Rectangle Banner Ad 300x250 - MREC

<pre>
      &lt;BannerAd
         style={{width: 300, height: 250}}    //Do not use other values besides 300 and 250 for mrec banner
         requestOptions={
            {  
               size: 'MREC',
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

**Another simple way to display MREC** is as follows.  Specify 'MrecBannerAd' and do not specify the 'size' in requestOptions.

<pre>
      &lt;MrecBannerAd
         style={{width: 300, height: 250}}    //Do not use other values besides 300 and 250 for mrec banner
         requestOptions={
            {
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

## Small Native Ad 360x100

<pre>
      //Note: The ad width should actually be the full screen width.  360 (below) is for demonstration purposes.
      &lt;SmallNativeAd
         style={{width: 360, height: 100}}
         requestOptions={
            {
               //placement: 'home_page_p1' //NOTE: if this placement has not been setup in the back-end, then do NOT specify placement
               targetingParams: {
                     'someparam1': 'somevalue1',
                     'someparam2': 'somevalue2',
                     'someparam3': 'somevalue3',
               },
               testDeviceIds: ['deviceId1','deviceId2', 'deviceId3']
            }
         }
         onNativeAdLoaded={someNativeLoadedHandler}
         onNativeAdFailedToLoad={someNativeFailedHandler}
      /&gt;
</pre>

<pre>
function someNativeLoadedHandler({ nativeEvent}) {
   console.log('loaded native ad. placement: ' + nativeEvent.placement + ' winningBidder: ' + nativeEvent.winningBidder);
}
</pre>


## Medium Native Ad 360x350

<pre>
      //Note: The ad width should actually be the full screen width.  360 (below) is for demonstration purposes.
      &lt;MediumNativeAd
         style={{width: 360, height: 350}}
         requestOptions={
            {
               //placement: 'home_page_p1' //NOTE: if this placement has not been setup in the back-end, then do NOT specify placement
               targetingParams: {
                     'someparam1': 'somevalue1',
                     'someparam2': 'somevalue2',
                     'someparam3': 'somevalue3',
               },
               testDeviceIds: ['deviceId1','deviceId2', 'deviceId3']
            }
         }
         onNativeAdLoaded={someNativeLoadedHandler}
         onNativeAdFailedToLoad={someNativeFailedHandler}
      /&gt;
</pre>
For more information on how to optionally customize the look and feel of the **SmallNativeAd** or **MediumNativeAd** please see our <a href="https://github.com/freestarcapital/SDK_documentation_Android/wiki/Android-Native-Ad-Unit">Android Native Ad Unit</href> document.


## App Open Ad

App Open Ad is a fullscreen ad that shows when the app starts (including 'cold starts') and when the app is resumed from the background.

To utilize App Open Ads in your Android app, call the following method before FreeStarAds.init in <b>MainActivity.java</b>:

<pre>
FreeStarAds.requestAppOpenAds("app-open-ad-placement", true, null);   //Obtain a proper placement from our Solutions Team
FreeStarAds.init(...);
</pre>



## Thumbnail Ad

Freestar supports Thumbnail Ads.  These are small, floating box ads that overlay your application content.  They are _not_ part of your layout design, but you can choose their initial screen location when they first appear.  Users can drag them around and can close them via an 'X' button, similar to YouTube 'mini-player' mode.

### Load Thumbnail Ad:

<pre>
    FreestarReactBridge.loadThumbnailAd(null);  //Optional placement or null for default placement
</pre>

### Display Thumbnail Ad:

Subscribe to the Thumbnail Ad callbacks:

<pre>
FreestarReactBridge.subscribeToThumbnailAdCallbacks((eventName, placement, eventMap) => {

    if(eventName === "onThumbnailAdLoaded") {

      console.log("Thumbnail Ad: " + eventMap.winningBidder);

      if (placement == 'not defined')
         placement = null;

         /*
            'bottomLeft' or 'bottomRight' or 'topLeft' or 'topRight' are possible initial screen
             location values of the Thumbnail Ad or you can simply pass null (default bottomLeft).
             The last 2 parameters are the X and Y margin in DP.  In this sample, we just use 0 and 0.
         */
         FreestarReactBridge.showThumbnailAd(placement, 'bottomLeft', 0, 0);

    } else if (eventName === "onThumbnailAdClicked") {

      Alert.alert('Thumbnail Ad clicked');

    } else if (eventName === "onThumbnailAdShown") {

    } else if (eventName === "onThumbnailAdFailed") {

        Alert.alert('Thumbnail Ad not available');

    } else if (eventName === "onThumbnailAdDismissed") {

    } else {
       console.log("unknown event");
    }
});</pre>

# PaidEvent

A `PaidEvent` occurs when an ad is shown on the screen.  PaidEvent contains the following information:

<table>
  <tr> <td>adType</td> <td>The type of ad that got paid for, which is one of the following [interstitial | banner | rewardvideo | preroll | native | thumbnail]</td> </tr>
  <tr> <td>adSize</td> <td>The size of the ad that got paid, which is one of the following [320x50 | 300x250 | 320x480 | 180x180 | 0x0 (native)]</td> </tr>
  <tr> <td>placement</td> <td>The ad placement; can be `not defined` if it was not specified in the original ad request, which is fine.</td> </tr>
  <tr> <td>nativeAdTemplate</td> <td>Applies only to native ads and is the size of the native ad template requested: [small | medium] </td> </tr>
  <tr> <td>cpm</td> <td>Real-time CPM</td> </tr>
  <tr> <td>winningPartner</td> <td>The partner who won the auction.</td> </tr>
  <tr> <td>winningBidder</td> <td>If the winningPartner(above) supports server-to-server mediation, then this may be set to the highest bidder from that sub-auction.</td> </tr>
  <tr> <td>userId</td> <td>The UserId set by `FreestarReactBridge.setUserId('my-test-user-id');`  Here for convenience.</td> </tr>
  <tr> <td>ifa</td> <td>If available on device, this is the IAB-specific Advertising ID</td> </tr>
  <tr> <td>status</td> <td>Typically, the status will be `OK`, which means no problems occurred for this PaidEvent.  _However_, there can be a status of `"NA"` (Not Available) - In some cases, the reported CPM (above) is not available from the winningPartner, therefore an estimated CPM was used. </td> </tr>
</table>

Setup OnPaid listener:

<pre>
FreestarReactBridge.setUserId('my-test-user-id');  //This is optional

FreestarReactBridge.subscribeToOnPaidEvents((eventName, paidEvent) => {

   if(eventName === "onPaidEvent") {
     console.log(

               "PaidEvent{ " +
                   "adType='" + paidEvent.adType + '\'' +
                   ", adSize='" + paidEvent.adSize + '\'' +
                   ", placement='" + paidEvent.placement + '\'' +
                   ", nativeAdTemplate=" + paidEvent.nativeAdTemplate +
                   ", cpm=" + paidEvent.cpm +
                   ", winningPartner='" + paidEvent.winningPartner + '\'' +
                   ", winnerBidder='" + paidEvent.winningBidder + '\'' +
                   ", userId='" + paidEvent.userId + '\'' +
                   ", ifa='" + paidEvent.ifa + '\'' +
                   ", status='" + paidEvent.status + '\'' +
                   '}'

     );
   }
});

</pre>

<h1>Sample App</h1>

Please have a look at our sample code to see how it all works: <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/React-Native-Android-Sample/AwesomeProject/App.js">App.js</a>

