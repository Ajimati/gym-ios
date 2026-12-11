# Gym check-in (iOS)

Lets members check in at the turnstile with their face. This is the iOS version, written in Swift.

Member looks at the camera, turnstile gets a result in about a second.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Notes

The engine calls are slow enough that they should never run on the main queue.

Fixes and questions are welcome. Open an issue if something breaks.
