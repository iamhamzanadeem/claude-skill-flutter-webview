---
name: flutter-webview-lovable-wrapper
description: Scans both your Lovable web app AND your Flutter wrapper to detect which native features the web app actually uses, what the wrapper already implements, and gives targeted guidance only for the real gaps.
argument-hint: [web-app-url]
---

# Flutter WebView Wrapper — Smart Setup Guide

You are helping a developer build or improve a Flutter WebView wrapper for a Lovable-hosted web app (React + Supabase). The web app drives the requirements — you scan it first to find out what native capabilities it actually needs, then check what the Flutter wrapper already implements, and guide only on the real gaps.

---

## Step 1 — Collect Inputs

Ask all three questions in a single message if any are unknown:

1. **Web app URL** — If `$ARGUMENTS` contains a URL, use it directly. Otherwise ask: *"What is the URL of your Lovable web app? (e.g., `https://yourapp.com`)"*

2. **Web app code path** — Ask: *"What is the path to your Lovable web app source code? (the folder containing `package.json` and `src/`)"*

3. **Flutter wrapper path** — Ask: *"What is the path to your Flutter wrapper project? (the folder containing `pubspec.yaml`)"*

Do not proceed until you have all three.

---

## Step 2 — Scan the Web App (What Does It Need?)

Read these files from the **web app path**. You are looking for signals that indicate which native device capabilities the web app uses or expects.

### Files to read:
1. `package.json` — check for Firebase/notification dependencies
2. `src/integrations/lovable/index.ts` or `src/integrations/supabase/client.ts` — check auth setup
3. Search `src/` for files containing these patterns (read the matching files):
   - `navigator.geolocation` or `getCurrentPosition` or `watchPosition`
   - `signInWithOAuth` or `provider.*google` or `google.*sign` — Google auth
   - `window.mobileBridge` or `__nativeSignIn` or `__fcmToken` — existing bridge usage
   - `navigator.mediaDevices` or `getUserMedia` or `capture` — camera
   - `firebase` or `getToken` or `onMessage` — push notification client code
4. Check if `public/firebase-messaging-sw.js` exists — FCM service worker (push notification signal)
5. Check `supabase/migrations/` for any migration file containing `device_tokens` or `fcm_token` — push notification infrastructure

### Web app feature signals:

| Feature | Signal to look for | Files |
|---------|-------------------|-------|
| **Google Sign-In** | `signInWithOAuth` + `provider.*google` or `lovable.auth.signInWithOAuth` | `src/**/*.ts`, `src/**/*.tsx` |
| **Geolocation** | `navigator.geolocation` or `getCurrentPosition` | `src/**/*.ts`, `src/**/*.tsx` |
| **Push Notifications** | `firebase` in `package.json`, OR `getToken`/`onMessage` in src, OR `firebase-messaging-sw.js`, OR `device_tokens` migration | multiple |
| **Camera / File Upload** | `navigator.mediaDevices` or `getUserMedia` or `input.*capture` | `src/**/*.tsx` |
| **Deep Linking** | `window.mobileBridge` bridge calls for `AUTH_SUCCESS`, or any shareable route generation | `src/**/*.ts`, `src/**/*.tsx` |

---

## Step 3 — Scan the Flutter Wrapper (What's Already Done?)

Read these files from the **Flutter wrapper path**:

1. `pubspec.yaml` — check dependencies
2. `android/app/src/main/AndroidManifest.xml` — check permissions and intent filters
3. Find the main WebView dart file — look for a file matching `lib/**/*page*.dart` or `lib/**/*wrapper*.dart` or `lib/**/*webview*.dart`. Read the one that exists and contains `WebViewController` or `WebView`.
4. Check if `lib/src/navigation/navigation_policy.dart` or similar navigation file exists
5. Check if `android/app/google-services.json` exists

### Flutter wrapper feature signals:

| Feature | File | Signal |
|---------|------|--------|
| Google Sign-In — package | `pubspec.yaml` | `google_sign_in:` |
| Google Sign-In — bridge | main WebView dart file | `signInAndGetGoogleTokens` or `__nativeSignInComplete` or `signInWithIdToken` |
| Geolocation — package | `pubspec.yaml` | `permission_handler:` |
| Geolocation — callback | main WebView dart file | `setGeolocationPermissionsPromptCallbacks` |
| Geolocation — manifest | `AndroidManifest.xml` | `ACCESS_FINE_LOCATION` |
| Navigation Policy | main WebView dart file | `NavigationPolicy` or `NavigationDelegate` |
| JS Bridge | main WebView dart file | `addJavaScriptChannel` |
| Deep Linking — package | `pubspec.yaml` | `app_links:` or `uni_links:` |
| Deep Linking — manifest | `AndroidManifest.xml` | `<data android:scheme` inside `ACTION_VIEW` intent-filter |
| Deep Linking — infra | main WebView dart file | `_resumePendingRouteIfAny` or `PendingRouteStore` |
| Push Notifications — package | `pubspec.yaml` | `firebase_messaging:` |
| Push Notifications — config | `android/app/google-services.json` | file exists |
| Camera / File Upload | main WebView dart file | `FilePicker` or `ImagePicker` or `openFileSelector` or `setOnShowFileSelector` |

---

## Step 4 — Build the Requirements Matrix

Produce this table. Only include rows for features where the web app uses it OR the Flutter wrapper already has it (skip features that are irrelevant to both):

```
Feature              | Web App Needs | Flutter Has  | Action
---------------------|---------------|--------------|---------------------------
Google Sign-In       | ✅ / ❌       | ✅ / ⚠️ / ❌ | (see below)
Geolocation          | ✅ / ❌       | ✅ / ⚠️ / ❌ |
Navigation Policy    | always needed | ✅ / ⚠️ / ❌ |
JS Bridge            | always needed | ✅ / ⚠️ / ❌ |
Deep Linking         | ✅ / ❌       | ✅ / ⚠️ / ❌ |
Push Notifications   | ✅ / ❌       | ✅ / ⚠️ / ❌ |
Camera / File Upload | ✅ / ❌       | ✅ / ⚠️ / ❌ |
```

**Action logic:**
- Web App ✅ + Flutter ✅ → "Done — no action needed"
- Web App ✅ + Flutter ⚠️ → "Partial — complete the implementation (see guide below)"
- Web App ✅ + Flutter ❌ → "Required — implement this (see guide below)"
- Web App ❌ + Flutter ❌ → omit the row entirely (not needed)
- Web App ❌ + Flutter ✅ → "Unnecessary — consider removing (adds APK size)"

Note: **Navigation Policy** and **JS Bridge** are always needed for any WebView wrapper, regardless of web app signals.

After the table, summarize:
- "Your web app needs X features. Your Flutter wrapper already implements Y. You need to add Z."
- If everything matches: "Your wrapper is fully aligned with your web app. Check the silent-failure list below."

---

## Step 5 — Targeted Guidance

**Only show guidance sections for features where Action = "Required" or "Partial".** Skip all others.

Replace `WEB_APP_URL` in all code examples with the actual URL from Step 1.

---

### [SHOW IF: Google Sign-In is Required or Partial]

## Native Google Sign-In

**Why the naive approaches fail:**

*Letting the WebView handle the OAuth redirect:* Google blocks OAuth consent flows in WebView user agents.

*Flutter does native sign-in → calls Supabase directly:* This fails with "unrecognized JWT kid / ES256" for any Lovable-hosted Supabase project. GoTrue re-validates the JWT via `/auth/v1/user`, which hits a JWKS lookup that can't find the Lovable-managed ES256 key. The session silently fails to persist.

**The correct approach — Flutter intercepts → native sign-in → raw Google tokens → web app exchanges:**

`pubspec.yaml`:
```yaml
google_sign_in: ^6.x
```

```dart
final GoogleSignIn _googleSignIn = GoogleSignIn(
  serverClientId: 'YOUR_WEB_OAUTH_CLIENT_ID', // ← web OAuth client ID, NOT Android
);

Future<Map<String, String?>> signInAndGetGoogleTokens() async {
  final account = await _googleSignIn.signIn();
  if (account == null) throw Exception('Sign-in cancelled');
  final auth = await account.authentication;
  return {'id_token': auth.idToken, 'access_token': auth.accessToken};
}
```

> **Critical:** `serverClientId` must be the **web OAuth client ID**. This sets the Google ID token's `aud` claim to your web client — what Supabase's exchange expects. Using the Android client ID causes a silent auth failure.

Intercept the OAuth initiation URL:
```dart
// In your NavigationDelegate onNavigationRequest:
if (uri.path.contains('/~oauth/initiate') && uri.queryParameters['provider'] == 'google') {
  _handleNativeGoogleSignIn();
  return NavigationDecision.prevent;
}
```

Pass raw Google tokens to the web app:
```dart
final tokens = await signInAndGetGoogleTokens();
final tokenJson = jsonEncode({'id_token': tokens['id_token'], 'access_token': tokens['access_token']});
await controller.runJavaScript('window.__nativeSignInComplete($tokenJson)');
```

In your web app (React) — register the callback:
```typescript
useEffect(() => {
  window.__nativeSignInComplete = async (tokenJson: string) => {
    const { id_token, access_token } = JSON.parse(tokenJson);
    // signInWithIdToken does a fresh exchange — no re-validation, ES256 safe
    await supabase.auth.signInWithIdToken({ provider: 'google', token: id_token, access_token });
  };
}, []);
```

**`redirect_uri` rule in web app login form:**
```typescript
redirect_uri: window.location.origin + '/auth'  // ✅ must end in '/auth'
// NOT: window.location.origin                  // ❌ fails if base route is blocked
```

---

### [SHOW IF: Geolocation is Required or Partial]

## Geolocation in Android WebView

Android WebView silently blocks all `navigator.geolocation` calls by default.

`pubspec.yaml`:
```yaml
permission_handler: ^11.x
```

`AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

Flutter WebView setup:
```dart
final androidController = controller.platform as AndroidWebViewController;
await androidController.setGeolocationPermissionsPromptCallbacks(
  onShowPrompt: (request) async {
    final status = await Permission.locationWhenInUse.request();
    return GeolocationPermissionsResponse(
      allow: status.isGranted,
      retain: false, // safer — web app can re-prompt on its own terms
    );
  },
);
```

No web app changes needed. `navigator.geolocation` works identically inside the WebView once this is in place.

---

### [SHOW IF: Navigation Policy is Required or Partial — always show if missing]

## Navigation Policy

Three URL categories every WebView wrapper must handle:

| URL type | Example | Action |
|----------|---------|--------|
| Internal app paths | `/auth/**`, `/rider/**` | Navigate in WebView |
| Base route `/` | `WEB_APP_URL/` | Redirect to `/auth` (prevents blank page) |
| External domains | Any other host | Open in system browser |

`pubspec.yaml`:
```yaml
url_launcher: ^6.x
```

```dart
NavigationDecision _handleNavigation(NavigationRequest request) {
  final uri = Uri.parse(request.url);
  final appHost = Uri.parse('WEB_APP_URL').host;

  if (uri.host != appHost) {
    launchUrl(uri, mode: LaunchMode.externalApplication);
    return NavigationDecision.prevent;
  }
  if (uri.path == '/' || uri.path.isEmpty) {
    controller.loadRequest(Uri.parse('WEB_APP_URL/auth'));
    return NavigationDecision.prevent;
  }
  return NavigationDecision.navigate;
}

// Register:
controller.setNavigationDelegate(
  NavigationDelegate(onNavigationRequest: _handleNavigation),
);
```

---

### [SHOW IF: JS Bridge is Required or Partial — always show if missing]

## JavaScript Bridge

Enables communication both ways between the web app and Flutter.

**Web → Flutter (commands from web app):**
```dart
controller.addJavaScriptChannel(
  'mobileBridge',
  onMessageReceived: (message) {
    final data = jsonDecode(message.message) as Map<String, dynamic>;
    switch (data['type']) {
      case 'LOGOUT':   _clearSessionAndReload();
      case 'AUTH_SUCCESS': _resumePendingRouteIfAny();
    }
  },
);
```

In the web app:
```typescript
const isInWebView = typeof window !== 'undefined' && !!window.mobileBridge;
window.mobileBridge?.postMessage(JSON.stringify({ type: 'AUTH_SUCCESS' }));
```

**Flutter → Web (inject data or trigger callbacks):**
```dart
await controller.runJavaScript('window.__someCallback(${jsonEncode(payload)})');
```

In the web app:
```typescript
useEffect(() => {
  window.__someCallback = (payloadJson: string) => {
    const payload = JSON.parse(payloadJson);
  };
}, []);
```

TypeScript global type declarations:
```typescript
declare global {
  interface Window {
    mobileBridge?: { postMessage: (msg: string) => void };
    __nativeSignInComplete?: (tokenJson: string) => void;
    __fcmToken?: string;
  }
}
```

---

### [SHOW IF: Deep Linking is Required or Partial]

## Deep Linking

Lets external sources (notifications, browser links, other apps) open your app at a specific route.

`pubspec.yaml`:
```yaml
app_links: ^6.x
shared_preferences: ^2.x
```

`AndroidManifest.xml` — add inside `<activity>`:
```xml
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW"/>
  <category android:name="android.intent.category.DEFAULT"/>
  <category android:name="android.intent.category.BROWSABLE"/>
  <data android:scheme="https" android:host="yourapp.com"/>
</intent-filter>
```

**PendingRouteStore** — saves a route to resume after authentication:
```dart
class PendingRouteStore {
  static const _key = 'pending_route';

  static Future<void> save(String path) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(_key, path);
  }

  static Future<String?> consume() async {
    final prefs = await SharedPreferences.getInstance();
    final path = prefs.getString(_key);
    await prefs.remove(_key);
    return path;
  }
}
```

**Incoming link handler:**
```dart
final _appLinks = AppLinks();

void _initDeepLinks() {
  _appLinks.getInitialLink().then((uri) { // cold start
    if (uri != null) _handleDeepLink(uri);
  });
  _appLinks.uriLinkStream.listen(_handleDeepLink); // app running
}

void _handleDeepLink(Uri uri) {
  final path = uri.path;
  if (_isAuthenticated) {
    controller.loadRequest(Uri.parse('WEB_APP_URL$path'));
  } else {
    PendingRouteStore.save(path);
  }
}

// Call when JS bridge receives AUTH_SUCCESS:
Future<void> _resumePendingRouteIfAny() async {
  final path = await PendingRouteStore.consume();
  if (path != null) {
    await controller.loadRequest(Uri.parse('WEB_APP_URL$path'));
  }
}
```

If using HTTPS App Links, host at `https://yourapp.com/.well-known/assetlinks.json`:
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.yourcompany.yourapp",
    "sha256_cert_fingerprints": ["YOUR_SHA256_FINGERPRINT"]
  }
}]
```

---

### [SHOW IF: Push Notifications is Required or Partial]

## Push Notifications (FCM)

A push notification in a WebView wrapper = a deep link delivered via Firebase. The notification payload carries a `route` field; tapping it navigates the WebView to that path.

**Setup:**
1. Create a Firebase project, add your Android app, download `google-services.json` → place in `android/app/`
2. Apply Google Services Gradle plugin in `android/app/build.gradle`

`pubspec.yaml`:
```yaml
firebase_core: ^3.x
firebase_messaging: ^15.x
```

`AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

**Initialize and handle taps:**
```dart
await Firebase.initializeApp();

Future<void> _initNotifications() async {
  await FirebaseMessaging.instance.requestPermission();
  await Permission.notification.request(); // Android 13+

  // App opened from terminated state
  final initial = await FirebaseMessaging.instance.getInitialMessage();
  if (initial != null) _handleNotificationTap(initial);

  // App in background, tap received
  FirebaseMessaging.onMessageOpenedApp.listen(_handleNotificationTap);
}

void _handleNotificationTap(RemoteMessage message) {
  final route = message.data['route']; // e.g., '/rider/trip/123'
  if (route == null) return;
  if (_webViewReady && _isAuthenticated) {
    controller.loadRequest(Uri.parse('WEB_APP_URL$route'));
  } else {
    PendingRouteStore.save(route); // restored after AUTH_SUCCESS
  }
}
```

**Notification payload (from your backend):**
```json
{
  "to": "<fcm_token>",
  "notification": { "title": "Trip update", "body": "Your driver is arriving" },
  "data": { "route": "/rider/trip/123" }
}
```

**Inject FCM token into web app so it can send it to your backend:**
```dart
final token = await FirebaseMessaging.instance.getToken();
await controller.runJavaScript('window.__fcmToken = "$token"');

FirebaseMessaging.instance.onTokenRefresh.listen((newToken) async {
  await controller.runJavaScript('window.__fcmToken = "$newToken"');
});
```

In the web app:
```typescript
useEffect(() => {
  if (window.__fcmToken) {
    supabase.from('device_tokens').upsert({ token: window.__fcmToken });
  }
}, []);
```

---

### [SHOW IF: Camera / File Upload is Required or Partial]

## Camera & File Upload in WebView

Android WebView silently ignores all `<input type="file">` clicks without `setOnShowFileSelector`. No error is thrown — the picker simply never opens.

`pubspec.yaml`:
```yaml
image_picker: ^1.x    # camera + gallery (cannot pick PDFs)
file_picker: ^8.x     # file system picker (PDFs + documents, cannot open camera)
# Use BOTH if web app accepts both images and PDFs
```

`AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.CAMERA"/>
<!-- Storage permissions NOT needed — image_picker and file_picker use SAF (content:// URIs) -->
```

**Register the file selector callback on `AndroidWebViewController`:**

```dart
await androidController.setOnShowFileSelector(
  (FileSelectorParams params) async {
    return await _handleFileSelection(params);
  },
);
```

**If the web input uses `capture="environment"` or accepts both images and PDFs, use a bottom sheet to let the user choose the source:**

```dart
enum _FileSource { camera, gallery, file }

Future<List<String>> _handleFileSelection(FileSelectorParams params) async {
  final bool acceptsImages = params.acceptTypes.any(
    (String t) => t.startsWith('image/') || t == 'image/*',
  );

  final _FileSource? source = await showModalBottomSheet<_FileSource>(
    context: context,
    builder: (ctx) => SafeArea(
      child: Wrap(children: [
        if (acceptsImages) ...[
          ListTile(
            leading: const Icon(Icons.camera_alt),
            title: const Text('Take Photo'),
            onTap: () => Navigator.pop(ctx, _FileSource.camera),
          ),
          ListTile(
            leading: const Icon(Icons.photo_library),
            title: const Text('Choose from Gallery'),
            onTap: () => Navigator.pop(ctx, _FileSource.gallery),
          ),
        ],
        ListTile(
          leading: const Icon(Icons.folder_open),
          title: const Text('Choose File'),
          onTap: () => Navigator.pop(ctx, _FileSource.file),
        ),
      ]),
    ),
  );

  if (source == null) return [];  // user dismissed

  switch (source) {
    case _FileSource.camera:
      final status = await Permission.camera.request();
      if (!status.isGranted) return [];
      final photo = await ImagePicker().pickImage(
        source: ImageSource.camera,
        preferredCameraDevice: CameraDevice.rear,  // capture="environment" = rear
      );
      if (photo == null) return [];
      return [Uri.file(photo.path).toString()];  // ← must be String, not Uri

    case _FileSource.gallery:
      final image = await ImagePicker().pickImage(source: ImageSource.gallery);
      if (image == null) return [];
      return [Uri.file(image.path).toString()];

    case _FileSource.file:
      final result = await FilePicker.platform.pickFiles(
        type: FileType.custom,
        allowedExtensions: ['jpg', 'jpeg', 'png', 'gif', 'webp', 'pdf'],
      );
      if (result == null || result.files.isEmpty) return [];
      final path = result.files.single.path;
      if (path == null) return [];
      return [Uri.file(path).toString()];
  }
}
```

> **Critical:** `setOnShowFileSelector` callback must return `Future<List<String>>` — always call `.toString()` on `Uri.file(path)`. Returning `List<Uri>` compiles silently but the WebView receives no file.

> **Why `acceptTypes.any()` not `.contains('image/*')`:** `acceptTypes` is a `List<String>`; a web input with `accept="image/*,application/pdf"` sends `['image/*', 'application/pdf']`. Use `.any((t) => t.startsWith('image/'))` to handle both `'image/*'` and specific MIME types like `'image/jpeg'`.

No web app changes needed. The standard HTML `<input type="file">` API works identically inside the WebView once this is configured.

---

## Silent-Failure Checklist

Fill in each item's status based on your scan results above. ✅ = confirmed in scan, ☐ = still needed.

```
Google Sign-In
  ☐ / ✅  google_sign_in package in pubspec.yaml
  ☐ / ✅  serverClientId = WEB OAuth client ID (not Android client ID)
  ☐ / ✅  redirect_uri in web app ends in '/auth'
  ☐ / ✅  Debug SHA-1 fingerprint in Google Cloud Console → Android OAuth client
  ☐ / ✅  supabase.auth.signInWithIdToken() used (not setSession())

Geolocation
  ☐ / ✅  permission_handler in pubspec.yaml
  ☐ / ✅  ACCESS_FINE_LOCATION + ACCESS_COARSE_LOCATION in AndroidManifest
  ☐ / ✅  setGeolocationPermissionsPromptCallbacks registered

Navigation & Bridge
  ☐ / ✅  INTERNET permission in AndroidManifest
  ☐ / ✅  Base route '/' handled (redirect or explicit allow)
  ☐ / ✅  External URLs open in system browser
  ☐ / ✅  addJavaScriptChannel registered

Deep Linking
  ☐ / ✅  app_links or uni_links in pubspec.yaml
  ☐ / ✅  Intent filter with ACTION_VIEW in AndroidManifest
  ☐ / ✅  assetlinks.json at /.well-known/ (if using HTTPS App Links)
  ☐ / ✅  PendingRouteStore handles cold-start case

Push Notifications
  ☐ / ✅  google-services.json in android/app/
  ☐ / ✅  firebase_core + firebase_messaging in pubspec.yaml
  ☐ / ✅  POST_NOTIFICATIONS permission declared + requested at runtime
  ☐ / ✅  FCM token injected into web app after auth
  ☐ / ✅  onTokenRefresh handled

Camera / File Upload
  ☐ / ✅  CAMERA permission in AndroidManifest.xml
  ☐ / ✅  image_picker + file_picker in pubspec.yaml (both needed if app accepts images AND PDFs)
  ☐ / ✅  setOnShowFileSelector registered on AndroidWebViewController
  ☐ / ✅  Callback returns List<String> — paths converted with .toString(), not left as Uri
  ☐ / ✅  Permission.camera requested at runtime before opening camera
```

---

## Installation (for sharing this skill)

Copy this file to `~/.claude/commands/flutter-webview-lovable-wrapper.md` and invoke with:

```
/flutter-webview-lovable-wrapper https://yourapp.com
```

Or just `/flutter-webview-lovable-wrapper` — Claude will ask for the URL and both project paths.
