**list of changes since 6.17.0**

## libraries version
* Wicket 6.18.0 (upgrade)
* jQuery UI 1.11.2 (upgrade)
* Kendo UI 2014.2.716

## general

* Updated poms; fixes #104
* Updated poms for OSGI support; #127
* Removed deprecated IXxxLibrarySettings

## wicket-jquery-ui-core

* Updated Options.asString(String); (re)fixes #92
* Updated RendererUtils & Options#asString, using JSONObject#quotes; fixes #134
* Options: multiple options / tree hierarchy of Options
* Options: now takes Object instead of Serializable
* Options: added ctor Options(String key, Object... values)

## wicket-jquery-ui

* Added ITextRenderer#match(T, String, boolean); fixes #126
* Added DialogButton#getCallbackScript(ButtonAjaxBehavior)
* AbstractDialog: detaching title #onDetach; fixes #120
* AbstractFormDialog: added IModelComparator returning false; fixes #119
* ComboBox: removed "? extends"
* TabbedPanel: removed "? extends"
* AccordionPanel: removed "? extends"
* RangeSlider: HiddenField, use #getModel instead of #getModelObject; fixes #125
* Restored AutoCompleteTextField#getRenderer()
* Fixed few themes/Initializer

## wicket-jquery-ui-calendar

* Added ICalendarListener#getEventDropPrecondition()
* Added ICalendarListener#getEventResizePrecondition()

## wicket-kendo-ui

* Added NumberTextField
* Added Scheduler (thanks to Patrick!)
* Added SchedulerDataSource
* AutoCompleteTextField: restored #getRenderer()
* Datatable: added IColumn#getTemplate(); fixes #132
* KendoFeedbackPanel: added #escape
* Fixed few themes/Initializer

## wicket-jquery-ui-plugins

* RangeDatePicker: Enhancing timezone
* WysiwygEditor: PrettifyJavaScriptResourceReference extends JQueryPluginResourceReference
* WysiwygEditor: setEscapeModelStrings(false); fixes #121
