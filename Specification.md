# Project Specification
This page contains the specification for the RememberRecipe android app. The requirements of this specification are marked with the unique id `<tag>_<no>`.

## User Interface
`UI_001` The app's user interface shall show the following elements in the given order in vertical order: title, photo, tags, rating, reference and ingredients.

`UI_002` The app shall show a plus sign in its top right corner.

`UI_003` On pressing the plus sign the app shall behave like a new start (see section Start). 

### Start
`Start_001` Upon start of the android app the initialization by using `new_set` in [[JSON interface]] shall be called.

`Start_002` The returned `session_id` from the `new_set` function shall be stored for later use.

`Start_003` On start the title, tags, reference and ingredients fields shall be empty, no photos shall be shown and the rating shall be set to zero stars

### Title
`Title_001` The title shall be editable.

`Title_002` The title shall be stored to the `set_title` function of the [[JSON interface]] at least when focus leaves the element or the app is closed.

`Title_003` The title shall be capable a length of at least 256 characters.

`Title_004` The title shall be stored and displayed in UTF-8.

### Photo

### Tags

### Rating

### References

### Ingredients

## Build Process

## Language

## Testing

## Code Metric

## Documentation

## Feedback
