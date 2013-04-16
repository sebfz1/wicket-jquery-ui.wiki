This release has an important refactoring and should therefore be upgraded with caution!  
See issue [#17](https://github.com/sebfz1/wicket-jquery-ui/issues/17) for details about the refactoring.  
  
A single component/behavior/listener sample code file can found here:  
https://github.com/sebfz1/wicket-jquery-ui/blob/master/wicket-jquery-ui-samples/src/test/java/MyJQueryLabel.java

## Backing libraries version
* Wicket 6.7.0 (*)
* jQuery UI 1.10.2

(*) The current snapshot release is built upon `wicket-6.6.0` because the release of `wicket-6.7.0` has been postponed...

# Maven Artifacts/Versions changes
## New version numbering
Too avoid confusions, wicket-jquery-ui versions are now in sync with wicket versions:
* `wicket-jquery-ui-6.7.0` is built on top of `wicket-6.7.0`
* `wicket-jquery-ui-1.5.10` is built on top of `wicket-1.5.10`

## New artifact names
In the same way, artifact names has changed:
* `jquery-ui-core` becomes `wicket-jquery-ui`
* `jquery-ui-kendo` becomes `wicket-kendo-ui`
* `jquery-ui-calendar` becomes `wicket-jquery-ui-calendar`
* `jquery-ui-plugins` becomes `wicket-jquery-ui-plugins`

All artifacts now depends on a `wicket-jquery-ui-core`

# Changes
As listeners are now in use (which are interfaces), event methods (eg: `#onValueChanged`) has changed their visibility from `protected` to `public`.

## wicket-jquery-ui-core
* There is a new `com.googlecode.wicket.jquery.core` package, you may reorganize your imports.
* `JQueryBehavior#onConfigure(JQueryBehavior)` has been removed, because too confusing with `#onConfigure(Component)`
* `onSelectionChanged(AjaxRequestTarget, Form<?>)` becomes `onSelectionChanged(AjaxRequestTarget)`
* `onValueChanged(AjaxRequestTarget, Form<?>)` becomes `onValueChanged(AjaxRequestTarget)`

## wicket-jquery-ui
* _new icon:_ `JQueryIcon.BLANK`
* _new ctor:_ `DialogButton(String text, String icon)`
* _new feature:_ `ComboBox`, the (inner) list width can be set by overriding `#getListWidth()`
* _new feature:_ `DropDownList`, the (inner) list width can be set by overriding `#getListWidth()`
* `SecuredButton` & `SecuredAjaxButton` icon can now be customized, by overriding `#getIcon()`
* `TabbedPanel#getTabs()` becomes `#getModelObject()`
* `Droppable#onDrop(AjaxRequestTarget, Draggable<?>)` becomes `#onDrop(AjaxRequestTarget, Component)`
* `AbstractMenuItem#getIconClass()` becomes `#getIcon()`
* `AbstractMenuItem#setIconClass(String)` becomes `#setIcon(String)`
* Dialogs: The title can now be supplied as a model (issue #23)
* Dialogs: `#onClick(DialogEvent)` becomes `#onClick(AjaxRequestTarget, DialogButton)`
* `Accordion` is now deprecated, use either `new JQueryBehavior("#myAccordion", "accordion")`, `AccordionBehavior` or `AccordionPanel`
* `Tabs` is now deprecated, use either `new JQueryBehavior("#myTabs", "tabs")`, `TabsBehavior` or `TabbedPanel`
* `JQueryEffectContainer#onComplete(AjaxRequestTarget)` becomes `#onEffectComplete(AjaxRequestTarget)`

## wicket-jquery-ui-calendar
The current view can now be retrieved through `#onDayClick`, `#onSelect` and `#onEventClick` (issue #29)
* `#onSelect(AjaxRequestTarget, Date, Date, boolean)` becomes `#onSelect(AjaxRequestTarget, CalendarView, Date, Date, boolean)`
* `#onDayClick(AjaxRequestTarget, Date)` becomes `#onDayClick(AjaxRequestTarget, CalendarView, Date)`
* `#onEventClick(AjaxRequestTarget, int)` becomes `#onEventClick(AjaxRequestTarget, CalendarView, int)`

## wicket-jquery-ui-plugins
* `RangeDatePicker#onValueChanged(AjaxRequestTarget)` becomes `#onValueChanged(AjaxRequestTarget, DateRange)`
