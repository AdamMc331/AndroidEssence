+++
date = '2026-12-15'
draft = false
title = 'Building A Custom Android Launcher'
+++

I've always been inspired by the variety of custom Android launchers (an application that serves as a custom home screen) that have been made over the years. For a long time I was a big user of [Nova Launcher](https://novalauncher.com). Today, I'm very happy with the built in Pixel Launcher, but community built launchers have always provided a level of customization that can be very exciting, and one of the aspects that drew me to Android as a platform in the first place. 

Despite building Android applications for over a decade, launchers have always intimidated me. Something about dealing with more system level components, things like showing all of the installed apps, replacing the user's default home screen, felt out of reach as someone who just built user facing applications. 

I recently set out to challenge myself to get outside my comfort zone and learn how they work, and was pleasantly surprised to realize a launcher app is really no different from any other app, just with a couple configuration differences allowing it to be treated as a home screen application. Let's dive in to a sample together, and explore how we can take our existing Android development skills to new heights and customize our own devices however we'd like. 

# Hello, Launcher!

Let's start with some basics. Using a new application from Android Studio (or this [Android App Template](https://github.com/adammc331/androidapptemplate)), let's modify our MainActivity to render a sample text:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            enableEdgeToEdge()

            Box(
                modifier = Modifier
                    .systemBarsPadding()
            ) {
                Text(
                    text = "Hello, Launcher!",
                    color = Color.Red,
                )
            }
        }
    }
}
```

This will render a blank screen with our sample text:

![Hello Launcher Image](/launcher/first-run.png)

Pressing back on your device will send you right back to the home screen, though. Since we want this app to _be_ the home screen, we need to modify our AndroidManifest.xml file. 

# Home Intent Filter

Typically when you create a new application, you'll see this intent filter for your MainActivity inside `AndroidManiifest.xml`:

```xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />

    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

Despite the name being similar to what we want, [category.LAUNCHER](https://developer.android.com/reference/kotlin/android/content/Intent#category_launcher) really just means that the app should be displayed in the top level launcher. [action.MAIN](https://developer.android.com/reference/kotlin/android/content/Intent#action_main) means the activity is the main entry point for the application.

We can keep these two values, as both still apply to our launcher application, but we'll add a couple more categories:

```xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.HOME" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

[category.DEFAULT](https://developer.android.com/reference/kotlin/android/content/Intent#CATEGORY_DEFAULT:kotlin.String) means this activity is what we land on when the user takes a default action (the center button on button navigation, or swiping up on gesture navigation). [category.HOME](https://developer.android.com/reference/kotlin/android/content/Intent#CATEGORY_HOME:kotlin.String) allows you to set this as the activity that is launched when the device boots.

If we run our app again, we'll see the same UI, but now we can go into the system settings in our device and see that we can change the default home application:

![Launcher Selection Image](/launcher/launcher-select.png)

Now, any time we press the home button, we'll see our new launcher! 

# Home Screen Feel

Unfortunately, all we see is a solid black screen with some red text. If this is going to be a proper home screen, we're going to need to see a wallpaper. 

We can fix this with themes. Head over to `themes.xml`, and let's create a new theme for our launcher activity with some key points:

1. We want to show the system wallpaper
2. The activity background should be transparent
3. All system bars (status and navigation bars) should be transparent as well

```xml
<resources>
    <style name="Theme.SampleLauncher" parent="android:Theme.Material.NoActionBar">
        <item name="android:windowShowWallpaper">true</item>
        <item name="android:windowBackground">@android:color/transparent</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
    </style>
</resources>
```

Then, apply that to our activity in `AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application>

        <activity
            android:theme="@style/Theme.SampleLauncher">
        </activity>
    </application>

</manifest>
```

Finally, our launcher is starting to look like a natural home screen!

![Transparent Launcher Images](/launcher/transparent-launcher.png)


# Functionality

This is all great, but if we set this as our home application now, we can't really access our phone, since we can't see any of our installed apps. Let's query all of the installed apps, and display them in a grid. 

## Getting Apps

> Disclaimer: This section was kept for posterity, but I've since learned of a new approach covered in [Managing Installed Apps For Android Launchers](/managing-installed-apps).

Earlier, we mentioned that `android.intent.category.LAUNCHER` was used for apps that should appear in the top level launcher. So let's use that intent filter to query the `PackageManager` for applications with the `MAIN` action and the `LAUNCHER` category:

```kotlin
val installedApps = context.packageManager.queryIntentActivities(
    Intent(Intent.ACTION_MAIN, null).addCategory(Intent.CATEGORY_LAUNCHER),
    0,
)
```

The second parameter is for any flags, in this case we don't need anything special.

The return type here is [ResolveInfo](https://developer.android.com/reference/android/content/pm/ResolveInfo), which is from resolving an intent against an intent filter. We can map that into an easy `App` type:

```kotlin
data class App(
    val displayName: String,
    val packageName: String,
    val icon: Drawable,
)
```

Altogether we will get the installed apps, filter to exclude our launcher itself, and then sort them alphabetically:

```kotlin
private fun getInstalledApps(
    context: Context
): List<App> {
    val installedApps = context.packageManager.queryIntentActivities(
        Intent(Intent.ACTION_MAIN, null)
            .addCategory(Intent.CATEGORY_LAUNCHER),
        0,
    )

    return installedApps
        .filter { installedApp ->
            // Make sure to exclude this app
            installedApp.activityInfo.packageName != context.packageName
        }.map { installedApp ->
            App(
                displayName = installedApp.loadLabel(context.packageManager).toString(),
                icon = installedApp.activityInfo.loadIcon(context.packageManager),
                packageName = installedApp.activityInfo.packageName,
            )
        }.sortedBy { app ->
            app.displayName
        }
}
```

In order for the above to actually return all apps, we'll need to specify in our `AndroidManifest.xml` file that we want to query for these apps:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <queries>
        <intent>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent>
    </queries>

    <application>
    	<!-- ... -->
    </application>

</manifest>
```

## Displaying Apps

Next, we just need to whip up some Compose UI code to render the apps in a grid. You could also do this in a vertical scrolling list, or make them searchable, but here's a quick AppDrawer sample:

```kotlin
private const val APP_DRAWER_COLUMNS = 4

@Composable
fun AppDrawer(
    apps: List<App>,
    onAppClick: (App) -> Unit,
    modifier: Modifier = Modifier,
) {
    LazyVerticalGrid(
        columns = GridCells.Fixed(APP_DRAWER_COLUMNS),
        contentPadding = WindowInsets.systemBars.asPaddingValues(),
        verticalArrangement = Arrangement.spacedBy(16.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        modifier = modifier
            .fillMaxSize(),
    ) {
        items(
            items = apps,
            key = { app ->
                "${app.packageName}.${app.displayName}"
            },
        ) { app ->
            Column(
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.spacedBy(8.dp),
                modifier = Modifier
                    .clickable {
                        onAppClick.invoke(app)
                    }
            ) {
                Image(
                    painter = rememberDrawablePainter(app.icon),
                    contentDescription = app.displayName,
                    modifier = Modifier
                        .size(48.dp)
                        .clip(CircleShape),
                )

                Text(
                    text = app.displayName,
                    style = MaterialTheme.typography.titleSmall,
                    overflow = TextOverflow.Ellipsis,
                    maxLines = 1,
                    color = Color.White,
                )
            }
        }
    }
}
```

One note: `rememberDrawablePainter` is coming from the [Accompanist library](https://google.github.io/accompanist/drawablepainter/), not a standard Compose library.

Now, we can render this right from MainActivity:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    val apps = getInstalledApps(this)

    setContent {
        enableEdgeToEdge()

        AppDrawer(
            apps = apps,
            onAppClick = { },
        )
    }
}
```

![App Drawer Image](/launcher/app-drawer.png)

(Don't judge all of my [LeakCanaries](https://square.github.io/leakcanary/)!)

## Launching Apps

As a finishing functional touch, we need to be able to launch an app when we click on it. We can do that using the `packageName` we resolved earlier:

```kotlin
fun launchApp(app: App) {
	val launchIntent = packageManager.getLaunchIntentForPackage(app.packageName) ?: return
    launchIntent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
    context.startActivity(launchIntent)
}
```

# Wrap Up

Congratulations! At this point, you've built your own working custom Android launcher. All that's left now is to give it whatever functionality you desire. A simple exercise is that instead of rendering an AppDrawer from the start, you could put a blank home screen with the date and time and have the AppDrawer appear when you swipe up, like this:

![Pager Gif](/launcher/pager.gif)

If you'd like to see how that can be implemented, check out the [LauncherSample on GitHub](https://github.com/AdamMc331/LauncherSample)!

There's a whole world of features to explore now: Refreshing the app list as apps are installed or removed; Supporting a dock or ability to add apps to the home screen; Supporting long press or other gestures for system shortcuts, app info, and quick uninstalls. Whatever it may be that you want, you now have the skills to make your own device whatever you want it to be.