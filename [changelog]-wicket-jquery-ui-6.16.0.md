**list of changes since 6.15.0**

## libraries version
* Upgraded to Wicket 6.16.0
* Upgraded to jQuery UI 1.11.0

## general
* Updated poms to support OSGI; #104 (experimental)

## wicket-jquery-ui
* Added `AbstractDialog#isEscapeCloseEventEnabled()`; fixes #105
* `Menu`: there is a display issue in sub-menu items, depending on the theme used (http://bugs.jqueryui.com/ticket/10162)
* `MenuBehavior`: no need <a/> tags in menu-items anymore
* `AutoCompleteTextField`: no need <a/> tags to be returned by `IJQueryTemplate#getText()`

## wicket-kendo-ui
* `Menu`: updated ctor's argument with `List<? extends IMenuItem>`
* `UrlMenuItem`: updated ctor's argument `url` as `CharSequence`
