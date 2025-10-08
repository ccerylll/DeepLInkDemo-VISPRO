# Flutter Deep Linking Demo (Android) - Using app_links

## Lab Activity Summary

This Flutter app demonstrates deep linking functionality using the `app_links` package instead of the deprecated `uni_links` package. The app can handle custom URL schemes like `myapp://details/42` and `myapp://profile/alex`.

## Features Implemented

- ✅ Basic deep linking with custom URL scheme (`myapp://`)
- ✅ Details screen navigation (`myapp://details/[id]`)
- ✅ Profile screen navigation (`myapp://profile/[username]`) - Extension Challenge
- ✅ Real-time link parsing while app is running
- ✅ Cold start link handling when app is launched from a link

## Testing Commands

To test the deep links using ADB (Android Debug Bridge):

```bash
# Test details screen
adb shell am start -a android.intent.action.VIEW -d "myapp://details/42" com.example.deeplink

# Test details with different ID
adb shell am start -a android.intent.action.VIEW -d "myapp://details/123" com.example.deeplink

# Test profile screen (Extension Challenge)
adb shell am start -a android.intent.action.VIEW -d "myapp://profile/alex" com.example.deeplink
```

Replace `com.example.deeplink` with your actual package name found in `android/app/src/main/AndroidManifest.xml`.

## Reflection Questions

### Concept Check

**1. What is the difference between a route inside Flutter and a deep link at the Android level?**

A Flutter route is an internal navigation mechanism within the app that manages screen transitions using the Navigator widget. It operates entirely within the Flutter framework using named routes like `/details` or programmatic navigation with `MaterialPageRoute`.

An Android deep link operates at the operating system level through intent filters defined in the AndroidManifest.xml. It allows external apps, browsers, or the system to launch specific screens in your app using custom URL schemes like `myapp://details/42`. The deep link serves as a bridge between the external world and your Flutter app's internal routing system.

**2. Why does Android need an intent filter?**

Android needs intent filters to register which URL schemes and patterns your app can handle. When a user clicks a link or another app tries to open a URL, Android uses the intent filter system to determine which app(s) can process that specific URL scheme. Without intent filters, Android wouldn't know that your app can handle `myapp://` URLs, so the links would fail or open in a browser instead of launching your app.

### Technical Understanding

**3. Explain the role of the app_links package.**

The `app_links` package serves as a bridge between Android's intent system and Flutter's Dart code. It provides:

- `getInitialLink()`: Retrieves the URL that launched the app (cold start scenarios)
- `uriLinkStream`: A stream that listens for new deep links while the app is running (warm start scenarios)
- Cross-platform support for both Android and iOS deep linking
- Automatic parsing of incoming URLs into Uri objects that Flutter can process

The package abstracts away the platform-specific code needed to communicate with Android's intent system, making it easy to handle deep links in pure Dart code.

**4. What happens if a deep link is opened while the app is already running?**

When a deep link is opened while the app is already running, the `uriLinkStream` from the `app_links` package immediately receives the new URI. The app doesn't restart; instead, it processes the link in real-time through the stream listener. In our implementation, `_handleIncomingLink()` is called, which:

1. Updates the status text to show the received link
2. Parses the URI to determine the destination (details or profile)
3. Uses `Navigator.push()` to navigate to the appropriate screen
4. Maintains the existing navigation stack (user can press back to return to previous screen)

### Debugging Insight

**5. Suppose your adb command opens the app but it doesn't navigate to the detail page. What part of your code or manifest would you check first, and why?**

I would first check the **AndroidManifest.xml intent filter configuration** because this is the most common point of failure. Specifically, I'd verify:

1. **Scheme and host matching**: Ensure `android:scheme="myapp"` and `android:host="details"` exactly match the URL being tested
2. **Required categories**: Confirm both `DEFAULT` and `BROWSABLE` categories are present
3. **Action**: Verify `android.intent.action.VIEW` is specified

If the manifest is correct, I'd then check the **Flutter code**:
- Verify `_appLinks.getInitialLink()` and `uriLinkStream` are properly set up in `initAppLinks()`
- Confirm `_handleIncomingLink()` is correctly parsing `uri.host` and `uri.pathSegments`
- Check that `Navigator.push()` has access to a valid context

The manifest is the first checkpoint because if Android can't route the intent to your app, the Flutter code never gets a chance to run.

## Extension Challenge Completed

✅ **Additional Deep Link Type**: Profile page support

- **URL Pattern**: `myapp://profile/[username]` 
- **Screen**: `ProfileScreen` that displays "Hello, [username]!"
- **Test Command**: `adb shell am start -a android.intent.action.VIEW -d "myapp://profile/alex" com.example.deeplink`

The implementation includes:
- Additional intent filter in AndroidManifest.xml for the profile host
- ProfileScreen widget with username parameter
- Extended `_handleIncomingLink()` logic to handle both details and profile links

## Wrap-Up Summary

Deep linking successfully integrates Flutter's internal navigation system with Android's intent filter mechanism, creating a seamless bridge between external URLs and internal app screens. This is particularly useful for scenarios like push notification actions (tap notification → open specific screen), social media shared links (share product → open product details), and authentication redirects (email verification → open success page).

The most challenging aspect was understanding the relationship between Android's intent system and Flutter's navigation context, particularly ensuring the Navigator has proper context access when handling cold-start deep links. This was solved by using a StatefulWidget for the main app and calling navigation operations within the widget's context after the widget tree is built.

Using `app_links` instead of the deprecated `uni_links` provides better stability, maintained support, and consistent behavior across Flutter versions, making it the recommended choice for new deep linking implementations.
