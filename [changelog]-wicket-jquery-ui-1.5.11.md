## libraries version
* Upgraded to Wicket 1.5.11
* Upgraded to jQuery UI 1.11.0
* Upgraded to Kendo UI Core 2014.1.416 (ASFv2)
* Upgraded to fullcalendar-1.6.4

## wicket-jquery-ui-core
* Marked `JQueryAbstractBehavior#toString()` non-final
* Marked `JQueryBehavior` `#selector`, `#method` & `#options` protected
* Marked `Options#set` as final
* Renamed `Options#fromList` to `Options#fromArray`
* Updated `Options#asString`, handling null; fixes #92
* `Options#asString()` escapes quotes - **API BREAK**: be sure you are not already escaping quotes
* `JQueryAbstractBehavior#$()`: removed `jQuery({ ... });`, delegated to `#toString()` - **WARNING** it is recommended to check your overrides and remove the `jQuery({})` statement of you are calling `#toString()`
* `LabelPanel`: Update ctor with generic '?' (instead of String)

## wicket-jquery-ui
* Added `AbstractDialog#isEscapeCloseEventEnabled()`; fixes #105
* Added `AbstractWizard#refresh(AjaxRequestTarget)`; fixes #93 - **API BREAK** this may replace calls to `#onConfigure(AjaxRequestTarget)`
* Added `ITabsListener#isCreateEventEnabled()`
* Added `ITabsListener#isActivateEventEnabled()`
* Added `IAccordionListener#isCreateEventEnabled()`; fixes #90
* Added `IAccordionListener#isActivateEventEnabled()`; fixes #90
* Added `JQueryIcon#isNone(String icon)`
* Added `PositionBehavior`
* Marked `AbstractWizard#init(IWizardModel)` as final
* Renamed `AbstractSlider#init()` to `AbstractSlider#initialize()`
* Renamed `FormButtonAjaxBehavior` to `ButtonAjaxPostBehavior`
* `Menu`: there is a display issue in sub-menu items, depending on the theme used (http://bugs.jqueryui.com/ticket/10162)
* `MenuBehavior`: no need `a` tags in menu-items anymore
* `AutoCompleteTextField`: no need `a` tags to be returned by `IJQueryTemplate#getText()`
* `MessageDialog(s): added ctors with `List<DialogButton>`; fixes #100
* Dialog: `#close` method is invoked prior to component evaluation (while using `target#add`); fixes #88
* Dialog: Added `DialogButton#match`
* Dialog: **Warning** Marked DialogButton#equals deprecated for String comparison (will not be supported in the next version)


## wicket-jquery-ui-calendar
* Added `CalendarModelBehavior#setStartDate(model, date)` & `CalendarModelBehavior#setEndDate(model, date)`
* Added start/end date to `ICalendarListener#onViewRender`; fixes #80 - **API BREAK**
* Added allDay flag to `ICalendarListener#onDayClick`; fixes #55
* Renamed `isViewDisplayEnabled` to `isViewRenderEnabled`, `onViewDisplay` to `onViewRender`; #65
* Changed `CalendarModel#setSart` & `CalendarModel#setEnd` to public
* Changed `CalendarModelBehavior#newRequestHandler` visibility to protected
* Handling event-objects; fixes #51. 

## wicket-jquery-ui-plugins
* RangeDatePicker: Updated `DateRange#today` (0:00:00 to 23:59:59)
* RangeDatePicker: triggering on `onRangeChange` event (instead of `onChange`) - **API Break (functional)**
* RangeDatePicker: Dates are now UTC based, JSON is timezone agnostic - **API Break (functional)**

## wicket-kendo-ui
* Added `IChoiceRenderer`
* Added `Notification` & `KendoFeedbackPanel`
* Added `KendoBehaviorFactory#show` & `KendoBehaviorFactory#hide`
* Removed DataTable - please upgrade to 6.x
* Removed Editor - please upgrade to 6.x
* Removed Calendar#isEditable`
* Renamed *com.googlecode.wicket.jquery.ui.kendo* to *com.googlecode.wicket.kendo.ui*
* Renamed `ComboBoxRenderer` to `ChoiceRenderer` - **API BREAK**
* `Button`: Added `KendoIcon`
* `Button`: Fixed `ButtonBehavior` (wrong extends)
* `Button`/`AjaxButton`: New implementation using new `kendoButton` method
* `Menu`: updated ctor's argument with `List<? extends IMenuItem>`
* `UrlMenuItem`: updated ctor's argument `url` as `CharSequence`
