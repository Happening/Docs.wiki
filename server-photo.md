Receive and manipulate user submitted photos.

```coffeescript
Photo = require 'photo'
Db = require 'db'

exports.onPhoto = (info) !->
	newInfo = Photo.crop {left: 100, right: 100, top: 100, bottom: 100}
	Db.shared.set 'myPhotoKey', newInfo.key
```

This module (only) works in unison with the [`photo` client module](api/client/photo). Check that page for a more extensive walkthrough.

## Events

#### `onPhoto(info,claimArg)`
Invoked when a photo is both claimed and uploaded. The `info` object will have the same fields as returned from the `get(key)` function.

Return `false` to discard the photo. When anything else except `undefined`, it will be assigned to the `data` field of a photo, which is included in the info hash.

## Functions

#### `get(key)`

Gets photo info array for given key. The info array contains the following fields:

| Key   | Value |
| ----- | ----- |
| key | Photo key; when the key is known, users can view the image. |
| type | Image type. Maps to the values returned by PHP's `imageTypes()`. |
| userId | User id of the Happening member that submitted the photo. Can be 0. |
| width | Unscaled image width. |
| height | Unscaled image height. |
| size | File size of the unscaled image. |
| data | Custom data returned by onPhoto after claiming the photo. |

#### `list(userId?)`
List of all photos uploaded to this plugin. When `userId` is supplied, the list is filtered to only match photos for this user.

#### `delete(photoKey)`
Delete photo original and all scaled versions.

#### `claim(guid,claimArg=true)`
Claim a photo server-side. When the photo was already uploaded, this will result in the `onPhoto()` event firing synchronously (yet do not assume this is always the case).