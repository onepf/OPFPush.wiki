## Download

Download [the latest JAR](https://github.com/onepf/OPFPush/releases/download/v0.3.0/opfpush-0.3.0.jar) of OPFPush and [the latest JAR](https://github.com/onepf/OPFUtils/releases/download/v0.1.22/opfutils-0.1.22.jar) of OPFUtils or grab it via Gradle:
```groovy
compile 'org.onepf:opfpush:0.3.0'
compile 'org.onepf:opfutils:0.1.22'
```

or Maven
```xml
<dependency>
    <groupId>org.onepf</groupId>
    <artifactId>opfpush</artifactId>
    <version>0.3.0</version>
</dependency>
<dependency>
    <groupId>org.onepf</groupId>
    <artifactId>opfutils</artifactId>
    <version>0.1.22</version>
</dependency>
```

## AndroidManifest.xml
If you use JAR dependencies add to your AndroidManifest.xml file the following permissions:
```xml   
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.WAKE_LOCK"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```
    
and the following receivers:
```xml
<receiver android:name="org.onepf.opfpush.BootCompleteReceiver">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED"/>
    </intent-filter>
</receiver>

<receiver android:name="org.onepf.opfpush.PackageChangeReceiver">
    <intent-filter>
        <action android:name="android.intent.action.PACKAGE_REPLACED" />
        <action android:name="android.intent.action.PACKAGE_REMOVED" />

        <data android:scheme="package" />
    </intent-filter>
</receiver>

<receiver android:name="org.onepf.opfpush.RetryBroadcastReceiver"/>
```