+++
date = '2026-12-21'
draft = false
title = 'Creating A System Clock In Jetpack Compose'
+++

Last week I wrote about my adventures in creating a [custom launcher](/building-custom-launcher). Part of building your own launcher on Android is displaying the system date and time:

![System Clock Image](/clock/clock.png)

Updating components in real time is an age old problem in software development, but while digging into intent filters for my last post I stumbled upon an interesting solution for a system clock. 

## Observing System Time

Using the java time libraries, we have a static function for getting the current date and time:

```kotlin
val dateTime = LocalDateTime.now()
```

How do we know when the system time changes? We could create our own flow that triggers every second, but that's a lot of polling for a value I only want to change every minute. 

We could create a flow that triggers every minute. However, depending on when the flow starts collecting, it may get slightly out of sync from the system clock. This would cause our home screen to show a different timestamp from the one on the status bar. 

I mentioned I stumbled upon the solution last week. I was looking at the [Intent](https://developer.android.com/reference/android/content/Intent) documentation and stumbled upon a few interesting intent action types:

* [ACTION_TIME_TICK](https://developer.android.com/reference/android/content/Intent#ACTION_TIME_TICK) a broadcast action that triggers every minute. 
* [ACTION_TIME_CHANGED](https://developer.android.com/reference/android/content/Intent#ACTION_TIME_CHANGED) the user changed the system time.
* [ACTION_TIMEZONE_CHANGED](https://developer.android.com/reference/android/content/Intent#ACTION_TIMEZONE_CHANGED) the user's timezone on device changed.
* [ACTION_TIMEZONE_OFFSET_CHANGED](https://developer.android.com/reference/android/content/Intent#ACTION_TIMEZONE_OFFSET_CHANGED) when the timezone offset changed, but the zone itself did not. This is common for daylight savings. 

If there are system broadcast receivers we can listen to and become aware of when the system time changes, we just need to figure out how to listen for them in our Composables.

Anywhere we have a Context, we can listen for broadcast events using [registerReceiver](https://developer.android.com/reference/android/content/Context#registerReceiver(android.content.BroadcastReceiver,%20android.content.IntentFilter)).

Start by creating a `DisposableEffect` keyed on the current `context`:

```kotlin
val context = LocalContext.current

DisposableEffect(context) {

}
```

Inside this `DisposableEffect`, define a receiver that updates the components date and time when an event is received:

```kotlin
DisposableEffect(context) {
    val receiver = object : BroadcastReceiver() {
        override fun onReceive(
            ctx: Context?,
            intent: Intent?,
        ) {
            timeText = getFormattedTime(now())
            dateText = getFormattedDate(now())
        }
    }
}
```

Define an intent filter so that our receiver only receives the broadcasts we care about:

```kotlin
DisposableEffect(context) {
    val receiver = ...

    val filter = IntentFilter().apply {
        addAction(Intent.ACTION_TIME_TICK)
        addAction(Intent.ACTION_TIME_CHANGED)
        addAction(Intent.ACTION_TIMEZONE_CHANGED)
        // Offset changed requires API 37. Omitted from the GitHub sample linked below for this reason.
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.CINNAMON_BUN) {
            addAction(Intent.ACTION_TIMEZONE_OFFSET_CHANGED)
        }
    }
}
```

Now, we can register the receiver, and then unregister on dispose:

```kotlin
DisposableEffect(context) {
    val receiver = ...

    val filter = ...

    context.registerReceiver(receiver, filter)

    onDispose {
        context.unregisterReceiver(receiver)
    }    
}
```

## Render Time

All that's left is to render the date and time. First, some helper functions to format them:

```kotlin
private fun getFormattedTime(
    time: LocalDateTime,
): String {
    return DateTimeFormatter.ofPattern("hh\nmm").format(time)
}

private fun getFormattedDate(
    date: LocalDateTime,
): String {
    return DateTimeFormatter.ofPattern("EEEE, MMMM dd, yyyy").format(date)
}
```

Next, we can render the two fields inside a `Column`:

```kotlin
@Composable
fun Clock(
    modifier: Modifier = Modifier,
) {
    var timeText by remember {
        mutableStateOf(
            getFormattedTime(LocalDateTime.now()),
        )
    }

    var dateText by remember {
        mutableStateOf(
            getFormattedDate(LocalDateTime.now()),
        )
    }

    DisposableEffect(context) { ... }

    Column(
        horizontalAlignment = Alignment.CenterHorizontally,
        modifier = modifier,
    ) {
        Text(
            text = timeText,
            style = MaterialTheme.typography.displayLargeEmphasized,
            color = Color.White,
        )

        Text(
            text = dateText,
            style = MaterialTheme.typography.titleMediumEmphasized,
            color = Color.White,
        )
    }
}
```

For the full code, you can check out the [LauncherSample](https://github.com/AdamMc331/LauncherSample/blob/development/app/src/main/java/com/adammcneilly/launchersample/DateAndTime.kt) on GitHub. 
