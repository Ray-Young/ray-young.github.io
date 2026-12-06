---
layout: post
title: "Android Study Notes: Styles, Layouts, and Background Work"
date: 2017-02-06
comments: true
tags: [Android]
---

I returned to Android development after a couple of years away and found plenty to catch up on. These notes cover three topics I was exploring: reusable styles, layout attributes, and moving work off the UI thread.

> This is a 2017 example using Android's classic View-based APIs. Treat the code as a learning reference; production apps need lifecycle-aware work and cancellation.

## Define a reusable text style

Styles live in `res/values/styles.xml`. A style can inherit from a parent and provide reusable text appearance attributes:

```xml
<style name="TextStyle" parent="@android:style/TextAppearance">
    <item name="android:textSize">16sp</item>
</style>
```

You can build on a parent style and override the attributes that should differ.

## Align views in a layout

Layout containers provide attributes for positioning and aligning their child views. For example, `android:layout_alignBaseline` can align one view's text baseline with another view in a `RelativeLayout`:

```xml
android:layout_alignBaseline="@id/label"
```

The exact attributes available depend on the parent layout. Check that layout's documentation when choosing them.

## Keep long-running work off the UI thread

Activity callbacks and view updates run on the UI thread. Work that takes a noticeable amount of time should run elsewhere, and UI changes should be posted back to the UI thread. This older example shows the basic pattern:

```java
btnStart.setOnClickListener(v -> {
    Thread worker = new Thread(() -> {
        try {
            while (!Thread.currentThread().isInterrupted()) {
                Thread.sleep(3000);
                runOnUiThread(() -> {
                    simulate(i);
                    i++;
                });
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    });
    worker.start();
});
```

The example demonstrates posting a UI update with `runOnUiThread`. A real implementation also needs to stop or cancel the worker when it is no longer needed. See the current Android guidance on [processes and threads][2].

The original sample project is on [GitHub][1].

[1]: https://github.com/Ray-Young/Android_Study/tree/master/Lesson2
[2]: https://developer.android.com/guide/components/processes-and-threads
