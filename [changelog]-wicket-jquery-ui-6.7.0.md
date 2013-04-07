*This release has an important refactoring and should therefore be upgraded with caution!*

## Backing libraries version
* Wicket 6.7.0 (*)
* jQuery UI 1.10.2

_*Note:_ The Snapshot Release is currently built upon `wicket-6.6.0` because the release of `wicket-6.7.0` has been postponed...

# Maven Artifacts/Versions changes
## New version numbering
Too avoid confusions, wicket-jquery-ui versions are now in sync with wicket versions:
* wicket-jquery-ui-6.7.0 is build on top of wicket-6.7.0
* wicket-jquery-ui-1.5.10 has not been migrated yet

## New artifact names
In the same way, artifact names has changed:
* `jquery-ui-core` becomes `wicket-jquery-ui`
* `jquery-ui-kendo` becomes `wicket-kendo-ui`
* `jquery-ui-calendar` becomes `wicket-jquery-ui-calendar`
* `jquery-ui-plugins` becomes `wicket-jquery-ui-plugins`

All artifacts now depends on `wicket-jquery-ui-core`

# Changes
## wicket-jquery-ui-core
* There is a new `com.googlecode.wicket.jquery.core` package, you may have to reorganize your imports.
* `JQueryBehavior#onConfigure(JQueryBehavior)` has been removed, because too confusing with `#onConfigure(Component)`
* `onSelectionChanged(AjaxRequestTarget, Form<?>)` becomes `onSelectionChanged(AjaxRequestTarget)`
* `onValueChanged(AjaxRequestTarget, Form<?>)` becomes `onValueChanged(AjaxRequestTarget)`

## wicket-jquery-ui
* _new icon:_ `JQueryIcon.BLANK`
* _new ctor:_ `DialogButton(String text, String icon)`
* _new feature:_ `ComboBox`, the (inner) list width can be set by overriding `#getListWidth()`
* _new feature:_ `DropDownList`, the (inner) list width can be set by overriding `#getListWidth()`
* `SecuredButton` & `SecuredAjaxButton` icon can now be customized, using `#getIcon()`
* `TabbedPanel#getTabs()` becomes `#getModelObject()`
* `Droppable#onDrop(AjaxRequestTarget, Draggable<?>)` becomes `#onDrop(AjaxRequestTarget, Component)`
* `AbstractMenuItem#getIconClass()` becomes `#getIcon()`
* `AbstractMenuItem#setIconClass(String)` becomes `#setIcon(String)`
* Dialogs: `#onClick(DialogEvent)` becomes `#onClick(AjaxRequestTarget, DialogButton)`
* `Accordion` is now deprecated, use either `new JQueryBehavior("#myAccordion", "accordion")`, `AccordionBehavior` or `AccordionPanel`
* `Tabs` is now deprecated, use either `new JQueryBehavior("#myTabs", "tabs")`, `TabsBehavior` or `TabbedPanel`
* `JQueryEffectContainer#onComplete(AjaxRequestTarget)` becomes `#onEffectComplete(AjaxRequestTarget)`

## wicket-jquery-ui-calendar
* `#onSelect(AjaxRequestTarget, Date, Date, boolean)` becomes `#onSelect(AjaxRequestTarget, CalendarView, Date, Date, boolean)`
* `#onDayClick(AjaxRequestTarget, Date)` becomes `#onDayClick(AjaxRequestTarget, CalendarView, Date)`
* `#onEventClick(AjaxRequestTarget, int)` becomes `#onEventClick(AjaxRequestTarget, CalendarView, int)`

## wicket-jquery-ui-plugins
* `RangeDatePicker#onValueChanged(AjaxRequestTarget)` becomes `#onValueChanged(AjaxRequestTarget, DateRange)`

# Fixes
To be completed...