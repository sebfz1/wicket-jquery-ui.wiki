**This how-to is related to versions <= 6.16.0**  
**For versions >= 6.17.0, please read:**  
<a href="https://github.com/sebfz1/wicket-jquery-ui/wiki/%5Bhowto%5D-change-resource-references">https://github.com/sebfz1/wicket-jquery-ui/wiki/[howto]-change-resource-references</a> 

#### Customize Kendo UI Resource References

```java
public class MyApplication extends WebApplication
{
	public void init()
	{
		super.init();

		this.getMarkupSettings().setStripWicketTags(true);
		this.setJavaScriptLibrarySettings(new MyJQueryLibrarySettings());
	}

	static class MyJQueryLibrarySettings extends JQueryLibrarySettings implements IKendoUILibrarySettings
	{
		private static ResourceReference THEME_CSS_RR = new CssResourceReference(/* ...*/);
		private static ResourceReference COMMON_CSS_RR = new CssResourceReference(/* ... */);
		private static ResourceReference JAVASCRIPT_RR = new JavaScriptResourceReference(/* ... */);

		public ResourceReference getKendoUICommonStyleSheetReference()
		{
			return COMMON_CSS_RR; //may be null; will use the one declared in the markup
		}

		public ResourceReference getKendoUIThemeStyleSheetReference()
		{
			return THEME_CSS_RR; //may be null; will use the one declared in the markup
		}

		public ResourceReference getKendoUIJavaScriptReference()
		{
			return JAVASCRIPT_RR; //may be null; will use the embedded one
		}
	}
}
```

#### Customize FullCalendar Resource References

```java
public class MyApplication extends WebApplication
{
	@Override
	public void init()
	{
		super.init();

		this.getMarkupSettings().setStripWicketTags(true);
		this.setJavaScriptLibrarySettings(new MyJQueryLibrarySettings());
	}

	static class MyJQueryLibrarySettings extends JQueryLibrarySettings implements ICalendarLibrarySettings
	{
		private static ResourceReference STYLESHEET_RR = new CssResourceReference(/* ... */);
		private static ResourceReference JAVASCRIPT_RR = new JavaScriptResourceReference(/* ... */);

		@Override
		public ResourceReference getCalendarStyleSheetReference()
		{
			return STYLESHEET_RR;
		}

		@Override
		public ResourceReference getCalendarJavaScriptReference()
		{
			return JAVASCRIPT_RR;
		}

		@Override
		public ResourceReference getGCalJavaScriptReference()
		{
			return null; //loads default (embedded) gcal.js
		}
	}
}
```

