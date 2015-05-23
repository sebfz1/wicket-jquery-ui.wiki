**list of changes since 6.19.0**

## libraries

* Wicket 6.20.0 (upgrade)
* jQuery UI v1.11.4 (upgrade)
* Kendo UI 2015.1.318 (upgrade)

## global
* New artifact: `wicket-kendo-ui-culture`, including all culture files
* Widget behaviors: Make all `METHOD` constants public
* Renamed all `#newOnXxxBehavior` to `#newOnXxxAjaxBehavior(IJQueryAjaxAware)` - **API BREAK** 

## wicket-jquery-ui-core
* Added JQueryGenericPanel
* JQueryAjaxBehavior: fixed comparison to `Duration.NONE` (deserialization issue)
* Options: removed deprecated `#escapeQuotes`, use `JSONObject#quote(String)` instead

## wicket-jquery-ui
* Added TabListModel
* Added AjaxFallbackLink, AjaxLink, AjaxSubmitLink, BookmarkablePageLink, DownloadLink, ExternalLink, Link, ResourceLink, StatelessLink, SubmitLink; #140
* Renamed JQueryAjaxChangeBehavior to OnChangeAjaxBehavior - **API BREAK**
* Renamed SplitAjaxButton to AjaxSplitButton (because it extends AbstractSplitButton); #130; #156 - **API BREAK**
* AccordionPanel: added `#refresh`; fixes #112
* ButtonBehavior: moved from `button.Button` to `button` package - **API BREAK**
* InputDialog: added `#newLabel` 
* InputDialog: updated #form with `#wantSubmitOnParentFormSubmit` to false
* InputDialog: deprecated `#getLabel` & `#setLabel`. Useless
* Sortable: renamed 'hash' to 'id' and add javadocs; #168
* SortableBehavior: component contributes to its Ajax listeners only if it is enabled
* TabbedPanel: added `#refresh`

## wicket-kendo-ui
* Added Draggable & Droppable
* Added Check (and Label for Check)
* Added TooltipBehavior
* Added AjaxFallbackLink, AjaxSubmitLink, DownloadLink, ExternalLink, Link, ResourceLink, StatelessLink, SubmitLink; #140
* Merged datetime.OnChangeBehavior to OnChangeAjaxBehavior - **API BREAK**
* Renamed JQueryAjaxChangeBehavior to OnChangeAjaxBehavior - **API BREAK**
* AbstractConsole: inverted args to keep consistency with the rest of the API in `#log(AjaxRequestTarget, Serializable, boolean)` - **API BREAK**
* AccordionPanel: added missing ctor
* ButtonBehavior: moved from `button.Button` to `button` package - **API BREAK**
* Console: inverted args to keep consistency with the rest of the API in `#info(AjaxRequestTarget, Serializable)` - **API BREAK**
* Console: inverted args to keep consistency with the rest of the API in `#error(AjaxRequestTarget, Serializable)` - **API BREAK**
* FeedbackConsole: inverted args to keep consistency with the rest of the API in `#log(AjaxRequestTarget, FeedbackMessage)` - **API BREAK**
* FeedbackConsole: inverted args to keep consistency with the rest of the API in `#log(AjaxRequestTarget, List<FeedbackMessage>)` - **API BREAK**
* ColumnButton: added `#onClick`
* DropDownList: added `#newTemplate`
* InputButton: changed `#isRequired` to `true` by default because it makes more sense - **SILENT API BREAK**
* InputWindow: added `#newTextField`, for allowing validators
* InputWindow & MessageWindow: added `#newLabel`
* Menu: added MenuItemForm & MenuItemAjaxButton
* Menu: make it possible to use custom renderers (i.e. Wicket components) for menu items
* Scheduler: added `#newTemplate`; #116
* SchedulerEvent: added `#toJSON()`; #116
* SchedulerEvent: added visible flag; #116
* WindowButton: ctors now take a first argument: name - **API BREAK**
* WindowButton: LBL_XXX are now `IModel`, for L10N purpose - **API BREAK**
* WindowButton: `#match()` now check names, not labels (ie LBL_xxx), to better support of L10N - **API BREAK**

