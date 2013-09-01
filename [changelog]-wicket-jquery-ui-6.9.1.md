`IJQueryWidget` has now 2 new methods: `onBeforeRender(JQueryBehavior)` and `onConfigure(JQueryBehavior)`.  
The impact is significant if you did things like this in a `JQueryBehavior`:

```java
@Override
public JQueryBehavior newWidgetBehavior(String selector)
{
	return new JQueryBehavior(selector, DropDownList.METHOD) {
		
		@Override
		public void onConfigure(Component component)
		{
			super.onConfigure(component);
			
			MyJQueryWidget.this.onConfigure(this); //should now be removed!
		}
	};
}
```
As long as the `MyJQueryWidget` implements `IJQueryWidget`, the `JQueryBehavior` will automatically call `#onConfigure(JQueryBehavior)` (and `#onBeforeRender(JQueryBehavior)`).  

Therefore, in the code snippet above, the line `MyJQueryWidget.this.onConfigure(this);` should be removed in order to prevent a dual call to `MyJQueryWidget#onConfigure(this)`.

In addition be sure to call `super.onConfigure(JQueryBehavior)`, in particular if you have overridden the following methods:

### wicket-jquery-ui

* `AbstractDialog#onConfigure(JQueryBehavior)`
* `AutoCompleteTextField#onConfigure(JQueryBehavior)`
* `Calendar#onConfigure(JQueryBehavior)`

### wicket-kendo-ui
* `DatePicker#onConfigure(JQueryBehavior)`
* `DropDownList#onConfigure(JQueryBehavior)`

### wicket-jquery-ui-plugin
* `RangeDatePicker#onConfigure(JQueryBehavior)`
