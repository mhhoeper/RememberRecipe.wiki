# Project Specification
This page contains the specification for the RememberRecipe android app. The requirements of this specification are marked with the unique id `<tag>_<no>`.

## User Interface
`UI_001` The app's user interface shall show the following elements in the given order in vertical order: title, photo, tags, rating, reference and ingredients.

`UI_002` The app shall show a plus sign in its top right corner.

`UI_003` On pressing the plus sign the app shall behave like a new start (see section Start). 

`UI_004` All elements shall be stored as UTF-8.

### Start
`Start_001` Upon start of the android app the initialization by using `new_set` in [[JSON interface]] shall be called.

`Start_002` The returned `session_id` from the `new_set` function shall be stored for later use.

`Start_003` On start the title, tags, reference and ingredients fields shall be empty, no photos shall be shown and the rating shall be set to zero stars

### Title
`Title_001` The title shall be editable.

`Title_002` The title shall be stored to the `set_title` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds.

`Title_003` The title shall be capable of a length of at least 256 characters.

### Photo
`Photo_001` The photos shall be shown in horizontal order.

'Photo_002` Scrolling the photos horizontally shall be possible by swipe.

`Photo_003` Clicking a photo shall show its content full screen.

`Photo_004` Full screen photo display shall support zoom and pan.

`Photo_005` It shall be possible to exit full screen photo display.

`Photo_006` One additional element in the photo list shall be used to allow adding a new photo. When starting the app, there is no photo added and this additional element would be the only one displayed.

`Photo_007` Adding a new photo shall be possible by taking one with the device's camera or by choosing one from the gallery.

`Photo_008` The new photo shall be stored to the `add_photo` function of the [[JSON interface]].

`Photo_009` All photo functions (`add_photo`, `remove_photo` and `move_photo`) shall operate asynchronously with a queue inside the app in order not to let the user wait and to maintain consistency with the database behind the [[JSON interface]].

### Tags
`Tags_001` The tags shall be editable.

`Tags_002` The tags shall support auto-completion with those tags delivered by the `get_available_tags` function of the [[JSON Interface]].

`Tags_003` The tags auto-completion shall be case-insensitive.

`Tags_004` The tags shall allow free text, non-auto-completion-elements, multiple words and multiple auto-completion words.

`Tags_005` The tags shall be stored to the `set_tags` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds.

`Tags_006' The tags shall be capable of a length of at least 256 characters.

### Rating
`Rating_001` The rating shall be selectable.

`Rating_002` The rating shall be shown as stars.

`Rating_003` The rating shall allow zero to five stars.

`Rating_004` Touching a star sets the appropriate rating.

`Rating_005` The rating shall be stored to the `set_rating` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds. 

### References
`Ref_001` The references field shall be editable.

`Ref_002` The references field shall be stored to the `set_reference` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds.

`Ref_003` The reference field shall be capable of a length of at least 256 characters.

`Ref_004` The reference field shall display two lines.

`Ref_005` The reference field shall be scrollable if it contains more text.

### Ingredients
`Ingr_001` The ingredients shall be editable.

`Ingr_002` The ingredients shall support auto-completion with those ingredients delivered by the `get_available_ingredients` function of the [[JSON Interface]].

`Ingr_003` The ingredients auto-completion shall be case-insensitive.

`Ingr_004` The ingredients shall allow free text, non-auto-completion-elements, multiple words and multiple auto-completion words.

`Ingr_005` The ingredients shall be stored to the `set_ingredients` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds.

`Ingr_006' The ingredients shall be capable of a length of at least 1024 characters.

`Ingr_004` The ingredients shall display four lines.

`Ingr_005` The ingredients shall be scrollable if it contains more text.

## Build Process

## Language

## Testing

## Code Metric

## Documentation

## Feedback
