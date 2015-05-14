Add the following peace of code in your `Application.onCreate()` method:

```java
Configuration.Builder configBuilder = new Configuration.Builder()
                .addProviders(new GCMProvider(this, GCM_SENDER_ID)) //Your sender ID.
                .setEventListener(new SimpleEventListener() {
                    @Override
                    public void onMessage(Context context, String providerName, Bundle extras) {
                        //Show notification
                    }

                    @Override
                    public void onRegistered(Context context, String providerName, String registrationId) {
                        //Send registration id to your 3rd party server.
                    }
                });

OPFPush.init(this, configBuilder.build());
OPFPush.getHelper().register();
```
Add dependency and update your AndroidManifest.xml file as described on this [page][gcm-push-provider].

It's all you have to do for simple using of GCM.

[gcm-push-provider]: https://github.com/onepf/OPFPush/tree/master/opfpush-providers/gcm