**list of changes since 6.14.0**

## libraries version
* `66eb67d` Upgraded to Wicket 6.15.0
* `35c15aa` Upgraded to Kendo UI Core 2014.1.416 (ASFv2)

## wicket-jquery-ui-core
* `7911fa4` Updated `Options#asString`, handling null; fixes #92
* `47573b6` Options: renamed `#fromList` to `#fromArray`
* `47573b6` JQueryAbstractBehavior#$(): removed `jQuery({ ... });`, delegated to `#toString()` - **WARNING** it is recommended to check your overrides and remove the `jQuery({})` statement of you are calling `#toString()`
* `47573b6` Marked `JQueryAbstractBehavior#toString()` non-final

## wicket-jquery-ui
* `706fc50` MessageDialog(s): added ctors with `List<DialogButton>`; fixes #100
* `758295d` Dialog: `#close` method is invoked prior to component evaluation (while using `target#add`); fixes #88
* `a4d7c2a` Added `AbstractWizard#refresh(AjaxRequestTarget)`; fixes #93 - **API BREAK** this may replace calls to `#onConfigure(AjaxRequestTarget)`
* `e3bdb31` Added `ITabsListener#isCreateEventEnabled()`
* `e3bdb31` Added `ITabsListener#isActivateEventEnabled()`
* `eb8c047` Added `IAccordionListener#isCreateEventEnabled()`; fixes #90
* `6752cec` Selectable: removed deprecated `#getSelectedItems()`, use `#getModelObject()` instead - **API BREAK** be sure to not have PropertyModel on `selectedItems`
* `df5d777` Selectable: added #getModel() 	
* `66eb67d` AbstractSlider: renamed `#init()` to `initialize()`

## wicket-jquery-ui-plugins
* `f4c9a33` SfMenu: Added pageparameter to ctors

## wicket-kendo-ui
* `9dd52a5` Added `Menu`
* `65d2509` Added `Notification` & `KendoFeedbackPanel`
* `41d4c26` Minor update in `MultiSelect`
* `3cba501` DataTable: added `ColumnButton(String name, IModel<String> text, String property)` 
* `3cba501` DataTable: removed `ColumnButton(final IModel<String> model, String property)`
* `3cba501` DataTable: removed `ColumnButton#getMarkupId()`
* `3474d14` DataTable: added `ToolbarAjaxBehavior`; fixes #97 
* `3474d14` DataTable: added `CurrencyPropertyColumn` 
* `3474d14` DataTable: renamed `ColumnButtonAjaxBehavior` to `ColumnAjaxBehavior` 
* `3474d14` DataTable: renamed `#newColumnButtonAjaxBehavior` to `#newColumnAjaxBehevior`
* `e0a8ed0` DataTable: Automatically set `sortable` option if provider IS-A `ISortStateLocator`; fixes #96
