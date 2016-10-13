Ignores items occurring after given filter returns true.

### Syntax

    collection.until(filterFunction, bIncludeStopEntry)

### Parameters
<table>
<tr><td width=200>filterFunction: Function</td><td>function (item) {} that when returns a truthy value will stop the rest of the iteration</td></tr>
<tr><td>bIncludeStopEntry: Boolean</td><td><i>(Optional)</i> If true, the collection will include the stop entry on which the filter function returns true</td></tr>
</table>

### Remarks

Works similary to [limit()](Collection.limit()) but rather than specifying a number, you specify a filter function to execute on each item and when it returns true, the iteration will stop.

### Return Value

This Collection instance (**this**)
