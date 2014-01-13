## Backing libraries version
* Upgraded to wicket-6.13.0
* Upgraded to kendoui.web.2013.3.1119

## wicket-jquery-ui-core
* Marked `Options#set` as final
* LabelPanel: Update constructor with generic '?' (instead of String)
* Marked `JQueryBehavior` `#selector`, `#method` & `#options` protected

## wicket-jquery-ui
* Marked `AbstractWizard#init(IWizardModel)` as final
* Added `JQueryIcon#isNone(String icon)`
* Button(s): minor enhancements

## wicket-jquery-ui-calendar
* Calendar: Removed 'rows' arg from `DataSourceBehavior` ctor (unused)
* Calendar: Added start/end date to `ICalendarListener#onViewRender`; fixes #80 - **API BREAK**

## wicket-jquery-ui-plugins
* RangeDatePicker: Updated `DateRange#today` (0:00:00 to 23:59:59)
* RangeDatePicker: triggering on `onRangeChange` event (instead of `onChange`) - **API Break (functional)**
* WysiwygEditor: fixed model issue
* WysiwygEditor: fixed `PackageResourceGuard` initialization issue
* WysiwygEditor: Updated DefaultWysiwygToolbar_de.properties.xml; #78
* WysiwygEditor: Added DefaultWysiwygToolbar properties; removed call to `#setLocale(ENGLISH)`; fixes #78

## wicket-kendo-ui
* Renamed *com.googlecode.wicket.jquery.ui.kendo* to *com.googlecode.wicket.kendo.ui*
* Editor: Added missing `#setEscapeModelStrings(false)` in ctors; fixes #76
* Button: Added `KendoIcon`
* Button: Fixed `ButtonBehavior` (wrong extends)
* Button/AjaxButton: new implementation using new kendoButton method
* DataTable: Added `#show(target)` & `#hide(target)`
* DataTable: Added `DataTable` `#onShow(target)` & `#onHide(target)`
* DataTable: Added `IColumn#getMenu`
* DataTable: Added `IColumn#getFilterable`
* DataTable: Added `IColumn#getAggregates`
* DataTable: Added `IColumn#getGroupHeaderTemplate` & `IColumn#getGroupFooterTemplate`
* Added `KendoBehaviorFactory#show` & `KendoBehaviorFactory#hide`

