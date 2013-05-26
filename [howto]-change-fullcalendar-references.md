# How-To: Change FullCalendar Resource References

```java
public class SampleApplication extends WebApplication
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
		private static ResourceReference STYLESHEET_RR = new CssResourceReference(/* TODO: to be completed */);
		private static ResourceReference JAVASCRIPT_RR = new JavaScriptResourceReference(/* TODO: to be completed */);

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
