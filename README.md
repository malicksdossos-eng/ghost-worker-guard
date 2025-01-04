# Farm labour attendance: step-up check

Asks a worker for a face check only when a risk rule fires, so most sessions are never interrupted.

## When to use this

- Records seasonal workers at a packing shed so payroll matches who actually turned up.
- You want everything on the phone, with no server round trip
- You are happy to read and change about a dozen small Kotlin files

## When not to

- You need to check ID documents as well. Use https://github.com/faceonlive/idv-agent instead.
- You need central matching across many sites. This keeps its data on one device.
- You need a security-certified product. This is example code.

## Setup

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
2. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
3. Sync Gradle in Android Studio (JDK 17).
4. Use a physical device; liveness needs a real camera.
5. Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Under the hood

`RiskRules.needsFace` looks at the event (amount, new device, unusual hour, location jump). If it fires, the `StepUpViewModel` moves to `NeedFace`, runs identify with liveness, and only clears the session when the face matches the account that is signed in.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
