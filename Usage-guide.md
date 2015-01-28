### How to run Trending Time
Here's the instructions for using Trending Time once you've built (or [installed](https://play.google.com/store/apps/details?id=wearables.jasonsalas.com.trendingtime)) it: 
* Select the **"Trending Time"** watch face on your smartwatch or from the Android Wear companion application
* Launch the Trending Time app on your paired smartphone and tap the **"Start updater"** button, which activates updates and syncs them with your watch
* You can safely close the app once the updater is running
* If you need to stop updates, just launch the mobile app again and tap **"Stop updater"**

The [updater process](https://github.com/jasonsalas/TrendingTime/blob/master/mobile/src/main/java/wearables/jasonsalas/com/trendingtime/UpdateTrendingTopicsService.java) fires once per hour ([inexactly](https://github.com/jasonsalas/TrendingTime/blob/master/mobile/src/main/java/wearables/jasonsalas/com/trendingtime/ConfigurationActivity.java)) by way of an [AlarmManager](http://developer.android.com/reference/android/app/AlarmManager.html), but you can configure the code to check for updates more or less frequently as you wish.