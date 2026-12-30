<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Group Identification SDK for Android

This repository demonstrates face group identification on Android: recognizing a specific person within a group of people using real-time face recognition. It integrates KBY-AI's face recognition and face liveness detection technology into a native Android app.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

## Key Features  

- **Real-time processing:** under 200 ms latency

- **Liveness detection:** prevents photo and video spoofing

- **Lightweight:** APK under 35 MB

- **Standards:** compliant with ISO/IEC 30107-1

- **On-device processing:** all data is processed locally, with no cloud transmission

### Face SDK (Mobile) Features

  | Basic      | Standard (this repository) | Premium |
  |------------------|------------------|------------------|
  | Face Detection        | <b>Face Detection</b>    | Face Detection |
  | Face Liveness Detection        | <b>Face Liveness Detection</b>    | Face Liveness Detection |
  | Pose Estimation        | <b>Pose Estimation</b>    | Pose Estimation |
  |         | <b>Face Recognition</b>    | Face Recognition |
  |         |         | 68-Point Face Landmark Detection |
  |         |         | Face Quality Calculation |
  |         |         | Face Occlusion Detection |
  |         |         | Eye Closure Detection |
  |         |         | Age and Gender Estimation |

### Face SDK (Mobile) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Android](https://github.com/kby-ai/FaceLivenessDetection-Android)    | Basic SDK |
  | 2        | [Face Liveness Detection - iOS](https://github.com/kby-ai/FaceLivenessDetection-iOS)    | Basic SDK |
  | 3        | [Face Recognition + Face Liveness Detection - Android](https://github.com/kby-ai/FaceRecognition-Android)    | Standard SDK |
  | 4        | [Face Recognition + Face Liveness Detection - iOS](https://github.com/kby-ai/FaceRecognition-iOS)    | Standard SDK |
  | 5        | [Face Recognition + Face Liveness Detection - Flutter](https://github.com/kby-ai/FaceRecognition-Flutter)        | Standard SDK |
  | 6        | [Face Recognition + Face Liveness Detection - Ionic Cordova](https://github.com/kby-ai/FaceRecognition-Ionic-Cordova)        | Standard SDK |
  | 7        | [Face Recognition + Face Liveness Detection - React Native](https://github.com/kby-ai/FaceRecognition-React-Native)        | Standard SDK |
  | 8        | [Face Attribute - Android](https://github.com/kby-ai/FaceAttribute-Android)        | Premium SDK |
  | 9        | [Face Attribute - iOS](https://github.com/kby-ai/FaceAttribute-iOS)        | Premium SDK |
  | 10        | [Face Attribute - Flutter](https://github.com/kby-ai/FaceAttribute-Flutter)        | Premium SDK |
  | ➡️        | <b>[Face Group Identification - Android](https://github.com/kby-ai/Face-Group-Identification-Android)</b>    |  |

> Looking for the server version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## SDK License

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/Face-Group-Identification-Android/blob/5f87fedfe3a095c15bad87880bff559f44e6b4f6/app/src/main/java/com/kbyai/facerecognition/MainActivity.kt#L33-L43

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### 1. Setup

1. Copy the SDK (`libfacesdk` folder) to the root folder of your project.

2. Add the SDK to your project in `settings.gradle`.
```bash
include ':libfacesdk'
```

3. Add the dependency to your `build.gradle` file.
```bash
implementation project(path: ':libfacesdk')
```

### 2. Initializing the SDK

**Step 1**

Activate the SDK with the license key you received.
```kotlin
FaceSDK.setActivation("...")
```

Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 2**

After activation, initialize the SDK.
```kotlin
FaceSDK.init(getAssets());
```
Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 3. SDK Classes

  - FaceDetectionParam

    The input parameter for face detection. It enables face liveness detection and sets the liveness detection level.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Check liveness        | boolean    | check_liveness |
    | Check liveness level        | int    | check_liveness_level |

    When `check_liveness_level` is `0`, liveness detection runs in high-accuracy mode.  
    When `check_liveness_level` is `1`, liveness detection runs in lightweight mode.

### 4. APIs

#### Face Detection and Liveness Detection

A single function detects faces and, optionally, checks liveness at the level you specify.
```kotlin
FaceSDK.faceDetection(bitmap, param)
```

It takes a `Bitmap` and a `FaceDetectionParam` that selects which checks to run.

It returns a list of `FaceBox` objects, each containing the face rectangle, liveness score, and face angles (`yaw`, `roll`, and `pitch`).

#### Create Templates

This function creates a face template from a `Bitmap`. Use the template to verify a person's identity.

```kotlin
byte[] templates = FaceSDK.templateExtraction(bitmap, faceBox);
```

It takes a `Bitmap` and a `FaceBox`.

It returns the template as a byte array.

#### Calculate Similarity

The `similarityCalculation` function compares two face templates.

```kotlin
float similarity = FaceSDK.similarityCalculation(templates1, templates2);
```

It returns a similarity score that indicates how likely it is that both templates belong to the same person.

#### Convert YUV to Bitmap

Camera frames are typically in YUV format. Use `yuv2Bitmap` to convert a YUV frame to a `Bitmap`:
```kotlin
Bitmap bitmap = FaceSDK.yuv2Bitmap(nv21, image.getWidth(), image.getHeight(), 7);
```
The parameters are:

1. The NV21 byte array containing the YUV data.
2. The width of the YUV frame.
3. The height of the YUV frame.
4. The conversion mode, which depends on the camera orientation.

Use this chart to choose the conversion mode:
```kotlin
 1        2       3      4         5            6           7          8

 888888  888888      88  88      8888888888  88                  88  8888888888
 88          88      88  88      88  88      88  88          88  88      88  88
 8888      8888    8888  8888    88          8888888888  8888888888          88
 88          88      88  88
 88          88  888888  888888
```
