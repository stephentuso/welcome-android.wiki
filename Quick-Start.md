## Include in your project

Gradle:

```groovy
compile 'com.stephentuso:welcome:0.7.3'
```

If you use proguard, add the following to your proguard rules

```
-keepclassmembers class * extends com.stephentuso.welcome.ui.WelcomeActivity {
    public static java.lang.String welcomeKey();
}
```

## Extend WelcomeActivity

Create a new class that extends `WelcomeActivity` (no need for a layout file) and add it to `AndroidManifest.xml`*:

```xml
<activity android:name=".MyWelcomeActivity"
    android:theme="@style/WelcomeScreenTheme"/>
```

*You must set the theme as shown above if you want swipeToDismiss to show the activity beneath. The theme from the manifest will be overridden and have no effect on the other styles of the welcome screen (that will change in 1.0).*

Override the Activity's `configuration()` method. Use `WelcomeScreenBuilder` to build a configuration:

```java
@Override
protected WelcomeScreenConfiguration configuration() {
    return new WelcomeScreenBuilder(this)
            .theme(R.style.WelcomeScreenTheme_Light)
            .defaultBackgroundColor(R.color.background)
            .titlePage(R.drawable.logo, "Title")
            .basicPage(R.drawable.photo1, "Header", "More text.", R.color.red)
            .basicPage(R.drawable.photo2, "Lorem ipsum", "dolor sit amet.")
            .swipeToDismiss(true)
            .build();
}
```

## Show the screen

Welcome screens are started with `WelcomeScreenHelper`. `onSaveInstanceState` is needed to be sure only one instance of the welcome screen is started. Add the following to the Activity you want to show the welcome screen before (probably your launcher activity):

```java
WelcomeScreenHelper welcomeScreen;

@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    welcomeScreen = new WelcomeScreenHelper(this, MyWelcomeActivity.class);
    welcomeScreen.show(savedInstanceState);
    ...
}

@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    welcomeScreen.onSaveInstanceState(outState);
}
```

This will show the screen the first time the activity is launched, and never again once it has been completed or skipped. Use `.forceShow()` to always show the screen.

If you have issues with the buttons/indicator being covered by the nav bar, use one of the .SolidNavigation welcome screen themes.