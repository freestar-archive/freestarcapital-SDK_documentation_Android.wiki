Freestar Ads Mediation - Unity Integration Guide for Android

<h2>Supported Ad Partners</h2>
<i>Note: The supported list for Unity may differ from our Native Android</i>
<table>
  <tr><td>Ad Provider</td><td>SDK Version</td><td>Ad Unit Types</td></tr>
  
  <tr>  <td>AdColony</td> <td>4.1.4</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Amazon</td> <td>5.9.0</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>AppLovin</td> <td>9.13.1</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td>  </tr>
  <tr>  <td>Criteo</td> <td>3.4.0</td>  <td>Fullscreen Interstitial, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Facebook</td> <td>5.9.0</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Admob</td> <td>17.2.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Google Ads Manager</td> <td>17.2.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 300x250, Banner 320x50</td> </tr>
  <tr>  <td>Tapjoy</td> <td>12.4.2</td>  <td>Fullscreen Interstitial & Rewarded</td> </tr>
  <tr>  <td>Unity Ads</td> <td>3.4.2</td>  <td>Fullscreen Interstitial & Rewarded, Banner 320x50</td> </tr>

</table>

<h2>Getting Started</h2>
Start displaying Freestar Ads in your Unity game today by following the simple steps below.

<h2>Requirements</h2>

• Unity 2018 or newer

• Minimum Android API Level: 19 or higher

<h2>Unity Player Settings</h2>

Other settings: Minimum API level: 19

Other settings: Target:  Highest Installed

Other settings: Api Compatability Level:  .NET 4.x

**Important** Publisher Settings:  Custom Gradle Template (Checked) 

<h2>Install Unity Ads</h2>

Package Manager:  Advertisement - make sure 3.4.2 (or higher) is installed.

<h2>Import Custom Package</h2>

Assets:  Import Package:  Custom Package

Download and install the <a href="https://github.com/freestarcapital/SDK_documentation_Android/tree/master/Unity-Integration">FreestarMediation.unitypackage</a>

After importing the package, resolve using the Assets.. External Dependency Manager... Android Resolver... Resolve.


<h2>AndroidManifest.xml</h2>

Please add the following meta-data tags to the <code>Application</code> tag of the <code>AndroidManifest.xml</code>
<i>Note: The Google and AppLovin values below are non-production values.</i>

<pre>
    &lt;meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-3940256099942544~3347511713"/&gt;

    &lt;meta-data
        android:name="applovin.sdk.key"
        android:value="qwFfGU-34yfW7sQ0boTdLe5GOlb6TG1HAHxRnwUrs8M--o-aZSCv5IAT1naV1bnCuidec6UTFsSEdRqCv15_JG" /&gt;

    &lt;meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version"/&gt;
</pre>


<h2>Freestar Initialization</h2>

In the <code>onCreate</code> of your starting Activity:

<pre>
FreeStarAds.EnableTestAds(true);  //set 'false' for production
FreeStarAds.Init( [YOUR PARENT ACTIVITY], "XqjhRR"); //Use our test key
</pre>

<h2>Interstitial Ads</h2>

How to display full screen Interstitial ads:

First, implement the <code>IInterstitialAdListener</code> interface. 
<blockquote>
<i>Note: How to implement an interface in C# is beyond the scope of this document.</i>
</blockquote>

<pre>
InterstitialAd interstitialAd = new InterstitialAd( [YOUR Parent Activity] , [YOUR IInterstitialAdListener] );

AdRequest adRequest = new AdRequest( [YOUR Parent Activity] );

interstitialAd.LoadAd(adRequest);  //Note: you may pass an optional "placement" string as 2nd parameter if you wish.
</pre>

When you receive <code>OnInterstitialLoaded</code> from your <code>IInterstitialAdListener</code>, you may show the ad:

<pre>
interstitialAd.Show();
</pre>

<h2>Rewarded Ads</h2>

How to display full screen Rewarded ads:

First, implement the <code>IRewardedAdListener</code> interface. 
<blockquote>
<i>Note: How to implement an interface in C# is beyond the scope of this document.</i>
</blockquote>

<pre>
RewardedAd rewardedAd = new RewardedAd ( [YOUR Parent Activity] , [YOUR IRewardedAdListener] );

AdRequest adRequest = new AdRequest( [YOUR Parent Activity] );

rewardedAd.LoadAd(adRequest);  //Note: you may pass an optional "placement" string as 2nd parameter if you wish.
</pre>

When you receive <code>OnRewardedVideoLoaded</code> from your <code>IRewardedAdListener</code>, you may show the ad:

<pre>
/*
  Secret:  Any arbitrary string you want to identify the reward by. e.g. "12345678".  Cannot be blank.
  User Name:  Can be the username of the user trying to obtain the reward; may be blank or null.
  Coin:  The name of the type of reward. e.g. gold coin;  may be blank or null.
  30:  The amount of the reward in string.  may be blank or null.
*/
rewardedAd.ShowRewardAd("mysecret", "MyUsername", "Gold Coins", "30");
</pre>

<h2>Banner Ads</h2>

How to display Banner ads:

<pre>
AdRequest adRequest = new AdRequest( [YOUR Parent Activity] );
BannerAd bannerAd = new BannerAd( [YOUR PARENT ACTIVITY] );
bannerAd.AdSize = AdSize.Banner32050;  //For MREC size, use AdSize.MediumRectangle300250
bannerAd.SetBannerAdListener( [YOUR IBannerAdListener] );
bannerAd.LoadAd(adRequest); //Note: you may pass an optional "placement" string as 2nd parameter if you wish.
</pre>

Next, you will receive <code>OnBannerAdLoaded</code> of your <code>IBannerAdListener</code>.
Here is an <i>example</i> implementation:

<pre>
public void OnBannerAdLoaded(View bannerAdView, string placement)
{
    BannerAd ad = (BannerAd)bannerAdView;
    if (ad.AdSize == AdSize.Banner32050)
    {
        YOUR_AdContainer.RemoveAllViews();
        YOUR_AdContainer.AddView(bannerAdView); //FreeStar ad will be displayed now
    }
}
</pre>

<h2>Sample Reference App</h2>
Please see the <code>Xamarin_Android_Sample</code> subfolder under <a href="https://github.com/freestarcapital/SDK_documentation_Android">this repo</a>

Open using Microsoft Visual Studio