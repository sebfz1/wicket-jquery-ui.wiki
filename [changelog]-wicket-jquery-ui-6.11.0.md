## Backing libraries version
* upgraded to `wicket-6.11.0`
* upgraded to `fullcalendar-1.6.4`

## wicket-jquery-ui
**API BREAK**  
`DraggableListener#onDragStart(AjaxRequestTarget)` and `#onDragStop(AjaxRequestTarget)` changed to `#onDragStart(AjaxRequestTarget, int, int)` and `#onDragStop(AjaxRequestTarget, int, int)`

* Updated `DraggableBehavior`, handling position and offset on drag-start and drag-stop; fixes #63
* Updated `DateTimePicker` (NPE on calling `#setTimePickerEnabled(false)` just after `new DateTimePicker()`); fixes #61
* Added `PositionBehavior`

## wicket-jquery-ui-calendar
**API BREAK**  
* Added allDay flag to `ICalendarListener#onDayClick`; fixes #55
