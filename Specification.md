# Project Specification for Step 1 (Recording of Recipes)
This page contains the specification for the RememberRecipe android app. The requirements of this specification are marked with the unique id `<tag>_<no>`.

## User Interface
`UI_001` The app's user interface shall show the following elements in the given order in vertical order: title, photo, tags, rating, reference and ingredients.

`UI_002` The app shall show a plus sign in its top right corner.

`UI_003` On pressing the plus sign the app shall behave like a new start (see section Start). 

`UI_004` All elements shall be stored as UTF-8.

`UI_005` A UI kit should be used.

`UI_006` It an UI kit is used, it shall be open source.

`UI_007` For all texts displayed in the app a single file containing all the texts shall be used. This allows changing the language later.

`UI_008` The language file shall be UTF-8.

`UI_009` The language used shall be English.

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

`Photo_002` Scrolling the photos horizontally shall be possible by swiping left and right.

`Photo_003` Clicking a photo shall show its content full screen.

`Photo_004` Full screen photo display shall support zoom and pan.

`Photo_005` It shall be possible to exit full screen photo display.

`Photo_006` One additional element in the photo list shall be used to allow adding a new photo. When starting the app, there is no photo added and this additional element would be the only one displayed.

`Photo_007` Adding a new photo shall be possible by taking one with the device's camera or by choosing one from the gallery.

`Photo_008` The new photo shall be stored to the `add_photo` function of the [[JSON interface]].

`Photo_009` The photo shall be stored to the `add_photo` function in its original size.

`Photo_010` All photo functions (`add_photo`, `remove_photo` and `move_photo`) shall operate asynchronously with a queue inside the app in order not to let the user wait and to maintain consistency with the database behind the [[JSON interface]].

`Photo_011` The app shall support at least 32 photos.

`Photo_012` It shall be possible to delete photos.

`Photo_013` On deletion of a photo the function `remove_photo` of the [[JSON interface]] shall be called. Good to know: The `photo_no` of all photos of the current `session_id` with a higher `photo_no` than the deleted one is decremented. Such, there is no gap in the photo numeration.

`Photo_014` It shall be possible to change the order of the photos by moving one to another position.

`Photo_015` On rearrangement of one photo the function `move_photo` of the [[JSON interface]] shall be called. Good to know: The photos are not exchanged on the move command. The moving photo creates a gap in the photo numeration, all affected photos move one position to fill this gap. This creates a new gap at the target position of the moving photo and this is the new `photo_no` of the moving photo.

### Tags
`Tags_001` The tags shall be editable.

`Tags_002` The tags shall support auto-completion with those tags delivered by the `get_available_tags` function of the [[JSON Interface]].

`Tags_003` The tags auto-completion shall be case-insensitive.

`Tags_004` The tags shall allow free text, non-auto-completion-elements, multiple words and multiple auto-completion words.

`Tags_005` The tags shall be stored to the `set_tags` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds.

`Tags_006` The tags shall be capable of a length of at least 256 characters.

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

`Ingr_006` The ingredients shall be capable of a length of at least 1024 characters.

`Ingr_004` The ingredients shall display four lines.

`Ingr_005` The ingredients shall be scrollable if it contains more text.

## Development Process
`Dev_001` The development of the app shall be performed in this github repository.

## Build Process
`Build_001` The build process shall work on source files.

`Build_002` The build process shall produce an installable APK.

`Build_003` The tools necessary for build process shall be open source.

TODO: Build process completely on Linux from source to APK possible?

## Testing
`Test_001` The test tools shall be open source.

`Test_002` The test shall include usage of [[JSON interface]]. Use the function `read_back_data` for checking correct usage.

TODO: Automated user interface test for android in Linux possible?

## Code Metric
`Code_001` One file of code shall not exceed 100 lines of code.

## Documentation
`Doc_001` The code documentation shall be in English language.

`Doc_002` Each file in the project shall be documented in descriptive text at its beginning with at least 400 characters. This does not include parameter or variable description.

`Doc_003` Each function shall be documented in descriptive text with at least 200 characters. This does not include parameter or variable description.

`Doc_004` Each function description shall include descriptive text for each parameter.

`Doc_005` For ten lines of code shall be documented at an average of 100 characters.