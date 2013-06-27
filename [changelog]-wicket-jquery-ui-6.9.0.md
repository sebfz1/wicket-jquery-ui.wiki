### Libraries version
* Wicket 6.9.0 (upgraded)
* jQuery UI 1.10.3 (unchanged)
* Kendo UI web 2013.1.319 (unchanged)

wicket-jquery-ui has been fully tested upon jquery-1.9.1

### wicket-jquery-ui
* Added `InputDialog#isRequired`
* Added `AutoCompleteTextField#getRenderer()`
* Added `ContextMenu` & `ContextMenuBehavior`
* Added jquery-ui-1.10.3.custom.js (non minified); fixes #41
* Updated `IndicatingAjaxButton`, fixes #39
* Removed `<p></p>` tags in `AccordionPanel.html`; fixes #42

### wicket-jquery-ui-calendar
* Added Calendar `viewDisplay`; fixes #40
* Added `resourceDay`, `resourceWeek`, `resourceNextWeeks`, `resourceMonth` to `CalendarView`; fixes #40  
(if you are using the resourceviews fork - http://tux.fi/~jarnok/fullcalendar-resourceviews/)

### wicket-jquery-ui-plugins
* Added `WysiwygEditor` (thanks to solomax & andunslg) - http://mindmup.github.io/bootstrap-wysiwyg/
* Added `FixedHeaderTable` (thanks to solomax) - http://www.fixedheadertable.com/

### wicket-kendo-ui
* Added Kendo DataTable.  
Implementation is not yet complete (it's a complex widget); therefore the implementation *may be* subject to change.
