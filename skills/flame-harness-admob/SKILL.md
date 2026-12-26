---
name: flame-harness-admob
description: Phase 7 — analyze the game, decide a rewarded-ad strategy, guide manual AdMob ad-unit creation, and inject google_mobile_ads + ATT/UMP consent code.
argument-hint: ""
allowed-tools: [Agent, Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion]
---

# flame-harness-admob

Phase 7 of the flutter-flame-harness pipeline. Analyzes the game's loop, decides where rewarded
ads fit naturally, guides the user through manual ad-unit creation in the AdMob console, then
injects `google_mobile_ads`, iOS ATT, and UMP consent code.

All file schemas (`config.md`, `state.md`, `pipeline-log.md`) and the phase transition table are
defined in `docs/harness-protocol.md` — that document is the single source of truth (§1 for
`config.md` including the `admob:` block; §2 for `state.md`; §6 for log schemas; §7 for the
`admob → build` transition and the `skip_admob` branch rule). Do not redefine schemas here.

---

## Input — Read Inputs

Before any action, load:

1. `docs/harness/config.md` — extract `app_slug`, `app_name`, and `skip_admob` (bool).
2. `docs/harness/state.md` — confirm `next_role: admob`.
3. PRD at `docs/harness/prd.md` — read the game loop, monetization intent, and any explicit
   ad placement requests.

---

## Skip Flag — skip_admob Handling

Check `skip_admob` from `docs/harness/config.md` immediately after loading inputs.

If `skip_admob: true`:

1. Write `docs/harness/config.md` with `admob.enabled: false` (per protocol §1 `admob:` block).
2. Write `docs/harness/state.md` with:

   ```yaml
   status: running
   current_phase: admob
   next_role: build
   updated_at: "<ISO-8601 UTC now>"
   ```

3. Append to `docs/harness/pipeline-log.md` (per protocol §6):

   ```
   | <ISO-8601 UTC now> | complete | admob | skip_admob=true; AdMob skipped; next: build |
   ```

4. Exit immediately. Do not ask questions, do not inject code.

---

## Strategy — Rewarded Ad Placement

Read the PRD and game loop carefully. The goal is rewarded ads that feel like a natural reward
mechanic, not an interruption.

### Rewarded Ad Placement Principles

- **Revive / continue**: Offer a rewarded ad when the player dies or fails — "Watch an ad to
  continue?". This is the highest-converting rewarded placement for Flame games.
- **Double coins / bonus**: After a session ends, offer a rewarded ad to double the score or
  coins earned.
- **Extra life / shield**: Mid-game offer for an extra life when health is critical.
- **Unlock hint / skip**: In puzzle games, offer a rewarded ad to reveal a hint or skip a level.

Choose placements that match the PRD's described game loop. Document the chosen placements
explicitly — a fresh Claude running `flame-harness-generator` must know exactly where to add the
`RewardedAdHelper.show()` call.

### No Intrusive Interstitials

Do **not** add interstitial ads unless the PRD explicitly requests them. Interstitials between
levels or at session start hurt retention and risk App Store policy violations. Rewarded ads are
opt-in and always preferred.

### Banner Ads (conditional)

Add a banner ad only if the PRD explicitly requests one. If a banner is used, apply the SafeArea
banner gap pattern: wrap the game canvas in a `Column` with a `SafeArea`-padded `BannerAdWidget`
at the bottom so the ad never overlaps game content.

---

## Manual Unit Creation — AdMob Console

Google's API cannot create AdMob ad units programmatically. The user must create them manually
in the AdMob console. Follow these steps:

### Step 1 — Collect App IDs

Use `AskUserQuestion` to ask the user:

> "Please open the AdMob console (https://admob.google.com) and:
> 1. Add your iOS app → copy the **iOS App ID** (format: `ca-app-pub-XXXX~YYYY`).
> 2. Add your Android app → copy the **Android App ID** (format: `ca-app-pub-XXXX~ZZZZ`).
>
> Paste both IDs here. If you haven't done this yet, type 'defer' and I'll pause."

If the user types `defer` or says they haven't done it yet, write `docs/harness/state.md` with:

```yaml
status: paused
current_phase: admob
next_role: admob
pause_reason: manual_action
updated_at: "<ISO-8601 UTC now>"
```

Then stop. The harness will resume when the user runs `flame-harness-resume`.

### Step 2 — Collect Ad Unit IDs

For each rewarded placement identified in the Strategy section, use `AskUserQuestion` to ask the
user to create a rewarded ad unit in the AdMob console and paste back both the iOS and Android
unit IDs. Example for a "revive" unit:

> "In the AdMob console, under your app → Ad units → Add ad unit → Rewarded:
> - Unit name: `<app_slug>_rewarded_revive`
> - Copy the **iOS unit ID** (format: `ca-app-pub-XXXX/IIII`) and the
>   **Android unit ID** (format: `ca-app-pub-XXXX/AAAA`).
>
> Paste both here. Type 'defer' to pause."

Again apply the same `pause_reason: manual_action` pause if the user defers.

### Step 3 — Write config.md admob block

Once all IDs are collected, write the `admob:` block in `docs/harness/config.md`
(per protocol §1):

```yaml
admob:
  enabled: true
  ios_app_id: "ca-app-pub-XXXX~YYYY"
  android_app_id: "ca-app-pub-XXXX~ZZZZ"
  ad_units:
    - key: rewarded_revive
      ios_id: "ca-app-pub-XXXX/IIII"
      android_id: "ca-app-pub-XXXX/AAAA"
      format: rewarded
    # add one entry per placement
```

---

## Code Injection

After collecting IDs, inject the integration code into the Flutter project at
`<projects-dir>/<app_slug>/`.

### 1. pubspec.yaml — Add Dependencies

```yaml
dependencies:
  google_mobile_ads: ^5.1.0
  app_tracking_transparency: ^2.0.6
```

Run `flutter pub get` after editing.

### 2. iOS ATT Permission — Info.plist (localize for EVERY configured locale)

Read `default_language` from `docs/harness/config.md`. The configured App Store localizations are
`default_language` **plus English when `default_language ≠ en`** — the same set as the l10n Hard
Gate. The ATT prompt string must exist in **every** one of them, or you get a repeat rejection:
a reviewer (or user) in another locale sees a foreign-language permission prompt.

**Base string** — add `NSUserTrackingUsageDescription` to `ios/Runner/Info.plist` in the app's
`default_language` (this is the development-region fallback — NOT hard-coded to any one language):

```xml
<key>NSUserTrackingUsageDescription</key>
<string><ATT reason, written in default_language></string>
```

**Localize it per locale.** The generator already created a `ios/Runner/<locale>.lproj/InfoPlist.strings`
for each configured locale (for `CFBundleDisplayName`, generator §5c.9) and registered them in the
Xcode project. **Add the ATT key to each of those files** — reuse them; create+register any missing
one:

`ios/Runner/en.lproj/InfoPlist.strings`:
```
"NSUserTrackingUsageDescription" = "We use this to personalize ads and improve the app.";
```
`ios/Runner/ko.lproj/InfoPlist.strings`:
```
"NSUserTrackingUsageDescription" = "광고를 개인화하고 앱 개선을 위해 사용합니다.";
```
For any other configured locale, add the same key with a natural translation. Keep the wording
truthful to what the app does and consistent with the App Privacy / tracking declaration.

> The base `Info.plist` value is the fallback; the matching `<locale>.lproj/InfoPlist.strings`
> entry overrides it per language. **Verify before build:** every configured locale's
> `InfoPlist.strings` contains a `NSUserTrackingUsageDescription` line —
> `for d in ios/Runner/*.lproj; do grep -q NSUserTrackingUsageDescription "$d/InfoPlist.strings" || echo "MISSING ATT string: $d"; done`.

Add the iOS AdMob App ID:

```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-XXXX~YYYY</string>
```

Also add an **`SKAdNetworkItems`** array to `Info.plist` — **required manual step** (the SDK does not
inject it). Without it iOS install attribution breaks, and it's an expected config for an ads app at
App Store review. At minimum include Google's own ID:

```xml
<key>SKAdNetworkItems</key>
<array>
  <dict><key>SKAdNetworkIdentifier</key><string>cstr6suwn9.skadnetwork</string></dict>
  <!-- + third-party buyer IDs (see below) -->
</array>
```

AdMob's exchange serves third-party demand even without mediation, so copy the **full current list**
from Google's docs — it changes over time, so fetch the latest at build time rather than hard-coding
an old copy:
- Quick-start Info.plist snippet: <https://developers.google.com/admob/ios/quick-start>
- Full third-party SKAdNetwork IDs: <https://developers.google.com/admob/ios/3p-skadnetworks>

(See `docs/game-gotchas.md` → Build/platform.)

### 3. Android — AndroidManifest.xml + minSdk

Set `minSdk = 23` in `android/app/build.gradle.kts` — `google_mobile_ads` requires API 23+ and a
lower value crashes at startup (`docs/game-gotchas.md`). Then add to
`android/app/src/main/AndroidManifest.xml` inside `<application>`:

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-XXXX~ZZZZ"/>
```

### 4. ATT Request — lib/admob/att_helper.dart

Create `lib/admob/att_helper.dart`:

```dart
import 'dart:io';
import 'package:flutter/widgets.dart';
import 'package:app_tracking_transparency/app_tracking_transparency.dart';

/// Requests iOS App Tracking Transparency permission. No-op on Android.
///
/// CRITICAL — App Store Guideline 2.1: the ATT system dialog ONLY presents
/// while the app is active/foregrounded. On a fresh launch the app may not be
/// `resumed` yet, so requesting too early silently no-ops and the prompt never
/// appears — the exact cause of the "NSUserTrackingUsageDescription present but
/// the ATT alert never appears" 2.1 rejection on the latest iOS. So: wait until
/// resumed, add a small settle delay, and only request when notDetermined.
/// Returns true when tracking is authorized (always true on Android).
/// ATT 를 허용하지 않았으면 비개인화 광고만 요청한다(Guideline 5.1.1(iv)).
Future<bool> requestATT() async {
  if (!Platform.isIOS) return true;
  try {
    await _waitUntilResumed();
    var status = await AppTrackingTransparency.trackingAuthorizationStatus;
    if (status == TrackingStatus.notDetermined) {
      await Future<void>.delayed(const Duration(milliseconds: 400));
      status = await AppTrackingTransparency.requestTrackingAuthorization();
    }
    return status == TrackingStatus.authorized;
  } catch (e) {
    debugPrint('ATT request failed: $e');
    return false;
  }
}

/// Wait (up to ~4s) for the app to reach the foreground/active state, which is
/// required for the ATT prompt to actually present.
Future<void> _waitUntilResumed() async {
  for (var i = 0; i < 40; i++) {
    if (WidgetsBinding.instance.lifecycleState == AppLifecycleState.resumed) {
      return;
    }
    await Future<void>.delayed(const Duration(milliseconds: 100));
  }
}
```

Call `requestATT()` **after** `loadConsentForm()` returns and before
`MobileAds.instance.initialize()` (see §5). Never call it synchronously in
`main()` before the first frame — that is what triggers the 2.1 rejection.

### 5. UMP Consent Flow — lib/admob/consent_helper.dart

Create `lib/admob/consent_helper.dart`:

```dart
import 'dart:async';
import 'package:flutter/widgets.dart';
import 'package:google_mobile_ads/google_mobile_ads.dart';

/// 모든 광고 요청은 이 값을 쓴다: AdRequest(nonPersonalizedAds: adsNonPersonalized)
bool adsNonPersonalized = true;

/// 광고 로드 전에 await 한다. false 면 요청하지 않는다(rewarded/interstitial/banner 헬퍼가 이 파일을 import).
final adsReady = Completer<bool>();

/// Loads and (if required) shows the UMP consent form.
/// Returns true if a form was shown (caller then waits before ATT).
/// Ads must NOT be requested before this Future completes.
Future<bool> loadConsentForm() async {
  final completer = Completer<bool>();
  final params = ConsentRequestParameters();
  ConsentInformation.instance.requestConsentInfoUpdate(
    params,
    () async {
      var shown = false;
      if (await ConsentInformation.instance.isConsentFormAvailable() &&
          await ConsentInformation.instance.getConsentStatus() == ConsentStatus.required) {
        final done = Completer<void>();
        ConsentForm.loadAndShowConsentFormIfRequired((_) => done.complete());
        await done.future;
        shown = true;
      }
      if (!completer.isCompleted) completer.complete(shown);
    },
    (FormError error) {
      debugPrint('UMP consent error: ${error.message}');
      if (!completer.isCompleted) completer.complete(false); // non-fatal, continue
    },
  );
  // 네트워크가 안 되면 콜백이 오지 않을 수 있다. 10초 뒤에는 이전 세션 값으로 진행한다.
  return completer.future.timeout(const Duration(seconds: 10), onTimeout: () => false);
}

/// UMP 닫힘 애니메이션이 끝나기 전에 ATT 를 띄우면 iOS 에서 투명 창이 남아
/// 터치가 먹통이 된다. 800ms → resumed 대기 → 300ms.
Future<void> settleAfterConsentForm() async {
  await Future<void>.delayed(const Duration(milliseconds: 800));
  for (var i = 0; i < 40; i++) {
    if (WidgetsBinding.instance.lifecycleState == AppLifecycleState.resumed) break;
    await Future<void>.delayed(const Duration(milliseconds: 100));
  }
  await Future<void>.delayed(const Duration(milliseconds: 300));
}
```

> **Important:** ads must NOT be requested before `loadConsentForm()` completes.

Put this in `lib/main.dart` and call it **after the first frame** (e.g. `WidgetsBinding.instance.addPostFrameCallback((_) => startAds())` after `runApp`, once any splash is gone). The UMP form needs a visible view; calling it before `runApp` can stall the launch.

```dart
Future<void> startAds() async {
  if (adsReady.isCompleted) return;
  // ATT 를 이미 거부(denied·restricted)했으면 UMP 폼을 띄우지 않는다 —
  // 추적을 거부한 사람에게 동의 폼을 또 보이면 Guideline 5.1.1(iv) 반려다.
  final attDenied = await isAttDeniedOrRestricted();
  final shown = attDenied ? false : await loadConsentForm(); // UMP 동의 폼. ATT 보다 먼저다
  if (shown) await settleAfterConsentForm();
  // UMP(GDPR) 폼에서 개인화를 거부했으면 ATT 를 묻지 않는다 — 같은 흐름에서
  // 추적을 두 번 묻는 것도 5.1.1(iv) 다.
  final attOk = (attDenied || await declinedTrackingInUmp())
      ? !Platform.isIOS                       // iOS 면 비개인화, Android 는 영향 없음
      : await requestATT();                   // iOS only — Android 는 true
  // ATT 거부 → 비개인화. EEA 사용자의 동의 선택은 SDK 가 TC 문자열로 반영한다.
  adsNonPersonalized = !attOk;
  final canRequest = await ConsentInformation.instance.canRequestAds();
  if (canRequest) await MobileAds.instance.initialize();
  adsReady.complete(canRequest);
}

Future<bool> isAttDeniedOrRestricted() async {
  if (!Platform.isIOS) return false;
  try {
    final s = await AppTrackingTransparency.trackingAuthorizationStatus;
    return s == TrackingStatus.denied || s == TrackingStatus.restricted;
  } catch (_) {
    return false;
  }
}

/// iOS: UMP 상태가 OBTAINED 인데 TC 문자열 `IABTCF_PurposeConsents` 의 목적 1(기기
/// 저장·접근) 또는 목적 4(개인화 광고)가 '1' 이 아니면 true. 목적 n 은 문자열의
/// n-1 번째 글자다. OBTAINED 인데 TC 를 끝내 못 읽어도 거부로 본다(손실은
/// 비개인화 광고뿐). OBTAINED 가 아니면(GDPR 밖 등) false.
/// Dart 의 shared_preferences 는 이 키를 못 읽으므로 아래 AppDelegate 채널을 쓴다.
const _tcf = MethodChannel('consent/tcf');
Future<bool> declinedTrackingInUmp() async {
  if (!Platform.isIOS) return false;
  try {
    if (await ConsentInformation.instance.getConsentStatus() != ConsentStatus.obtained) {
      return false;
    }
  } catch (_) {
    return false;
  }
  for (var i = 0; i < 5; i++) {         // 폼이 닫힌 직후엔 키가 아직 비어 있을 수 있다
    try {
      final c = await _tcf.invokeMethod<String>('purposeConsents');
      if (c != null && c.isNotEmpty) {
        return c.length < 4 || c[0] != '1' || c[3] != '1';
      }
    } catch (_) {
      return true;
    }
    await Future<void>.delayed(const Duration(milliseconds: 200));
  }
  return true;
}
```

`main.dart` 에 `import 'dart:io';` · `import 'package:flutter/services.dart';` ·
`import 'package:app_tracking_transparency/app_tracking_transparency.dart';` 가 필요하다.

`ios/Runner/AppDelegate.swift` 에 TC 문자열을 돌려주는 채널을 등록한다
(`GeneratedPluginRegistrant.register` 다음, Flutter 템플릿 버전에 맞는 registrar 로):

```swift
let channel = FlutterMethodChannel(name: "consent/tcf", binaryMessenger: registrar.messenger())
channel.setMethodCallHandler { call, result in
  if call.method == "purposeConsents" {
    result(UserDefaults.standard.string(forKey: "IABTCF_PurposeConsents"))
  } else {
    result(FlutterMethodNotImplemented)
  }
}
```

> **순서를 뒤집지 말 것.** AdMob 콘솔에서 만드는 ATT 안내 메시지는 "다음
> 화면에서 '허용'을 탭하세요" 라고 말한다. ATT 를 먼저 띄우면 그 안내가 뒤에
> 나와 앞뒤가 안 맞고, 추적 허용률이 떨어진다. 허용률은 곧 IDFA 확보율이고
> eCPM 이다.
>
> 그리고 **`loadConsentForm()` 의 완료 콜백이 두 경로(폼 종료 / 정보 갱신
> 실패)에서 불린다는 점**을 기억할 것. 위 구현은 `completer` 로 한 번만
> 완료되게 막아 두었다. 이 가드를 빼면 폼이 떠 있는 동안 ATT 가 그 위에
> 겹쳐 뜬다 — 실제로 출시된 앱에서 그렇게 나갔다 (2026-08, 51개 앱 점검).

### 6. ID Switch — lib/admob/ad_ids.dart

Create `lib/admob/ad_ids.dart`. Use Google's official test IDs in debug builds to avoid
policy violations; switch to real IDs in release:

```dart
import 'dart:io';
import 'package:flutter/foundation.dart' show kDebugMode;

// 테스트 ID 는 kDebugMode 로만 고른다. FORCE_TEST_ADS 같은 별도 플래그를 두지 않는다
// (release 빌드에 테스트 ID 가 섞여 나가거나 실광고를 디버그에서 누르는 사고가 난다).
const bool _isDebug = kDebugMode;

class AdIds {
  // ── Rewarded: revive ────────────────────────────────────────────────────
  static String get rewardedRevive {
    if (_isDebug) {
      return Platform.isIOS
          ? 'ca-app-pub-3940256099942544/1712485313'   // Google iOS test
          : 'ca-app-pub-3940256099942544/5224354917';  // Google Android test
    }
    return Platform.isIOS
        ? 'ca-app-pub-XXXX/IIII'   // from config.md admob.ad_units[rewarded_revive].ios_id
        : 'ca-app-pub-XXXX/AAAA';  // from config.md admob.ad_units[rewarded_revive].android_id
  }
  // Add one getter per ad unit.
}
```

Replace the placeholder strings with the IDs collected from the user.

### 7. Rewarded Helper — lib/admob/rewarded_ad_helper.dart

Create `lib/admob/rewarded_ad_helper.dart`:

```dart
import 'dart:async';

import 'package:flutter/foundation.dart';
import 'package:google_mobile_ads/google_mobile_ads.dart';

import 'consent_helper.dart';

enum RewardedResult { earned, skipped, unavailable }

/// Loads and shows a rewarded ad for a single placement. Create one per
/// placement with its [AdIds] getter.
///
/// [show] answers exactly once, after the ad has closed. A second call while
/// an ad is up returns [RewardedResult.skipped], so a double tap can neither
/// open two ads nor grant two rewards.
class RewardedAdHelper {
  RewardedAdHelper(this.adUnitId);

  final String adUnitId;

  /// True while any rewarded ad covers the app. The lifecycle observer reads it:
  /// our own ad is not the player leaving.
  static bool get isPresenting => _presenting;
  static bool _presenting = false;

  /// Drives the button: enabled only while an ad is ready.
  ValueListenable<bool> get ready => _ready;
  final _ready = ValueNotifier<bool>(false);

  RewardedAd? _ad;
  bool _loading = false;
  bool _disposed = false;

  void _setAd(RewardedAd? ad) {
    _ad = ad;
    if (!_disposed) _ready.value = ad != null;
  }

  /// Safe to call often. Call it at run start and whenever a screen with a
  /// rewarded button opens: a failed load is only retried by the next call.
  Future<void> load() async {
    if (_loading || _ad != null || _disposed) return;
    _loading = true;
    try {
      // 동의 전·광고 불가면 로드하지 않는다
      if (!await adsReady.future || _disposed) {
        _loading = false;
        return;
      }
      await RewardedAd.load(
        adUnitId: adUnitId,
        request: AdRequest(nonPersonalizedAds: adsNonPersonalized),
        rewardedAdLoadCallback: RewardedAdLoadCallback(
          onAdLoaded: (ad) {
            _loading = false;
            if (_disposed) {
              ad.dispose();
            } else {
              _setAd(ad);
            }
          },
          onAdFailedToLoad: (error) {
            _loading = false;
            debugPrint('RewardedAd failed to load: $error');
          },
        ),
      );
    } catch (e) {
      _loading = false;
      debugPrint('RewardedAd load threw: $e');
    }
  }

  Future<RewardedResult> show() async {
    if (_presenting) return RewardedResult.skipped;
    final ad = _ad;
    if (ad == null) {
      unawaited(load());
      return RewardedResult.unavailable;
    }
    _setAd(null); // an ad object can be shown once
    _presenting = true;
    var earned = false;
    final done = Completer<RewardedResult>();
    void finish(RewardedResult result) {
      if (done.isCompleted) return;
      _presenting = false;
      ad.dispose();
      done.complete(result);
      unawaited(load());
    }

    ad.fullScreenContentCallback = FullScreenContentCallback(
      onAdDismissedFullScreenContent: (_) =>
          finish(earned ? RewardedResult.earned : RewardedResult.skipped),
      onAdFailedToShowFullScreenContent: (_, error) {
        debugPrint('RewardedAd failed to show: $error');
        finish(RewardedResult.unavailable);
      },
    );
    try {
      await ad.show(onUserEarnedReward: (_, _) => earned = true);
    } catch (e) {
      debugPrint('RewardedAd show threw: $e');
      finish(RewardedResult.unavailable);
    }
    return done.future;
  }

  void dispose() {
    _disposed = true;
    _ad?.dispose();
    _ad = null;
    _ready.dispose();
  }
}
```

### 8. Game Integration

One helper per placement, loaded at run start and again when the game-over/shop screen opens:

```dart
final _reviveAd = RewardedAdHelper(AdIds.rewardedRevive);
// startGame(), and the overlay's initState():
_reviveAd.load();
```

The button follows `ready`; the reward is granted from the single result:

```dart
ValueListenableBuilder<bool>(
  valueListenable: _reviveAd.ready,
  builder: (context, ready, _) => ElevatedButton(
    onPressed: ready ? _watchToRevive : null, // disabled, not silently dead
    child: Text(l10n.watchAdToRevive),
  ),
);

Future<void> _watchToRevive() async {
  final run = game.runId; // increases in startGame()
  final result = await _reviveAd.show();
  if (!mounted || game.runId != run) return; // the player has moved on
  switch (result) {
    case RewardedResult.earned:
      game.revive();
    case RewardedResult.skipped:
      break; // stay on this screen
    case RewardedResult.unavailable:
      ScaffoldMessenger.of(context)
          .showSnackBar(SnackBar(content: Text(l10n.adUnavailable)));
  }
}
```

- 2× reward: add `ledger.settleDoubled()` on `earned`, then remove the button.
- In `didChangeAppLifecycleState`, do not open the pause overlay while `RewardedAdHelper.isPresenting`.
- If a **banner** is used, wrap it in a box with the banner's height from the first frame, loaded or
  not, and keep it away from controls. A late banner that shifts buttons causes accidental ad taps.

---

## Output — Write State and Logs

After completing code injection and confirming `flutter analyze` returns 0 issues:

### Write config.md

Ensure `docs/harness/config.md` `admob:` block is complete and accurate (see Step 3 above under
Manual Unit Creation). Per protocol §1, the `enabled` field must be `true` when ads are injected.

### Write state.md

Write `docs/harness/state.md` atomically (per protocol §7 `admob → build` transition and §7
rule 2 — set `status: running` in the same write):

```yaml
status: running
current_phase: admob
next_role: build
updated_at: "<ISO-8601 UTC now>"
```

Leave `current_round`, `created_at`, `resume_attempts`, and `pause_reason` unchanged.

### Append to pipeline-log.md

Append one row to `docs/harness/pipeline-log.md` (per protocol §6):

```
| <ISO-8601 UTC now> | complete | admob | rewarded ad injected; ATT+UMP wired; next: build |
```

---

## Error Handling

- If `flutter analyze` fails after code injection, fix all issues before writing `state.md`.
- If the user cannot provide AdMob IDs (console access issue, approval pending), pause with
  `pause_reason: manual_action` and explain what is needed for resume.
- If `app_tracking_transparency` or `google_mobile_ads` pub.dev packages are unavailable,
  check the current package name with `flutter pub search google_mobile_ads` and update the
  version accordingly.
