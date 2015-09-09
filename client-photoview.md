## Functions

#### `render(opts)`
Render a photo slider, uses left/right swipes for navigating to the next/previous image. Supports pinch-to-zoom, double-tap-and-hold zoom. Will render a single-photo view when no `getNeighbourIds` function is provided. Identifiers can either be photo keys, urls, or an id of the plugin using this library. Normally the identifier is considered to be a key from the Photo module, if `idToPhotoKey` is present then this function will be used to translate the plugin's identifier to a key. If `keysAreUrls` is true then the resulting key (possibly after using `idToPhotoKey`) is considered as a full url instead of only a key from the Photo module.

* `opts.current`: Identifier of the current photo.
* `opts.idToPhotoKey`: A function to translate identifiers to keys from Photo or urls (if not present then identifiers are assumed to be Photo keys).
* `opts.keysAreUrls`: Set to true to indicate that the photo keys are urls instead of Photo keys.
* `opts.getNeighbourIds`: Function to get the left and right identifier by supplying the current one. The function will be called with the identifier of the current photo, expects [left,right], set left and/or right to undefined to indicate the end of the sequence (bounce effect will apply to indicate the end).
* `opts.fullHeight`: Set to true if the photo view should use the complete page height.
* `opts.content`: Function that takes a photo identifier and renders the content below the photo, when a user swipes to the next/previous photo this function will be called again to render the content of the new photo.