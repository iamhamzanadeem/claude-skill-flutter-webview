# Flutter WebView Wrapper — Claude Code Skill

A Claude Code skill that helps you build a Flutter WebView wrapper for a [Lovable](https://lovable.dev)-hosted web app (React + Supabase).

Instead of a static manual, it **scans both your web app and Flutter wrapper**, figures out what the web app actually needs, what the wrapper already has, and gives you targeted guidance only for the real gaps.

---

## What It Covers

| Feature | What it teaches |
|---------|----------------|
| **Native Google Sign-In** | The ES256 JWT trap with Lovable/Supabase, correct bridge pattern using `signInWithIdToken` |
| **Geolocation** | Unblocking `navigator.geolocation` in Android WebView |
| **Navigation Policy** | Allow / redirect / open-external URL routing |
| **JS Bridge** | Bidirectional Flutter ↔ Web communication |
| **Deep Linking** | App Links, custom scheme, PendingRouteStore pattern |
| **Push Notifications** | FCM setup, tap-to-route, token injection via bridge |
| **Camera / File Upload** | Unblocking `<input type="file">` and `getUserMedia` in WebView |

---

## How It Works

When you invoke `/flutter-webview-lovable-wrapper`, Claude:

1. Asks for your web app URL, web app source path, and Flutter wrapper path
2. **Scans your web app** to detect which native features it actually uses (Google auth, geolocation, push notifications, camera, etc.)
3. **Scans your Flutter wrapper** to detect what's already implemented
4. Builds a **requirements matrix** — what the web app needs vs what the wrapper has
5. Shows **targeted guidance only for the gaps** — skips everything already done

Example output:

```
Feature           | Web App Needs | Flutter Has  | Action
------------------|---------------|--------------|---------------------------
Google Sign-In    | ✅            | ✅           | Done
Geolocation       | ✅            | ✅           | Done
Push Notifications| ❌            | ❌           | Skip — web app doesn't use it
Deep Linking      | ✅            | ⚠️ Partial   | Complete implementation
Camera Upload     | ✅            | ❌           | Required — implement
```

---

## Install

**One-line install:**

```bash
curl -o ~/.claude/commands/flutter-webview-lovable-wrapper.md \
  https://raw.githubusercontent.com/iamhamzanadeem/claude-skill-flutter-webview/main/flutter-webview-lovable-wrapper.md
```

Or download manually and place the file at:
- `~/.claude/commands/flutter-webview-lovable-wrapper.md` — available in all your projects
- `.claude/commands/flutter-webview-lovable-wrapper.md` — available in a specific project only

Requires [Claude Code](https://claude.ai/code).

---

## Usage

```
/flutter-webview-lovable-wrapper https://yourapp.com
```

Or without the URL — Claude will ask for everything it needs:

```
/flutter-webview-lovable-wrapper
```

---

## Background

This skill was built from real experience wrapping a production Lovable app in Flutter. The hardest problems — like the ES256 JWT signing issue that silently breaks Google sign-in, or Android WebView's silent blocking of geolocation — are documented here with working solutions.

---

## Contributing

Found a pattern that should be here? Open an issue or PR.
