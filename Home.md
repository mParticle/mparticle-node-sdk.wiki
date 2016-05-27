Welcome to the mparticle-python-sdk wiki!

### Background

This SDK is a helper library for the mParticle server-to-server HTTP API, it exposes mParticle's schema as simple models and provides an HTTP client interface. This SDK is stateless and will only send the data that you populate, whereas our mobile SDKs will automatically collect app and device information, session events, install events, and maintain persistence. Read this wiki for a general overview and examples, and [contact our customer support team](mailto:support@mparticle.com) to make sure you're feeding the platform with the right data to power your integrations.

## Model and API Overview

#### [`Batch`](https://github.com/mParticle/mparticle-python-sdk/blob/master/docs/Batch.md)

All data sent via the SDK must be encapsulated in a [Batch](https://github.com/mParticle/mparticle-python-sdk/blob/master/mparticle/models/batch.py) object. Each Batch is associated with a **single user**. Batch objects must be associated with an environment (`production` or `development`) to properly silo your testing and production data.

```python
import mparticle
batch = mparticle.Batch()
batch.environment = 'development'
```

#### [`UserIdentities`](https://github.com/mParticle/mparticle-python-sdk/blob/master/docs/UserIdentities.md)

Most use-cases require that data be associated with a user identity, for example:

- If you're also sending data to mParticle via our mobile SDKs, set a customer ID both via the mobile SDKs and this SDK so that mParticle can correctly associate data with each user.
- Several marketing automation and audience integrations are powered by email. 

```python
identities = mparticle.UserIdentities()
identities.customerid = '123456'
identities.email = 'user@example.com'
batch.identities = identities
```

#### [`DeviceInformation`](https://github.com/mParticle/mparticle-python-sdk/blob/master/docs/DeviceInformation.md)

The `DeviceInformation` object describes a mobile device that should be associated with this batch. Crucially, it exposes properties for device identities (Apple IDFA and Google Advertising ID) which are required for nearly all mParticle Audience integrations.

```python
device_info = mparticle.DeviceInformation()
//set any IDs that you have for this user
device_info.ios_advertising_id = '07d2ebaa-e956-407e-a1e6-f05f871bf4e2'
device_info.android_advertising_id = 'a26f9736-c262-47ea-988b-0b0504cee874'
batch.device_info = device_info
```

#### User Attributes

The mParticle audience platform can be powered by only sending a combination of user attributes, used to describe segments of users, and device identities/user identities used to then target those users.

```python
//arbitrary example allowing you to create a segment of users trial users
batch.user_attributes = {'Account type': 'trial', 'TrialEndDate':'2016-12-01'}
```

#### Events

Events are central to many of mParticle's integrations; analytics integrations typically require events, and you can create mParticle Audiences based on the recency and frequency of different events. All events should be associated with a timestamp reflecting when they actually occurred, otherwise they will be assigned a timestamp when mParticle receives them.

##### [`AppEvent`](https://github.com/mParticle/mparticle-python-sdk/blob/master/docs/AppEvent.md)

##### LTV Increase

##### [`ProductAction`](https://github.com/mParticle/mparticle-python-sdk/blob/master/docs/ProductAction.md)

##### Sessions