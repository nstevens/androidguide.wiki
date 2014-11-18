# Introduction
Prismatic just released our first native Android app! Download it [here](https://play.google.com/store/apps/details?id=com.Prismatic.android) 

This is the internal guide I wrote to motivate some early Android decisions and educate everyone on the platform.  Most of this will be very basic for those with Android experience, but we're releasing it incase you're interested in starting your own Android app and figuring out where to start.

I'm very proud that while the team started with no production Android experience, everyone (engineering, design and marketing) all committed production code to this app.

Let us know if you have any feedback or additions! nick@getprismatic.com

# Summary
### Getting setup
* Get your computer & environment set up to commit code! This covers git, Android Studio and Geny Motion setup - [LINK](#getting-set-up)

### Early Android App Decisions & Goals
* We've chosen to support all devices Android 4.0 (API 15) and above - [Details](#our-app-will-support-android-40-api-15-and-above)
* We prefer stock and widely supported libraries over 'rolling our own' whenever possible - [Details](#we-prefer-stock-and-widely-supported-libraries-over-rolling-our-own-whenever-possible)
* We are creative and take advantage of the unique attributes of Android and new ideas we want to implement. - [Details](#we-are-creative-and-take-advantage-of-the-unique-attributes-of-android)
* All designs are relative and focus on fragment reuse - [Details](#all-designs-are-relative-and-focus-on-fragment-reuse)
* We'll use the play store to beta test with real users as early as possible. - [How](#using-the-play-store-for-alpha--beta-testing)

### General Android education & resources
* **Android libraries:** There are all the libraries we use in the app today - [LINK](https://github.com/nstevens/androidguide/wiki/Libraries)
* **Design resources:** fonts, colors, icons, stencils for sketch and photoshop etc: [LINK](#design-templates)
* **General education** and other android resources - [LINK](#general-education-and-other-guides)

### Day to day tips
* **dp & sp:** remember to always use density independent pixels (dp) with all measurements and scale-independent pixels (sp) with fonts. dp is your friend but will still require specific testing, and there are tools for when you want to generate assets at multiple densities - [LINK](#dp--sp)
* **generating assets:** assets needs to be generated in multiple sizes for the different screen density buckets.  there are tools for doing it automatically from sketch & photoshop - [LINK](#generating-assets)
* **user facing strings:** they should all be in one file for easy editing and translation - [LINK](#generating-assets)
* **start & end vs left & right:** in xml, those two are the same thing(s) and should always have the same measurements.  They are specifically there to support right to left languages - [LINK](#right-to-left-language-support)

# Getting set up
* If you need to get git & github set up, follow [this guide](https://github.com/Prismatic/wiki/wiki/git-&-github-at-Prismatic-for-non-eng)
* Install both Android Studio (IDE for developing code) and Genny Motion on your computer: ([guide](https://github.com/Prismatic/wiki/wiki/Setting-up-Android-Studio-and-Genymotion)).

We started playing around with Android when Android Studio was 0.3.6 and now it's at a much more stable 0.9.3.  We prefer it to Eclipse and other solutions as it successfully abstracts the user away from some more messy Android internals and has some unique features that help the visual design and testing process easier.  For now, we stay on the default 'Beta' channel that updates every couple of weeks. 

# Early Android App Decisions & Goals
### Our app will support Android 4.0 (API 15) and above
This equates to ~90% of internet connected Android devices as of November, 2014. ([source](https://developer.android.com/about/dashboards/index.html))

Android has gone through a lot of rapid change with each of it’s 10 major versions. [Comprehensive ArsTechnica 'History of Android'](http://arstechnica.com/gadgets/2014/06/building-android-a-40000-word-history-of-googles-mobile-os/)

The latest version is Android 5.0, released in October, 2014.  With Android 4.0, Google made a concrete push to standardize widely used techniques, libraries and UI elements.  Writing an app for pre 4.0 often means 2x the amount of code as well as the code you need to write for post 4.0 devices.  Starting an app now and concretely not supporting older versions will save us a lot of implementation and compatibility/QA time.

### We prefer stock and widely supported libraries over 'rolling our own' whenever possible.
Since Android is not owned by one device company, every top manufacturer has tried to differentiate themselves from others by writing custom ‘wrappers,’ launchers, etc on top of the Android Open Source Platform (AOSP).  This means that two Android users with devices made by different manufacturers can have wildly different experiences.  On top of that, service providers (Verizon, Sprint, etc) add their own apps and experiences to differentiate themselves as well.

**For design:** this means that overly optimizing for certain devices, even top devices, is a mistake.  We need to understand what UI and visual patterns are global or device specific and use that information appropriately.

**For both design & engineering:** that means that when you 'roll your own,'' you often spend a majority of your time ensuring that it works with the range of devices, screens, apps, etc that people have on their phone.  Instead, using supported stock components means that this strain is largely abstracted away from us.  

This does not mean we can't be creative.  There are so many options and customizations even within stock & widely supported libraries.

[These](https://github.com/nstevens/androidguide/wiki/Libraries) are the libraries the Prismatic Android app uses today.

### We are creative and take advantage of the unique attributes of Android
Unique Android attributes include global share intents for info coming into and leaving our app, back button and navigation between apps, rich notifications, fragments and scalable design across screen sizes and densities. [@Stammy](twitter.com/stammy) has a good overview of unique attributes [here](http://paulstamatiou.com/android-is-better/).

### All designs are relative and focus on fragment reuse
‘Relative’ so that they can fit with the range of screen size and densities ([details](http://developer.android.com/guide/practices/screens_support.html)).

Fragment reuse means we can stack views on top of each other on a phone but potentially resize and put different fragments together on larger tablets without having to code custom layouts [Android guide](http://developer.android.com/training/basics/fragments/index.html)

### Using the Play Store for alpha & beta testing
At Prismatic, we use the Play Store to internally dog food the latest builds (alpha channel) and test newly implemented ideas with a handful of invited beta testers (beta channel) before rolling the changes to everyone (prod channel).

Instructions to set up your own channels are [here](https://github.com/nstevens/androidguide/wiki/Play-Store-Alpha-&-Beta-Channel).

# General Android templates & education
### Design templates
* Google official Phone & Tablet stencils, Photoshop mocks, Action Bar Icons, wear materials, style guide and Color pallete - [LINK](https://developer.android.com/design/downloads/index.html)
* Sketch Material Design template - [LINK](http://www.sketchappsources.com/free-source/653-android-l-tablet-ui-template.html)

### General education and other guides
* Good 'designing for android' intro - [slideshare link](http://www.slideshare.net/yiibu/designing-for-diversity-how-to-stop-worrying-and-embrace-the-android-revolution/86)
* Tumblr of 'beautifully designed' android apps - [link](http://androidniceties.tumblr.com/)
* Great blog about Android UI patterns - [link](http://www.androiduipatterns.com/) 
* Mobile UI patterns blog that has good Android examples - [link](http://www.mobile-patterns.com/)
* Official Android UI guideline - [link](http://developer.android.com/design/index.html)
* Android stencils - [link](http://developer.android.com/design/downloads/index.html)
* Custom Android libraries we could use - [link](http://www.androidviews.net/)
* Android developer blog - [link](http://android-developers.blogspot.com/)
* Vogella's Dev Tutorials - [link](http://www.vogella.com/tutorials/android.html)

# Day to day tips
### dp & sp
([from stackoverflow](http://stackoverflow.com/a/2025541/2561578))  

**dp - Density-independent Pixels** - an abstract unit that is based on the physical density of the screen. These units are relative to a 160 dpi screen, so one dp is one pixel on a 160 dpi screen. The ratio of dp-to-pixel will change with the screen density, but not necessarily in direct proportion (see *3). Note: The compiler accepts both "dip" and "dp", though "dp" is more consistent with "sp".  

**sp - Scale-independent Pixels** - this is like the dp unit, but it is also scaled by the user's font size preference. It is recommend you use this unit when specifying font sizes, so they will be adjusted for both the screen density and user's preference.  

*1 Android documentation is pretty adamant about using sp with text, and it makes sense for things like full view body text.  I wonder if it's smart to use it for things that we truncate, especially to one line. Maybe a user with a large font preference would only get a couple words?  Do we maybe allow more than one line (and instead limit by number of words or something)? I don't know.  

*2 never use anything but dp & sp unless you absolutely have to.    

*3 Another good note: "The scaling that occurs for these depends not on the devices real density (dpi) but on which "bucket" of densities it falls into (see below). This can cause some problems handling screens that are significantly different but get bucketed the same.”

![](http://i.imgur.com/LkBSmEE.png)

### Generating assets
If you're generating an actual 'drawable' (png, jpg, etc) from sketch: you need to generate a couple different sizes for the range of density buckets  

luckily there's a [sketch plugin](https://github.com/pixi-stix/sketch-mobile-assets  ) & [photoshop plugin](http://www.cutandslice.me/) that will do exactly that for you!

If you want to specifically generate app icon in multiple sizes: [link](http://romannurik.github.io/AndroidAssetStudio/icons-launcher.html)

If you want to compare a specific pixel measurement in one DPI to another, there's a [handy calculator](http://jennift.com/dpical.html)

Longer guide about all this: [link](http://developer.android.com/training/multiscreen/screendensities.html)

### User facing strings
We put **all** the user facing strings (or messages) in the `res/values/strings.xml` file.  Having it in one file (instead of distributed in the code) makes it easier to make changes and also translate our app into other languages.

A key is to never subdivide strings into multiple parts:

> After reading that part about localized format strings, you may be tempted to take a clever, DRY approach by creating reusable grammar templates like `"{Noun} {Verb} {Noun}", and localizing each word individually...

> **DON'T.** This cannot be stressed enough: don't subdivide localized strings. Context will be lost, grammatical constructions will be awkward and unidiomatic, verbs will be incorrectly conjugated, and you'll have missed the point entirely—taking great effort to make something worse than if you hadn't bothered in the first place.

(advice from [NSHipster - No Madlibs section](http://nshipster.com/nslocalizedstring/))

## Right to left language support
In XML, xxleft == xxstart and xxright ==xxend  

So, for example: `android:paddingLeft` is the same as `android:paddingStart`.  **Whenever you have one, you should have the other and both should be set to the same value.**

The reason to have both is to support translation (and specifically right to left languages hence the 'start' and 'end') while also supporting older android versions that look for 'left' and 'right'.  

Reasons:

![](http://i.imgur.com/b0ogonl.png)

Full details in [this blogpost](http://android-developers.blogspot.com/2013/03/native-rtl-support-in-android-42.html)