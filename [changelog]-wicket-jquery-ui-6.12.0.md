## Backing libraries version
* Upgraded to `wicket-6.12.0`

## wicket-jquery-ui
* Added CustomTooltipBehavior
* Enhanced Menu & ContextMenu
* Fixed ContextMenu (hiding, when several in a page)
* TabbedPanel: Changed ctor signature
* Dialog: Added `DialogButton#match`
* Dialog: **Warning** Marked DialogButton#equals deprecated for String comparison (will not be supported in the next version)

## wicket-jquery-ui-calendar
* Calendar: renamed `isViewDisplayEnabled` to `isViewRenderEnabled`, `onViewDisplay` to `onViewRender`; #65
* Calendar: Handling event-objects; fixes #51. 
* Calendar: **Warning** `#isEditable` is now deprecated, will be removed in next version

## wicket-jquery-ui-plugins
* Added Superfish as Plugin - Thanks to JavaLuigi!

## wicket-kendo-ui
* Added Kendo UI's Console
* Added AjaxDatePicker, AjaxTimePicker & AjaxDateTimePicker; fixes #70
* Added ISplitterListener
* SplitterBehavior: Added `#collapse` & `#expand`
* SplitterBehavior: Added `#onExpand` & `#onCollapse`
* BorderLayout: Added `#collapse` & `#expand`
* BorderLayout: Added `#onExpand` & `#onCollapse`
* DataTable: Added `ColumnButton#match`
* DataTable: **Warning** Marked ColumnButton#equals() deprecated for String comparison (will not be supported in the next version)
* DataTable: Added `IColumn#getFormat`; fixes #71.
* DataTable: **API break**, generic `T` has been removed from `IColumn`

