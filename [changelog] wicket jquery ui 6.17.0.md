**list of changes since 6.16.0**

## libraries version
* Upgraded to Wicket 6.17.0
* Upgraded to jQuery UI 1.11.1
* Upgraded to Kendo UI 2014.2.716


## important note: JQueryAbstractBehavior, JQueryBehavior & JQueryUIBehavior (new) 
jQuery UI backing library has moved from `wicket-jquery-ui-core` to `wicket-jquery-ui`.  
This is a change I wanted to do since a long time for libraries to be properly isolated.  

**This induce a serious - and silent - API Break**
* Users calling `JQueryBehavior` directly  (ie: `this.add(new JQueryBehavior("#tabs", "tabs"));`) should now call `JQueryUIBehavior`
* Users having implemented their own jQuery **UI** behaviors should make sure their behaviors extends `JQueryUIBehavior` instead of `JQueryAbstractBehavior` or `JQueryBehavior`


## important note: XxxLibrarySettings
The way of customizing `ResourceReference(s)` has changed, please read [[howto] change resource references](https://github.com/sebfz1/wicket-jquery-ui/wiki/%5Bhowto%5D-change-resource-references)

* Cleared and deprecated all `IXxxLibrarySettings`; there will be removed in next version. 


## wicket-jquery-ui-core
* Added `RendererUtils`
* Moved `AutoCompleteUtils` methods to `ListUtils` - **API BREAK**
* `AbstractDialog` now extends `GenericPanel`. This lead to #getModel() & #getModelObject() are now final - **API BREAK**
* `Options`: signature changed from `Serializable get(String key)` to `<T extends Serializable> T get(String key)`
* `JQueryBehavior`: signature changed from `Serializable getOption(String key)` to `<T extends Serializable> T getOption(String key)`


## wicket-jquery-ui
* Added `JQueryUIBehavior`. Read important note above 
* Moved `DisplayNoneBehavior` to core - **API BREAK**
* Renamed `ProgressBar#respond` to `#refresh` - **API BREAK**
* `Selectable`: removed implements `ISelectableListener<T>` (for the reason below)
* `Selectable#onSelect`: removed `List<T> items` arg because `items` is the model object - **API break**
* Renamed `AutoCompleteSourceBehavior` to `AutoCompleteChoiceModelBehavior`
* `AutoCompleteTextField#newTemplate`: be sure to not return `null` from `IJQueryTemplate#getTextProperties`


## wicket-jquery-ui-themes
wicket-jquery-ui now supplies all default jQuery UI themes through add-ons.  
To use a default theme, just add the dependency of your choice in your pom.xml, ie:

```xml
<dependency>
	<groupId>com.googlecode.wicket-jquery-ui</groupId>
	<artifactId>wicket-jquery-ui-theme-uilightness</artifactId>
	<version>6.17.0</version>
</dependency>
```

Additionally, you can remove `getMarkupSettings().setStripWicketTags(true);` from `YourApplication#init()` because it is already handled by the theme add-on.


## wicket-kendo-ui
* Added `TextArea`
* Added `TextField`
* Added `ProgressBar`
* Added `SecuredButton` & `SecuredAjaxButton`
* Added `AbstractWindow` & `InputWindow`. (WIP, subject to change)
* Renamed `KendoAbstractBehavior` to `KendoUIBehavior` 
* Updated `Notification`
* Updated `NotificationBehavior#format`, calling `JavaScriptUtils#escapeQuotes`
* Updated `Menu`/`UrlMenuItem` (direct link)
* Updated `KendoIcon`
* `ChoiceRenderer#toJson` has been removed, use `RendererUtils#toJson` instead - **API break**


## wicket-kendo-ui-themes
wicket-kendo-ui now supplies all default Kendo UI themes through add-ons.  
To use a default theme, just add the dependency of your choice in your pom.xml, ie:

```xml
<dependency>
	<groupId>com.googlecode.wicket-jquery-ui</groupId>
	<artifactId>wicket-kendo-ui-theme-default</artifactId>
	<version>6.17.0</version>
</dependency>
```

Additionally, you can remove `getMarkupSettings().setStripWicketTags(true);` from `YourApplication#init()` because it is already handled by the theme add-on.

## wicket-jquery-ui-plugins
* `RangeDatePicker`: replaced implements `IRangeDatePickerListener` by `IValueChangedListener` - **API break**
