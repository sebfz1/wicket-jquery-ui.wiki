**list of changes since 6.18.0**

## libraries version

* Wicket 6.18.0 (upgrade)
* jQuery UI 1.11.2
* Kendo UI 2014.3.1119 (upgrade)

## general

* Upgraded JUnit to 4.12 (thanks to Martin!)
* Upgraded Jetty to 8.1.16 (thanks to Martin!)

## wicket-jquery-ui-core

* Fixed FormSubmittingPanel: ConfirmButton was always sending its hidden field.

## wicket-jquery-ui

* Added Local Date/Time Pickers; #138

## wicket-jquery-ui-calendar

* Upgraded fullcalendar to v2; #138 (thanks to Maxim!) - **API BREAK**

## wicket-kendo-ui

* Added TabbedPanel
* Added AccordionPanel
* Added AjaxIndicatingButtonBehavior
* Added IndicatingButton & IndicatingAjaxButton
* Added AjaxLink & BookmarkablePageLink
* Added ConfirmButton & ConfirmAjaxButton
* Added Window, MessageWindow, WindowButton & WindowButtons.
* Accordion: added ExpandBehavior & CollapseBehavior
* Updated SchedulerBehavior & SchedulerDataSource; fixes #116
* Replaced #isEnabled by #isEnabledInHierarchy where appropriate

## wicket-jquery-ui-plugins

* WysywigEditor gets disabled of form disable; #128 (thanks to Maxim!)
* WysywigEditor: updated editor.js with most recent version from Github; #128 (thanks to Maxim!)
* WysywigEditor: hyperlink seems to work as expected, styles are fixed; fixes #151 (thanks to Maxim!)
