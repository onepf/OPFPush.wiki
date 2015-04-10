You can use `BroadcastReceiver` instead of `EventListener` for receiving push events. 
Just extend `OPFPushReceiver` and add your receiver to AndroidManifest.xml with the following intent filter:

```xml
<receiver
    android:name="[YOUR_RECEIVER_NAME]"
    android:exported="false">
    
    <intent-filter>
        <action android:name="org.onepf.opfpush.intent.NO_AVAILABLE_PROVIDER" />
        <action android:name="org.onepf.opfpush.intent.RECEIVE" />
        <action android:name="org.onepf.opfpush.intent.REGISTRATION" />
        <action android:name="org.onepf.opfpush.intent.UNREGISTRATION" />
    </intent-filter>
</receiver>
```

**IMPORTANT** You can't use `EventListener` and `OPFPushReceiver` in the same project.