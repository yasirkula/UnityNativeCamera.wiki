- set the value of **Automated Setup** to *false* at *Project Settings/yasirkula/Native Camera*
- build your project
- enter a **Camera Usage Description** in Xcode

![CameraUsageDescription](https://github.com/yasirkula/UnityNativeCamera/blob/master/.github/screenshots/1.png)

- also enter a **Microphone Usage Description** (see: https://github.com/yasirkula/UnityNativeCamera/issues/2)
- insert `-framework MobileCoreServices -framework ImageIO` to the **Other Linker Flags** of *Unity-iPhone Target* (and *UnityFramework Target* on Unity 2019.3 or newer):

![OtherLinkerFlags](https://github.com/yasirkula/UnityNativeCamera/blob/master/.github/screenshots/2.png)