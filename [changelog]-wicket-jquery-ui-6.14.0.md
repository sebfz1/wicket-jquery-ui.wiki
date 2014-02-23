*List of changes since 6.13.0*

## libraries version
* `262fb83` Upgraded to jquery-ui-1.10.4

## wicket-jquery-ui-core
* `Options#asString()` escapes quotes - **API BREAK**: be sure you are not already escaping quotes

## wicket-jquery-ui
* `2fbb544` Added `IAccordionListener#isActivateEventEnabled()`; fixes #90

## wicket-jquery-ui-plugins
* `7491958` WysiwygEditor: fixed Bootstrap style conflict
* `e84bcbd` Updated bootstrap-wysiwyg.js

## wicket-kendo-ui
* `370e155` Added `MultiSelect` - **experimental** implementation subject to change
* `3f26dd8` Added `IChoiceRenderer`
* `3f26dd8` Renamed `ComboBoxRenderer` to `ChoiceRenderer` - **API BREAK**
* `c378f86` DataTable: Added `CSVDataExporter`
* `c293626` DataTable: Added `DatePropertyColumn`; fixes #71
* `5ea3762` DataTableBehavior: modified constructors, takes list of `IColumn`
