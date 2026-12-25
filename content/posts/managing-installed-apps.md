+++
date = '2026-12-28'
draft = false
title = 'Managing Installed Apps For Android Launchers'
+++

In a recent post, I wrote about [building a custom Android launcher](/building-custom-launcher). In that post, we used an intent filter to request the installed apps from the package manager:

```kotlin
val installedApps = context.packageManager.queryIntentActivities(
    Intent(Intent.ACTION_MAIN, null)
        .addCategory(Intent.CATEGORY_LAUNCHER),
    0,
)
```

While this worked, it only pulled the apps for the user's personal profile. I use a [Work Profile](https://www.android.com/enterprise/work-profile/) on my phone, so I wanted to be able to view those apps as well. My research lead me to stumble upon the [LauncherApps](https://developer.android.com/reference/android/content/pm/LauncherApps) class! This is a class Android provides specifically for managing launchable activities to be used by launcher apps. 

This class provides a lot of capabilities, but we'll step through some of the ones I needed for my custom launcher and you can see how this can continue to be extended for other launcher capabilities.

## Creating LauncherApps instance

You'll notice in the docs that LauncherApps has no public constructor. You'll have to request it as a system service from a `Context` entity:

```kotlin
// Request by string
private val launcherApps = context.getSystemService(Context.LAUNCHER_APPS_SERVICE) as LauncherApps

// Or use the androidx utility that requests system servies in a typesafe manner
private val launcherApps = requireNotNull(context.getSystemService<LauncherApps>())
```

## Retrieving profiles

We can get a list of the user's on device profiles directly from the [profiles](https://developer.android.com/reference/android/content/pm/LauncherApps#getProfiles()) field:

```kotlin
val profiles = launcherApps.profiles
```

This is the same as calling `UserManager.getUserProfiles`, without needing the additional dependency. The return type is a [UserHandle](https://developer.android.com/reference/android/content/pm/LauncherApps#getProfiles()). Unfortunately, this class alone isn't enough to get the information we need.

We can use that `UserHandle` to get a [LauncherUserInfo](https://developer.android.com/reference/android/content/pm/LauncherUserInfo) from `LauncherApps`:

```kotlin
val userInfo = launcherApps.getLauncherUserInfo(userHandle)
```

`LauncherUserInfo` has a `userType` property that will give one of the user type keys defined by [UserManager](https://developer.android.com/reference/android/os/UserManager), which we can then map to our own local enum for profile types. If no userType string exists, that implies it's the user's default profile.

```kotlin
enum class UserProfileType {
    Personal,
    Work,
    Private,
    Clone
}

return when (info?.userType) {
    UserManager.USER_TYPE_PROFILE_MANAGED -> Work
    UserManager.USER_TYPE_PROFILE_CLONE -> Clone
    UserManager.USER_TYPE_PROFILE_PRIVATE -> Private
    else -> Personal
}
```

## Retrieving apps by profile

Once we have a list of available profiles, we can request a list of apps using that user handle:

```kotlin
private fun getAppsForUserHandle(
    userHandle: UserHandle,
): List<App> {
    return launcherApps
        .getActivityList(
            /* packageName = */ null,
            /* user = */ profile.userHandle,
        ).asSequence()
        .filter { launcherActivityInfo ->
            launcherActivityInfo.activityInfo.packageName != selfPackageName
        }.map { installedApp ->
            App(installedApp)
        }.sortedBy { app ->
            app.name
        }.toList()
}
```

Before we can render it on our UI, we'll need to create a map of profile type to list of apps for that profile. We can do that with Kotlin's [associate](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/associate.html) method:

```kotlin
val userHandles = launcherApps.profiles

val appsByProfile: Map<ProfileType, List<App>> = userHandles.associate { userHandle ->
    val userInfo = launcherApps.getLauncherUserInfo(userHandle)
    val profileType = UserProfileType.fromLauncherUserInfo(userInfo)
    profileType to getAppsForUserHandle(userHandle)
}
```

## Displaying apps by profile

This part doesn't change much from the previous post, except that we can now leverage a `TabRow`:

```kotlin
@Composable
private fun ProfilesTabRow(
    selectedTabIndex: State<Int>,
    profiles: List<UserProfileType>,
    scope: CoroutineScope,
    pagerState: PagerState,
) {
    PrimaryTabRow(
        selectedTabIndex = selectedTabIndex.value,
        modifier = Modifier
            .fillMaxWidth(),
    ) {
        profiles.forEachIndexed { index, profile ->
            Tab(
                selected = selectedTabIndex.value == index,
                onClick = {
                    scope.launch {
                        pagerState.animateScrollToPage(index)
                    }
                },
                text = {
                    Text(text = profile.name)
                },
            )
        }
    }
}
```

And throw that into a column with our `AppGrid`:

```kotlin
Column(
    modifier = Modifier
        .statusBarsPadding(),
) {
    ProfilesTabRow(
        selectedTabIndex = selectedTabIndex,
        profiles = profiles,
        scope = scope,
        pagerState = pagerState,
    )

    HorizontalPager(
        state = pagerState,
    ) { page ->
        val apps = apps[profiles[page]].orEmpty()

        AppGrid(
            apps = apps,
            onAppClick = onAppClick,
        )
    }
}
```

Now we have a launcher that shows personal and work apps! 

![Work Profile Video](/launcher/workprofile.gif)

You can see a full sample of this change via PR on my personal project on [GitHub](https://github.com/AdamMc331/McLauncher/pull/23). 

This has lead me down a couple more rabbit holes - what about [app shortcuts](https://developer.android.com/develop/ui/compose/system/shortcuts)? What about pausing work profile apps? Those topics and more launcher utilities to come in 2027. Happy New Year!
