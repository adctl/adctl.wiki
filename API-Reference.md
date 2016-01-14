### Available properties

Property name | Type | Desctiprion
--------------|------|------------
adMobBannerEnabled | Read/Write | AdMob Banner enabled/disabled init switcher
adMobIinterstitialEnabled | Read/Write | AdMob Interstitial enabled/disabled init switcher
startAdBannerEnabled | Read/Write | StartAd.mobi enabled/disabled init switcher
gAnalyticsEnabled | Read/Write | StartAd.mobi enabled/disabled init switcher
adMobBannerHeight | Read | Init height of AdMob banner
adMobBannerWidth | Read | Init width of AdMob banner
startAdBannerHeight | Read | Init height of StartAd.mobi banner
startAdBannerWidth | Read |  Init width of StartAd.mobi banner
adMobBannerPosition | Read/Write | Init position of AdMob  banner
startAdBannerPosition | Read/Write | Init position of StartAd.mobi banner
startAdBannerSize | Read/Write | Init size of StartAd.mobi banner
adMobBannerRealX | Read | Real native position of AdMob banner - X axis
AdMobBannerRealY | Read | Real native position of AdMob banner - Y axis
startAdBannerRealX | Read | Real native position of StartAd.mobi banner - Y axis
startAdBannerRealY | Read | Real native position of StartAd.mobi banner - Y axis
adMobBannerId | Write | Id for AdMob banner from your AdMob account
adMobInterstitialId | Write | Id for AdMob interstitial from your AdMob account
startAdId | Write | Id for StartAD.mobi banner from your account
gAnalyticsId | Write | Id for Google Analytics from your account
testDevices | Write | List of test devices Ids, see https://developers.google.com/admob/android/targeting
gpgsSignedIn | Read | This property is NOTIFY you when user logged in or not

You may use this properties from C++ or QML code. Also you may use methods from adctl.h for get or set property values.

### Method list

Method name | Desctiprion
------------|------------
init() | Initialize library with setted init properties (e.g. IDs, positions, sizes and enable/disable switchers)
showAdMobBanner() | Control method for runtime show AdMob banner. Note: You must check is AdMob banner alredy loaded before call this method
hideAdMobBanner() | Control method for runtime hide AdMob banner. **Note: You must check is AdMob banner alredy loaded before call this method**
showAdMobInterstitial() | Control method for runtime show AdMob interstitial. **Note: You must check is AdMob interstitial alredy loaded before call this method**
showStartAdBanner() | Control method for runtime show StartAd banner
hideStartAdBanner() | Control method for runtime hide StartAd banner
AdMobBannerIsLoaded() | Check is AdMob banner alredy loaded
AdMobIinterstitialIsLoaded() | Check is AdMob banner alredy loaded
sendGaAppView(QString screenName) | Send to Google Analytics current application view screen
sendGaEvent(QString category, QString &action, QString &label, QVariant &value) | Send to Google Analytics custom application event
endGaSession() | End Google Analytics session. Call this method in destructor
signInGPGS() | Sign in your Google Game services account. Call this method when application start
submitScoreGPGS(QString leaderBoardId, int score) | Send score to selected leader board in Google Play Game Services
unlockAchievementGPGS(QString achievementId) | Unlock game achievement in Google Play Game Services
showLeaderboardGPGS() | Show Google Play Game Services Leader board
showAchievementsGPGS() | Show Google Play Game Services Achevements

All methods is public slots and available from C++ and QML code

### Signals

Signal name | Desctiprion
------------|------------
adMobBannerShowed() | Emit when AdMob banner initialized and showed
startAdBannerShowed() | Emit when StartAD.mobi banner initialized and showed
adMobBannerHeightChanged(int height) | Emit when AdMob banner height changed
adMobBannerWidthChanged(int width) | Emit when AdMob banner width changed
startAdBannerHeightChanged(int height) | Emit when StartAD.mobi banner height changed
startAdBannerWidthChanged(int width) | Emit when StartAD.mobi banner width changed
gpgsSignedInChanged(bool gpgsSignedIn) | Emit when Google Play SignIn (Logged in) status changed