# Grid Jumpto
Displays a horizontal bar containing letters and/or numbers as links.  The user can click on one of the links to be taken to a section of a grid.  For instance, if a grid contains a list of customer names, and the user clicks on "F", the application will automatically position the grid to the customers that begin with "F".

[Download here](https://github.com/nickdeppe/profoundui-widgets/blob/master/gridjumpto.js)

## Example
![Grid Jumpto Widget](https://raw.githubusercontent.com/nickdeppe/profoundui-widgets/master/gridjumpto.png)

## Usage

1. Set the list of characters in the value field.  By default, this field is set to ABCDEFGHIJKLMNOPQRSTUVWXYZ.  You can add numbers or special characters.
1. Set the DescriptionText property.  This will set the text that appears at the beginning of the object.  By default, this is set to "Jump To: ".
1. Set the FieldName property.  This is the name of the RPG field within the grid that will used to jump to.  If this property is not specified, then the widget will not work.
1. Set the GridName property.  This is the object ID of the grid that will be controlled.  By default, this is set to Grid1.  If this is not set properly, the widget will not work.
1. Set the css class property.  By default, this is set to "jumpto", but can be changed.  Child HTML elements within the widget will be assigned class names as follows:
* The DescriptionText will be named the parent class + "-text", ie "jumpto-text".
* The links will be named the parent class + "-link", ie "jumpto-link".

## Limitations
* This will not work with page-at-a-time subfiles.  The entire subfile must be loaded for this to work properly.
* Whatever field is set in the FieldName property must be sorted in ascending order for this to work.  If user sorting is enabled for the grid, this will not work. See below in the "To Do" list.

## To Do
* If this is used on a grid that allows for user sorting, it's not going to work so well.  The subfile grid needs to be sorted by the field that is being used in the instance of the widget.  It would be nice to have some functionality that allowed the widget to control the sorting in the grid in order to eliminate this problem, but no such functionality exists in the API at this time.  I put in a request with Profound Logic to add this function to the API.  If an when that is implemented, I will add that functionality to this widget.
* Perhaps add functionality to post back to an RPG field to handle custom positioning in the RPG program?