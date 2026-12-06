# RoadLink

An Android vehicle companion with local trip records and optional AI analysis.

Built by [KJames-alpha](https://github.com/KJames-alpha) · [X](https://x.com/kimjhyeon2430)

## Project status

RoadLink is an implemented beta for Android 12 and later. It is not a generally available production service. This repository is a public project overview. The application source remains private.

## The problem

Vehicle data is hard to connect to useful personal software. A Bluetooth adapter can expose measurements, but a useful companion also needs reliable recording, clear connection state, offline storage, and a controlled path to AI analysis.

RoadLink combines those pieces in a Korean-language Android app.

## Implemented capabilities

- Register a vehicle Bluetooth connection and an ELM327-compatible OBD adapter.
- Discover BLE and Classic Bluetooth adapters. Treat adapter selection and an ECU response as separate states.
- Record trips locally before an AI account is connected.
- Show recent trip history and local parking context in a daily home screen.
- Queue approved trip uploads and retain pending records during connection failures.
- Offer optional AI connection through a PC companion or a separate consumer cloud beta.
- Display AI connection status and analysis history in the app.

## Architecture

```mermaid
flowchart LR
    OBD[Bluetooth OBD adapter] --> APP[Android app]
    APP --> LOCAL[Local trip store]
    LOCAL --> QUEUE[Opt-in upload queue]
    QUEUE --> API[Account-scoped beta API]
    API --> AI[Optional AI workflow]
    AI --> HISTORY[Analysis history]
    HISTORY --> APP
    SENSORS[Phone location and parking sensors] --> LOCAL
```

The phone records first. AI connection is optional. Coordinates, phone pressure, and parking-floor estimates stay on the phone and are excluded from trip uploads and AI shares.

## Engineering decisions

| Concern | Implementation approach |
| --- | --- |
| Distance estimation | Pure Kotlin calculations support unit testing without a device. Speed integration skips long gaps. GPS calculations reject low-quality fixes and implausible jumps. |
| Upload failures | Classify success, rejected payloads, authentication failures, and retryable responses separately. |
| Account isolation | Bind queued records to their original account and origin. Do not reassign records when the active account changes. |
| Credential storage | Use Android Keystore-backed encryption for cloud connection credentials. |
| Cloud linking | Use phone-initiated proof-based linking and same-account browser approval. |
| Product state | Distinguish saved registration, a live ECU connection, recording state, and AI connection state. |

## Validation and remaining work

The private project validation log records JVM tests, Android emulator instrumentation, native UI checks, API isolation checks, and APK build/signature checks. This overview was checked against the implementation and existing records; the checks were not rerun for this publication.

Physical vehicle and adapter coverage, carried-phone background behavior, and the complete consumer cloud workflow still need further real-device validation. Emulator and synthetic results do not establish those outcomes. Cloud beta enrollment is closed. No production release or verified user adoption is claimed.

## Potential Grok work

Grok is not currently integrated into RoadLink. A possible next step is to evaluate Grok for explaining approved, location-free trip summaries and producing grounded maintenance questions. That work would require a separate integration decision and validation before use.

## Public scope

This overview intentionally contains no production endpoints, account credentials, personal trip records, private operational documents, or downloadable debug APKs.
