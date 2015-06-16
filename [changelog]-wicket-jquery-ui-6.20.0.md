**list of changes since 6.19.0**

## Libraries

* Wicket `6.20.0` (upgrade)
* jQuery UI `1.11.4` (upgrade)
* Kendo UI `2015.1.318` (upgrade)

## General
* New artifact: `wicket-kendo-ui-culture`, including all culture files; #155
* Widget behaviors: made all `METHOD` constants public
* Renamed all `#newOnXxxBehavior` to `#newOnXxxAjaxBehavior(IJQueryAjaxAware)` **API BREAK**

## wicket-jquery-ui-core
* Added `JQueryGenericPanel`
* Added `JQueryBehavior#detach(AjaxRequestTarget)`; #172
* Added `JQueryBehavior#remove(AjaxRequestTarget)`; #172
* Renamed `JQueryAjaxChangeBehavior` to `OnChangeAjaxBehavior` - **API BREAK**
* Removed `Options#escapeQuotes` (deprecated), use `JSONObject#quote(String)` instead
* `JQueryAjaxBehavior`: fixed comparison to `Duration.NONE` (deserialization issue)

## wicket-jquery-ui

* Added `Initializer`
* Added `JQueryDestroyListener` 
* Added `JQueryUIBehavior#widget()`
* Added `JQueryUIBehavior#destroy()`, automatically called by `JQueryDestroyListener`

##### Accordion
* Added `AccordionPanel#refresh()`; fixes #112

##### Button
* Moved `button.Button.ButtonBehavior` to `button.ButtonBehavior` - **API BREAK**

##### Dialog
* `AbstractDialog`: LBL_XXX are now `IModel` - **API BREAK**
* `AbstractDialog`: Marked LBL_XXX public
* `AbstractDialog#findButton()` now finds button's name, not label/text - **API BREAK** 
* `AbstractDialog`: added default button name consts
* Added `InputDialog#newLabel()` 
* Added `MessageDialog#newLabel()`
* Added `MessageFormDialog#newLabel()`
* Updated `InputDialog#form` with `#wantSubmitOnParentFormSubmit` to `false`
* Deprecated `InputDialog#getLabel()`, useless
* Deprecated `InputDialog#setLabel()`, useless
* `DialogButton`: all ctors now takes a first argument: 'name' - **API BREAK**

**SILENT API BREAK - please update by adding `name` or use `Model`:**  
_Both constructors below have been temporary marked as deprecated to highlight the change of meaning_  
* Changed `DialogButton(String text, String icon)` to `DialogButton(String name, String text)` 
* Changed `DialogButton(String text, String icon, boolean enabled)` to `DialogButton(String name, String text, boolean enabled)`

##### Link
* Added `AjaxFallbackLink`; #140
* Added `AjaxLink`; #140
* Added `AjaxSubmitLink`; #140
* Added `BookmarkablePageLink`; #140
* Added `DownloadLink`; #140
* Added `ExternalLink`; #140
* Added `Link`; #140
* Added `ResourceLink`; #140
* Added `StatelessLink`; #140
* Added `SubmitLink`; #140
* Added `SplitButton`; #130
* Added `AjaxSplitButton`; #130

##### Sortable
* `Sortable`: renamed 'hash' to 'id'; #168
* `SortableBehavior`: component contributes to its Ajax listeners only if it is enabled

##### TabbedPanel
* Added `TabListModel`
* Added `TabbedPanel#refresh()`
* Added `TabbedPanel#getLastTabIndex()`

## wicket-kendo-ui

* Added `ContextMenu`
* Added `Draggable`
* Added `Droppable`
* Added `TooltipBehavior`; #140
* Added `Initializer`; #172
* Added `KendoDestroyListener`; #172
* Added `KendoUIBehavior#destroy()`, automatically called by `KendoDestroyListener`
* Merged `datetime.OnChangeBehavior` to `OnChangeAjaxBehavior` - **API BREAK**
* Renamed `JQueryAjaxChangeBehavior` to `OnChangeAjaxBehavior` - **API BREAK**

##### Accordion
* `AccordionPanel`: added missing ctor
* Renamed `AccordionPanel#setActiveTab` to `#setTabIndex` - **API BREAK** 

##### Button
* Moved `button.Button.ButtonBehavior` to `button.ButtonBehavior` - **API BREAK**

##### Check
* Added `Check`
* Added `Label` (for `Check`)

##### Console
* Inverted args to keep consistency with the rest of the API in `AbstractConsole#log(AjaxRequestTarget, Serializable, boolean)` - **API BREAK**
* Inverted args to keep consistency with the rest of the API in `Console#info(AjaxRequestTarget, Serializable)` - **API BREAK**
* Inverted args to keep consistency with the rest of the API in `Console#error(AjaxRequestTarget, Serializable)` - **API BREAK**
* Inverted args to keep consistency with the rest of the API in `FeedbackConsole#log(AjaxRequestTarget, FeedbackMessage)` - **API BREAK**
* Inverted args to keep consistency with the rest of the API in `FeedbackConsole#log(AjaxRequestTarget, List<FeedbackMessage>)` - **API BREAK**

##### Link
* Added `AjaxFallbackLink`; #140
* Added `AjaxSubmitLink`; #140
* Added `DownloadLink`; #140
* Added `ExternalLink`; #140
* Added `Link`; #140
* Added `ResourceLink`
* Added `StatelessLink`; #140
* Added `SubmitLink`; #140

##### DataTable
* Added `ColumnButton#onClick`

##### DropDownList
* Added `DropDownList#newTemplate`

##### Menu
* Make it possible to use custom renderers (i.e. Wicket components) for menu items
* Added `MenuItemForm`
* Added `MenuItemAjaxButton`

##### NumericTextField
* Use Kendo format so that it renders only integers, no floating points

##### Scheduler
* Added `Scheduler#newTemplate`; #116
* Added `SchedulerEvent#toJSON()`; #116
* Added `SchedulerEvent#isVisible()` flag; #116

##### TabbedPanel
* Added `TabbedPanel#getLastTabIndex`
* Renamed `TabbedPanel#setActiveTab` to `#setTabIndex` - **API BREAK** 

##### Window
* LBL_XXX are now `IModel`, for L10N purpose - **API BREAK**
* Marked LBL_XXX public
* Added `InputWindow#newLabel`
* Added `InputWindow#newTextField`, for allowing validators
* Added `InputWindow#newFeedbackPanel`, having `ContainerFeedbackMessageFilter`
* Added `MessageWindow#newLabel`
* Changed `InputWindow#isRequired` to `true` by default - **SILENT API BREAK**
* `WindowButton` ctors now take a first argument: name - **API BREAK**
* `WindowButton#match()` now check names, not labels (ie LBL_xxx), to better support of L10N - **API BREAK**
* `WindowButton#getTextModel` renamed to `#getModel` (no api break, internal use)
