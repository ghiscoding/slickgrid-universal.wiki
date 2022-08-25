Great news we are no longer requiring [jQueryUI](https://jqueryui.com/) in SlickGrid and replaced it with [SortableJS](https://sortablejs.github.io/Sortable/), you can still use jQueryUI if you want but it is now totally optional

### Why replacing jQueryUI with SortableJS?
In short, we required jQueryUI even for a basic Slick Grid but the fact is that the only thing we needed was [jQueryUI - Sortable](https://jqueryui.com/sortable/) for column reordering and jQueryUI at 250Kb (min.zip) it's a rather large download to simply reorder column (you might say, wait a minute we also use jQueryUI Date Picker, Slider, Autocomplete & Draggable... well yes but only when you choose to add Editor, so at the end why download the entire jQueryUI only to get Sortable? 

##### Summary
- jQueryUI is old, barely supported and rather large 
   - there are newer, smaller and better libs. like SortableJS, that supports Touch (mobile device)
   - jQueryUI is rather large at 250Kb (min.zip) while SortableJS is 44Kb (min.zip)

### What about jQuery?
So now you might think, great jQueryUI is no longer required then when will jQuery be dropped? Well... that's a whole different story, it would take a considerable amount of work to rewrite everything as pure JavaScript. Obviously the first step was to remove jQueryUI, which we just did, and the next step would be to rewrite all jQuery code into pure JS implementation but that is an even greater work. If you want to get involved that would be awesome, if not then we're not sure if we'll ever tackle this and jQuery at 88Kb (min.zip) is still an improvement over jQuery + jQueryUI at 338Kb