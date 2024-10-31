## Support
JavaSteam aims to to fully support the Android platform. This inherently comes with a few problems that might cause crashes. If you're an Android developer using this library feel free to report any issues you run into. If you're contributing to this repository read through this list to keep the library compatible with Android.

* Use the `CryptoHelper.SEC_PROV` as the security provider whenever you need to get a `Cipher` instance.
* Don't use named groups in regex as older versions of Android (<23) don't support it.

## R8 / Shrinking
Since Android Studio 3.4, R8 is enabled by default when building in release mode. This may cause issues with JavaSteam as most generated classes are not directly linked to the main library. 

Below is a catch all to keep JavaStream bundled with the app during compile time. Feel free to request changes or provide more refined proguard rules. 

```
###########
# JAVASTEAM
###########
-keep class in.dragonbra.javasteam.** { *; }
```