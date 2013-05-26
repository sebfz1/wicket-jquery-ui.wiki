### Libraries version
* Updraged to Wicket 6.8.0
* Updraged to jQuery UI 1.10.3
* Updraged to Kendo UI web 2013.1.319

### wicket-jquery-ui
* Added `JQueryFencedFeedbackPanel`
* Added `AccordionPanel#newTitleLabel()`
* Added `TabbedPanel#newTitleLabel()`
* Removed `Accordion` & `Tabs` components (was deprecated in 6.7.0)

### wicket-jquery-ui-calendar
* Added `ICalendarLibrarySettings`, to allow custom resource references

### wicket-jquery-ui-plugins
* Added `EmoticonsBehavior` (from http://os.alfajango.com/css-emoticons/)

### wicket-kendo-ui
* Added `IKendoUILibrarySettings`, to allow custom resource references
* `DatePicker` & `TimePicker`: it is not needed anymore to suppy the `'format'` option when supplying either the java pattern or the `Locale` to `DatePicker` constructor or `TimePicker` constructor. Therefore, it will not be taken into account.
