## Backing libraries version
* upgraded to Wicket 6.10.0
* upgraded to fullcalendar-1.6.3

## wicket-jquery-ui-core
* `JQueryBehavior.selector` class attribute has been marked as private; added `#getSelector()` accessor.
* `JQueryBehavior.options` class attribute has been marked as private; added `#getOptions()` accessor.
* `JQueryBehavior.method` class attribute has been marked as private; added `#getMethod()` accessor.
* added `Sortable`& `SortableBehavior`; work still in progress (connectWith is not fully functionnal yet)

## wicket-jquery-ui
* `FormButtonAjaxBehavior` renamed to `ButtonAjaxPostBehavior`

## wicket-jquery-ui-calendar
* changed `CalendarModelBehavior#newRequestHandler` visibility to protected
* changed `CalendarModel#setSart` & `CalendarModel#setEnd` to public
* added `CalendarModelBehavior#setStartDate(model, date)` & `CalendarModelBehavior#setEndDate(model, date)`

