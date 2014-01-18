## Backing libraries version
* Upgraded to wicket-6.13.0
* Upgraded to kendoui.web.2013.3.1119

## wicket-jquery-ui-core
* Marked `Options#set` as final
* Marked `JQueryBehavior` `#selector`, `#method` & `#options` protected
* LabelPanel: Update constructor with generic '?' (instead of String)

## wicket-jquery-ui
* Marked `AbstractWizard#init(IWizardModel)` as final
* Added `JQueryIcon#isNone(String icon)`
* Button(s): Minor enhancements
* Selectable: Added #setSelectedItems to allow overriding #newWidgetBehavior

## wicket-jquery-ui-calendar
* Calendar: Removed 'rows' arg from `DataSourceBehavior` ctor (unused)
* Calendar: Added start/end date to `ICalendarListener#onViewRender`; fixes #80 - **API BREAK**

## wicket-jquery-ui-plugins
* RangeDatePicker: Updated `DateRange#today` (0:00:00 to 23:59:59)
* RangeDatePicker: triggering on `onRangeChange` event (instead of `onChange`) - **API Break (functional)**
* RangeDatePicker: Dates are now UTC based, JSON is timezone agnostic - **API Break (functional)**
* WysiwygEditor: Fixed model issue
* WysiwygEditor: Fixed `PackageResourceGuard` initialization issue
* WysiwygEditor: Updated DefaultWysiwygToolbar_de.properties.xml; #78
* WysiwygEditor: Added DefaultWysiwygToolbar properties; removed call to `#setLocale(ENGLISH)`; fixes #78
* WysiwygEditor: Fixed HTML warnings
* WysiwygEditor: Fixed `PackageResourceGuard` initialization issue

## wicket-kendo-ui
* Renamed *com.googlecode.wicket.jquery.ui.kendo* to *com.googlecode.wicket.kendo.ui*
* Added `KendoBehaviorFactory#show` & `KendoBehaviorFactory#hide`
* Editor: Added missing `#setEscapeModelStrings(false)` in ctors; fixes #76
* Button: Added `KendoIcon`
* Button: Fixed `ButtonBehavior` (wrong extends)
* Button/AjaxButton: New implementation using new kendoButton method
* DataTable: Added `#show(target)` & `#hide(target)`
* DataTable: Added `DataTable` `#onShow(target)` & `#onHide(target)`
* DataTable: Added `IColumn#getMenu`
* DataTable: Added `IColumn#getFilterable`
* DataTable: Added `IColumn#getAggregates`
* DataTable: Added `IColumn#getGroupHeaderTemplate` & `IColumn#getGroupFooterTemplate`
* DataTable: Added `AbstractColumn#isVisible()`
* DataTable: Handling `ISortStateLocator`
* DataTable: Handling `IFilterStateLocator` (without 'logic' & 'operator')

