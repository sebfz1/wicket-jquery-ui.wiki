## libraries version
* Upgraded to Wicket 1.5.11
* Upgraded to jQuery UI 1.11.0
* Upgraded to Kendo UI Core 2014.1.416 (ASFv2)
* Upgraded to fullcalendar-1.6.4


## wicket-jquery-ui-core
* Marked `JQueryAbstractBehavior#toString()` non-final
* Marked `JQueryBehavior` `#selector`, `#method` & `#options` protected
* `JQueryAbstractBehavior#$()`: removed `jQuery({ ... });`, delegated to `#toString()` - **WARNING** it is recommended to check your overrides and remove the `jQuery({})` statement if you are calling `#toString()`
* `LabelPanel`: Update ctor with generic '?' (instead of String)

#### IJQueryWidget 
* Added `onBeforeRender(JQueryBehavior)` and `onConfigure(JQueryBehavior)` - **(*) see important note below**

#### Options
* Marked `Options#set` as final
* Renamed `Options#fromList` to `Options#fromArray`
* Updated `Options#asString`, handling null; fixes #92
* `Options#asString()` escapes quotes - **API BREAK** be sure you are not already escaping quotes


## wicket-jquery-ui
* Added `JQueryIcon#isNone(String icon)`
* Added `PositionBehavior`
* Renamed `FormButtonAjaxBehavior` to `ButtonAjaxPostBehavior`

#### Dialog
* Added `DialogButton#match`
* Added `AbstractDialog#isEscapeCloseEventEnabled()`; fixes #105
* `MessageDialog`: added ctors with `List<DialogButton>`; fixes #100
* `#close` method is invoked prior to component evaluation (while using `target#add`); fixes #88
* **Warning** Removed `DialogButton#equals` for String comparison - **API Break (functional)**

#### Wizard
* Added `AbstractWizard#refresh(AjaxRequestTarget)`; fixes #93 - **API BREAK** this may replace calls to `#onConfigure(AjaxRequestTarget)`
* Marked `AbstractWizard#init(IWizardModel)` as final

#### TabbedPanel
* Added `ITabsListener#isCreateEventEnabled()`
* Added `ITabsListener#isActivateEventEnabled()`

#### AccordionPanel
* Added `IAccordionListener#isCreateEventEnabled()`; fixes #90
* Added `IAccordionListener#isActivateEventEnabled()`; fixes #90

#### Menu
* There is a display issue in sub-menu items, depending on the theme used (http://bugs.jqueryui.com/ticket/10162)
* `Menu`: updated ctor's argument with `List<? extends IMenuItem>`
* `MenuBehavior`: no need `a` tags in menu-items anymore
* `UrlMenuItem`: updated ctor's argument `url` as `CharSequence`

#### AutoCompleteTextField
* `AutoCompleteTextField`: no need `a` tags to be returned by `IJQueryTemplate#getText()`

#### Slider
* Renamed `AbstractSlider#init()` to `AbstractSlider#initialize()`


## wicket-jquery-ui-calendar
* Added `CalendarModelBehavior#setStartDate(model, date)` & `CalendarModelBehavior#setEndDate(model, date)`
* Added start/end date to `ICalendarListener#onViewRender`; fixes #80 - **API BREAK**
* Added `allDay` flag to `ICalendarListener#onDayClick`; fixes #55
* Renamed `isViewDisplayEnabled` to `isViewRenderEnabled`, `onViewDisplay` to `onViewRender`; #65
* Removed `Calendar#isEditable`
* Changed `CalendarModel#setSart` & `CalendarModel#setEnd` to public
* Changed `CalendarModelBehavior#newRequestHandler` visibility to protected
* Handling event-objects; fixes #51


## wicket-jquery-ui-plugins
#### RangeDatePicker
* Updated `DateRange#today` (0:00:00 to 23:59:59)
* Triggering on `onRangeChange` event (instead of `onChange`) - **API Break (functional)**
* Dates are now UTC based, JSON is timezone agnostic - **API Break (functional)**


## wicket-kendo-ui
* Added `KendoIcon`
* Added `IChoiceRenderer`
* Added `Notification` & `KendoFeedbackPanel`
* Added `KendoBehaviorFactory#show` & `KendoBehaviorFactory#hide`
* Removed DataTable - please upgrade to 6.x
* Removed Editor - please upgrade to 6.x
* Renamed *com.googlecode.wicket.jquery.ui.kendo* to *com.googlecode.wicket.kendo.ui*
* Renamed `ComboBoxRenderer` to `ChoiceRenderer` - **API BREAK**

#### Button / AjaxButton
* Fixed `ButtonBehavior` (wrong extends)
* New implementation using `kendoButton` method


## (*) Important Note
### #onBeforeRender(JQueryBehavior) and #onConfigure(JQueryBehavior)
`IJQueryWidget` has now 2 new methods: `onBeforeRender(JQueryBehavior)` and `onConfigure(JQueryBehavior)`.  
The impact is significant if you did things like this in a `JQueryBehavior`:

```java
@Override
public JQueryBehavior newWidgetBehavior(String selector)
{
	return new JQueryBehavior(selector, DropDownList.METHOD) {
		
		@Override
		public void onConfigure(Component component)
		{
			super.onConfigure(component);
			
			MyJQueryWidget.this.onConfigure(this); //should now be removed!
		}
	};
}
```

As long as `MyJQueryWidget` implements `IJQueryWidget`, the underlying `JQueryBehavior` will automatically call `#onConfigure(JQueryBehavior)` and `#onBeforeRender(JQueryBehavior)`.  
Therefore, in the code snippet above, the line `MyJQueryWidget.this.onConfigure(this);` should be removed in order to prevent a dual call to `MyJQueryWidget#onConfigure(this)`.  
In addition be sure to call `super.onConfigure(JQueryBehavior)`, in particular if you have overridden the following methods:

#### wicket-jquery-ui

* `AbstractDialog#onConfigure(JQueryBehavior)`
* `AutoCompleteTextField#onConfigure(JQueryBehavior)`
* `Calendar#onConfigure(JQueryBehavior)`

#### wicket-kendo-ui
* `DatePicker#onConfigure(JQueryBehavior)`
* `DropDownList#onConfigure(JQueryBehavior)`

#### wicket-jquery-ui-plugin
* `RangeDatePicker#onConfigure(JQueryBehavior)`
