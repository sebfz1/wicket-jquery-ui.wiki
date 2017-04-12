# Kendo UI: hierarchical DataTable

### MyDataTable.java

```java
@Override
public void renderHead(IHeaderResponse response)
{
	super.renderHead(response);

	response.render(new JavaScriptPackageHeaderItem(MyDataTable.class, Collections.singletonMap("baseUrl", RequestCycle.get().getRequest().getContextPath()))); // looks for MyDataTable.js
}

@Override
public void onConfigure(JQueryBehavior behavior)
{
	super.onConfigure(behavior);

	behavior.setOption("detailInit", "MyDataTable_detailInit");
}
```
  
### MyDataTable.js  

```javascript
function MyDataTable_detailInit(e) {
	
    var baseUrl = "${baseUrl}";
    var restUrl = baseUrl + "/rest/mymethod/" + e.data.key + "/mycollection";
    var table = "<table><thead><tr><th>mycol1</th><th>mycol2</th></thead></table>";
    var tbody = "<tbody/>";

    var $table = $(table).appendTo(e.detailCell);
    var $tbody = $(tbody).appendTo($table);

    $tbody.kendoListView({
        dataSource: {
            transport: {
                read: { url: restUrl, dataType: "json" }
            }
        },
        pageSize: 10,
        template: "<tr><td>#: myprop1 #</td><td>#: myprop2 #</td></tr>"
    });
}
```