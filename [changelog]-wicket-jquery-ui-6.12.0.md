## Backing libraries version
* Upgraded to `wicket-6.12.0`

## wicket-jquery-ui
* Added `CustomTooltipBehavior`
* Changed `TabbedPanel` signature
* Enhanced `Menu` & `ContextMenu`
* Fixed `ContextMenu` (hiding, when several in a page)

## wicket-jquery-ui-calendar
* Calendar: renamed `isViewDisplayEnabled` to `isViewRenderEnabled`, `onViewDisplay` to `onViewRender`; #65
* Calendar: Handling event-objects; fixes #51. 
**Warning** `#isEditable` is now deprecated, will be removed in next version

## wicket-jquery-ui-plugins
* Added Superfish as Plugin - Thanks to JavaLuigi!

## wicket-kendo-ui
* Added Kendo UI's `Console`
* Added `AjaxDatePicker`, `AjaxTimePicker` & `AjaxDateTimePicker`; fixes #70
* DataTable: Added `IColumn#getFormat`; fixes #71.
**API break**, generic `T` has been removed from `DataTable`

