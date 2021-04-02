# Project Specification for Step 1 (Recording of Recipes)
This page contains the specification for the RememberRecipe android app. The requirements of this specification are marked with the unique id `<tag>_<no>`.

## User Interface
`UI_001` The app shall be realized with two screens: the recipe recording screen and the camera screen.

`UI_002` All elements shall be stored as UTF-8.

`UI_003` The standard android UI shall be used.

### Recipe Recording Screen
`UI_101` The recipe recording screen shall show the following elements in the given order in vertical order: title, photo, tags, rating, reference and ingredients.

`UI_102` The screen shall be scrollable as the elements do not fit on small mobile screens.

`UI_103` The screen shall offer a standard main menu.

`UI_104` The main menu shall have the entry 'New Recipe'.

`UI_105` On pressing the menu entry 'New Recipe' the app shall behave like a new start (see section Start). 

`UI_106` The screen shall show a camera button (Floating Action Button) at the lower right of the screen.

`UI_107` On pressing the camera button, the camera screen shall open.

For requirements of the title, photo, tags, rating, reference and ingredients, see below.

### Camera Screen
`UI_201` The camera screen shall show the camera image and two buttons: Take Picture and Cancel

`UI_202` For realizing the camera screen the code https://github.com/ravi8x/AndroidCamera should be used. Equivalent implementations are also possible.

`UI_203` On pressing the Take Picture button a photo shall be taken and stored in such way, it can be shown in the image slider on the main screen (see secion Photo Slider).

`UI_204` After the photo is stored the app shall call the `add_photo` function of the [[JSON interface]].

`UI_205` The photo shall be stored to the `add_photo` function in its original size.

`UI_206` After the photo is stored to the `add_photo` function the app shall go back to the recipe recording screen.

`UI_207` On pressing the Cancel button the app shall go back to the recipe recording screen without storing a photo.


### Start
`Start_001` Upon start of the android app the initialization by using `new_set` in [[JSON interface]] shall be called.

`Start_002` The returned `session_id` from the `new_set` function shall be stored for later use.

`Start_003` On start the title, tags, reference and ingredients fields shall be empty, no photos shall be shown and the rating shall be set to zero stars


### Title
`Title_001` The title shall be editable.

`Title_002` The title shall be stored to the `set_title` function of the [[JSON interface]] at least when focus leaves the element or the app is closed or the time period after the last change exceeds five seconds.

`Title_003` The title shall be capable of a length of at least 256 characters.


### Photo Slider
`Photo_001` The stored photos shall be shown in the Photo Slider.

`Photo_002` The library https://github.com/smarteist/Android-Image-Slider should be used, or something equivalent.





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

## Development and Build Process
`Dev_001` The development of the app and all its configurations shall be performed in this github repository.

`Dev_002` Android Studio shall be taken as development environment.

`Dev_003` Java shall be used as programming language.

`Dev_004` The build process shall work on source files.

`Dev_005` The build process shall produce an installable APK.


## Testing
Testing will be performed manually. At least one test for each requirement will be performed.

## Code Metric
`Code_001` One file of code shall not exceed 100 lines of code.

## Documentation
`Doc_001` The code documentation shall be in English language.

`Doc_002` Each file in the project shall be documented in descriptive text at its beginning with at least 400 characters. This does not include parameter or variable description.

`Doc_003` Each function shall be documented in descriptive text with at least 200 characters. This does not include parameter or variable description.

`Doc_004` Each function description shall include descriptive text for each parameter.

`Doc_005` For ten lines of code shall be documented at an average of 100 characters.