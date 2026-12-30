+++
date = '2026-12-29'
draft = false
title = 'Debugging AdaptiveIconDrawable'
+++

Over the past few weeks I've been writing about my adventures creating an [Android launhcer](/building-custom-launcher). The next step I wanted to take was rendering [adaptive icons](https://developer.android.com/develop/ui/compose/system/icon_design_adaptive). This type of icon allows your application's icon to render differently based on device theme and capabilities. Most famously, the monochrome layer is used to apply Material You themes on your home screen, as seen on the Pixel Launcher:

![Pixel Launcher With Themed Icons](/adaptiveicons/pixellauncher.png)

> It pains me greatly that Snapchat still does not support these.

This themed rendering does not happen out of the box, as seen by the current state of our launcher which uses all colorful icons:

![Sample Launcher Behavior](/adaptiveicons/launcherstart.png)


Getting a working solution required a bit of trial and error. Instead of jumping right into a working solution, I thought it would be fun to walk through the each iteration I took to get there.

## Starting Research

The docs above for implementing your own adaptive icon reference the [AdaptiveIconDrawable](https://developer.android.com/reference/android/graphics/drawable/AdaptiveIconDrawable). This inherits from the [Drawable](https://developer.android.com/reference/android/graphics/drawable/Drawable) class many of us are familiar with, but has a few different methods, such as `getMonochrome`. Per the docs:

"Returns the monochrome version of this drawable. Callers can use a tinted version of this drawable instead of the original drawable on surfaces stressing user theming."

Let's try this in our `AppIcon` composable and see what happens.

> Note: I applied a custom filter to only request apps that use an `AdaptiveIconDrawable`, so I can be sure everything that I attempt to render is one that I believe supports theming.

```kotlin
@Composable
fun AppIcon(
    drawable: Drawable,
    contentDescription: String?,
    modifier: Modifier = Modifier,
) {
    val monochrome = (drawable as? AdaptiveIconDrawable)?.monochrome

    if (monochrome != null) {
        Image(
            painter = rememberDrawablePainter(monochrome),
            contentDescription = contentDescription,
            modifier = modifier
                .size(60.dp)
                .clip(CircleShape),
        )
    }
}
```

![Monochrome Icon Rendering](/adaptiveicons/launcheradaptive.png)

Interesting results right away! We can see some monochrome layers that are visible, but also some icons that look unchanged, like AllTrails and Analytics. This implies these are indeed `AdaptiveIconDrawable` entities, but the `monochrome` property was null. 

Let's make another pass where we tint and background the monochrome layers to see what happens:

```kotlin
@Composable
fun AppIcon(
    drawable: Drawable,
    contentDescription: String?,
    modifier: Modifier = Modifier,
) {
    val monochrome = (drawable as? AdaptiveIconDrawable)?.monochrome

    if (monochrome != null) {
        Image(
            painter = rememberDrawablePainter(monochrome),
            contentDescription = contentDescription,
            colorFilter = ColorFilter.tint(MaterialTheme.colorScheme.onPrimaryContainer),
            modifier = modifier
                .size(60.dp)
                .clip(CircleShape)
                .background(
                    color = MaterialTheme.colorScheme.primaryContainer,
                    shape = CircleShape,
                ),
        )
    }
}
```

![Themed Monochrome Icons](/adaptiveicons/themepass.png)

Apps that support a monochrome icon are now rendered with the colors I wanted, but the sizes are way off, even though the size modifier is set to the value I wanted. Chrome's icon is smaller than expected, and Drive is barely visible.

## Rendering Monochrome Layer

I was stumped on this for quite a while, until someone pointed me to how the Pixel Launcher does this, by [converting the Drawable to a Bitmap](https://cs.android.com/android/platform/superproject/+/android-latest-release:frameworks/libs/systemui/iconloaderlib/src/com/android/launcher3/icons/BaseIconFactory.kt;l=283). We can do something similar.

```kotlin
@Composable
fun AppIcon() {
    val monochrome = (drawable as? AdaptiveIconDrawable)?.monochrome

    if (monochrome != null) {
        with(LocalDensity.current) {
        	// Set the size of the parent drawable
            val size = 60.dp.roundToPx()
            drawable.setBounds(0, 0, size, size)

            // Create a bitmap entity, then a canvas, and draw the monochrome layer onto that canvas
            val bmp = createBitmap(size, size)
            val canvas = Canvas(bmp)
            monochrome.draw(canvas)

            // Render bitmap as any other image
            Image(
                bitmap = bmp.asImageBitmap(),
            )
        }
    }
}
``` 

Now all of our themed monochrome icons are rendered with the proper size!

![Themed Monochrome Icons Sized Correctly](/adaptiveicons/sized.png)

There's still some tweaks I would make. For example, you can see the Ally icon draws outside of the circle. We can solve that with a `Modifier.clip(CircleShape)` call on the `Image`.

## Adaptive Icons Without Monochrome Layer

Some apps above still don't render with the system theme. I added those same apps to the home screen of my Pixel Launcher to see what happens. They are themed by the Pixel Launcher, so we've got more work to do. 

![Themed Icons Without Monochrome Layer](/adaptiveicons/pixelthemed.png)

It's time for another step of trial and error. We know from the docs that `AdaptiveIconDrawable` supports a `foreground` and `background` layer. Let's run two tests rendering each of those layers directly and see what we get.

Here is the sample code, run for both `foreground` and `background`. 

```kotlin
@Composable
fun AppIcon() {
    val foreground = (drawable as? AdaptiveIconDrawable)?.foreground

    if (foreground != null) {
        Image(
            painter = rememberDrawablePainter(foreground),
            contentDescription = contentDescription,
            modifier = modifier
                .size(60.dp)
                .clip(CircleShape),
        )
    }
}
```

Here are the results! It was mostly what I expected, and can be used to suggest the next step forward.

![Icon Foreground And Background Layers](/adaptiveicons/layers.png)

Some things that I found interesting: 

* Analytics, Audible, and Authy all have solid background layers, but Analytics shows with a brighter background in the pixel launcher screenshot. We'll see if we have a similar problem as we test solutions.
* Audible has a slight gradient to it, and upon reflection you can see a very slight gradient in the pixel launcher screenshot as well. This was a fascinating discovery, as it implies we want our launcher to draw both the background and foreground, but tint them separately. 

## First Pass At Theming Layers

My first thought was to combine the steps above for the monochrome layer:

* Create a single bitmap and canvas
* Draw each layer to that canvas, tinted for foreground/background
* Render that bitmap

> Note: Similar to special filtering above, I added another filter to only show apps that use `AdaptiveIconDrawable`, but do not have a monochrome layer, so I can test this against each app on my device.

```kotlin
@Composable
fun AppIcon() {
    if (drawable is AdaptiveIconDrawable) {
        with(LocalDensity.current) {
            val size = 60.dp.roundToPx()
            drawable.setBounds(0, 0, size, size)

            val bmp = createBitmap(size, size)
            val canvas = Canvas(bmp)

            val backgroundColor = MaterialTheme.colorScheme.primaryContainer
            drawable.background.setTint(backgroundColor.toArgb())
            drawable.background.draw(canvas)
            val foregroundColor = MaterialTheme.colorScheme.onPrimaryContainer
            drawable.foreground.setTint(foregroundColor.toArgb())
            drawable.foreground.draw(canvas)

            Image(
                bitmap = bmp.asImageBitmap(),
                contentDescription = contentDescription,
                modifier = Modifier
                    .clip(CircleShape)
                    .size(60.dp),
            )
        }
    }
}
```

The results gave me a good chuckle. Some apps worked well (Analytics better than expected), but the daily crossword app and ChessUp are just solid circles. In addition, I don't see the gradient background on Audible that the pixel launcher shows. This is the observation that lead me to my next test.

![Themed Icon Layers](/adaptiveicons/themedlayers.png)

## Layer Alpha? 

Thinking about the fact that I can no longer see the gradient background layer from Audible, something I also see on my Euchre app in the Pixel Launcher, I wondered if each layer was being tinted but with a certain alpha value. This would explain the behavior I see for the Crossword app on the pixel launcher as well. 

We can make an easy test case for that by setting the alpha of each layer to 50%. This likely won't match the pixel launcher, but it would validate the hunch. 

```kotlin
@Composable
fun AppIcon() {
    val backgroundColor = MaterialTheme.colorScheme.primaryContainer.copy(
    	alpha = 0.5F,
    )

    val foregroundColor = MaterialTheme.colorScheme.onPrimaryContainer.copy(
    	alpha = 0.5F,
    )
    
    // ...
}
```

A test that seemed so promising... was a total flop.

![Improperly themed icon layers](/adaptiveicons/flop.png)

## Grayscale? 

Racking my brain and clicking around the AOSP code pointer earlier I stumbled upon [MonochromeIconFactory](https://cs.android.com/android/platform/superproject/+/android-latest-release:frameworks/libs/systemui/iconloaderlib/src/com/android/launcher3/icons/MonochromeIconFactory.java;l=65). This sounded promising, but a lot of the code was going over my head. One code comment mentioned creating a grayscale version of the icon, and this started to seem promising as the icons I'm trying to replicate appear as if they have a grayscale/black and white feel to them, but then tinted to the system theme. I found this [StackOverflow answer](https://stackoverflow.com/a/4951839/3131147) for creating a grayscale drawable, and tried that inside my AppIcon:

```kotlin
@Composable
fun AppIcon() {
	val colorMatrix = ColorMatrix().apply {
        setSaturation(0F)
    }
    val colorFilter = ColorMatrixColorFilter(colorMatrix)
    
    val backgroundColor = MaterialTheme.colorScheme.primaryContainer
    drawable.background.colorFilter = colorFilter
    drawable.background.setTint(backgroundColor.toArgb())
    drawable.background.draw(canvas)
    
    val foregroundColor = MaterialTheme.colorScheme.onPrimaryContainer
    drawable.foreground.colorFilter = colorFilter
    drawable.foreground.setTint(foregroundColor.toArgb())
    drawable.foreground.draw(canvas)

    // ...
}
```

We got closer! This achieved the grayscale goal, but now I've lost the system theming entirely. 

![Grayscale App Icons](/adaptiveicons/colorfilter.png)

## Tint Grayscale?

I looked around to see if I could keep this Grayscale concept, but with a tint. I could do that by applying a colorfilter tint on the Image composable itself. I had to play around with the `BlendMode` to discover that `Multiply` was the closest (so far) to what I wanted!


```kotlin
@Composable
fun AppIcon() {
	drawable.background.colorFilter = grayscaleColorFilter
    drawable.background.draw(canvas)

    drawable.foreground.colorFilter = grayscaleColorFilter
    drawable.foreground.draw(canvas)

    val tintColor = MaterialTheme.colorScheme.onPrimaryContainer

    Image(
        bitmap = bmp.asImageBitmap(),
        contentDescription = contentDescription,
        colorFilter = ColorFilter.tint(
            color = tintColor,
            blendMode = BlendMode.Multiply,
        ),
        modifier = Modifier
            .clip(CircleShape)
            .size(60.dp),
    )
}
```

Results:

![Tinted Grayscale Images](/adaptiveicons/imagetint.png)

## Back To The Docs

This current path seemed the most promising, but still wasn't matching the Pixel Launcher and was still slightly off from my desired behavior. So I went straight to the docs for [BlendMode](https://developer.android.com/reference/android/graphics/BlendMode) to understand what this was really doing. Reading each and every mode type, one stood out to me, `BlendMode.Color`:

![BlendMode.Color docs](/adaptiveicons/colordocs.png)

## Close Enough?

Let's try this, and bring in all app icons again to see how it looks against the monochrome layer solutions:

![Good Enough Image](/adaptiveicons/goodenough.png)

There's still some differences from the Pixel Launcher. The crossword app doesn't appear to be tinted at all. Audible is brighter than it appears in the Pixel Launcher, too. We also discovered some apps that still don't use `AdaptiveIconDrawable` at all. However, I think at this point we're going to call this good enough, because I'm out of ideas. If you have any, I'd love to hear them over on [BlueSky!](https://bsky.app/profile/adammc.bsky.social)

## One More Idea

For apps that don't use `AdaptiveIconDrawable`, can we still use this grayscale and tint idea, to make the entire app drawer themed? Let's see what happens. 

![All Icons Themed](/adaptiveicons/themeall.png)

Oh yeah, that'll do. 

Check out the final solution on GitHub via this PR: https://github.com/AdamMc331/McLauncher/pull/39





