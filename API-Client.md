# API Client

The SDK provides an interface to the mParticle HTTP API by way of the [EventsApi](https://github.com/mParticle/mparticle-node-sdk/blob/master/docs/EventsApi.md) class.

### [Configuration](https://github.com/mParticle/mparticle-node-sdk/blob/master/src/api/Configuration.js)

At minimum, the `EventsApi` must be initialized with a `Configuration` object, containing an mParticle key and secret. You can find your mParticle key and secret by navigating to the [Apps](https://app.mparticle.com) section of the mParticle platform UI.

> You must associate your data with the correct key and secret. If your app is multi-platform, for example, be sure to send your Android data to your Android key/secret, and your iOS data to your iOS key/secret.

```javascript
var api = new mParticle.EventsApi(new mParticle.Configuration(
    'REPLACE WITH API KEY', 
    'REPLACE WITH API SECRET'));
```

### Uploading Data

The EventsAPI class exposes two interfaces:

- `bulkUploadEvents` - Accepts up to 100 `Batch` objects for up to 100 users.
- `uploadEvents` - Accepts a single `Batch` object for a single user

```javascript

var batch = new mParticle.Batch(mParticle.Batch.Environment.development);

batch.user_identities = new mParticle.UserIdentities();
batch.user_identities.customerid = '123456' // identify the user (required)

batch.user_attributes = {'hair color': 'brown'}

var event = new mParticle.AppEvent(mParticle.AppEvent.CustomEventType.Navigation, 
  'Hello World');

batch.addEvent(event);

var body = [batch]; // {[Batch]} Up to 100 Batch objects

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully.');
  }
};

api.bulkUploadEvents(body, callback);

// or upload a single batch
//api.uploadEvents(body, batch) 
```
