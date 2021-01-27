The idea behind this fork is to add functionality to aurelia-table as I need it.

The API methods currently are: 
- revealItem
- selectAll
- deselectAll
- addFilterCallback

revealItem behaves the same as the vanilla au-table.

selectAll and deselectAll simply selects or deselect all items in the table.

addFilterCallback takes a parameterless method to call if a filter value is changed. This works for all filters, including custom filters. In future, this can be expanded to call the method with the filtername and value change if needed.