---
layout: post
title: "Android: Supporting Screen Rotation"
date: 2017-03-02
comments: true
tags: [Android]
---

Android apps can provide different resources for different device configurations. This note shows how I added a landscape layout to a small app and explores what happens to an Activity during a rotation.

## Add a landscape layout

In Android Studio's Project view, create an Android resource directory with the `layout` resource type and the `landscape` orientation qualifier. Android Studio places it in `res/layout-land/`.

Copy the portrait layout into that directory and adjust it for landscape. Android selects the resource that matches the current configuration.

![Select the project view][1]

![Create a landscape layout resource][2]

## Handle configuration changes

By default, Android recreates an Activity when a configuration change such as rotation requires it. The newly created Activity loads the resources for the new configuration. Save state that must survive recreation rather than relying only on fields in the Activity.

It is possible to declare selected changes in the manifest and handle them with `onConfigurationChanged()`. Doing so transfers responsibility for updating the UI and resources to the app; it is not generally necessary just to use a separate `layout-land` resource.

```java
@Override
public void onConfigurationChanged(Configuration newConfig) {
    super.onConfigurationChanged(newConfig);
    // Update UI that depends on the changed configuration.
}
```

The original example used this manifest attribute:

```xml
android:configChanges="orientation|screenSize"
```

Use this only when the app is prepared to handle the configuration change itself. For current guidance, see Android's documentation on [handling runtime changes][3].

The sample project is available on [GitHub][4].

[1]: {{ '/assets/android_screen_rotation/1.png' | relative_url }}
[2]: {{ '/assets/android_screen_rotation/2.png' | relative_url }}
[3]: https://developer.android.com/guide/topics/resources/runtime-changes
[4]: https://github.com/Ray-Young/Android/tree/master/HangmanGame
