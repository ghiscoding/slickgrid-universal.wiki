### Migration to 3.x
Great news we are no longer requiring [jQueryUI](https://jqueryui.com/) in SlickGrid and replaced it with [SortableJS](https://sortablejs.github.io/Sortable/), you can still use jQueryUI if you want but it is now totally optional

### Why replace [jQueryUI](https://jqueryui.com/) with [SortableJS](https://sortablejs.github.io/Sortable/)?
Prior to this new version, we required jQueryUI be installed even for basic SlickGrid but the fact is that the only thing we really needed was [jQueryUI - Sortable](https://jqueryui.com/sortable/) for column reordering and jQueryUI at 250Kb + 31Kb (JS+CSS, `min.js|css`) so you can imagine that it's a rather large download to simply have column reordering. You might say, wait a minute we also use jQueryUI Date Picker, Slider, Autocomplete & Draggable... that is true **but only** when you choose to add `Slick.Editors`, so at the end we ended up downloading the entire jQueryUI only to get its Sortable feature!?! Yeah not great hence we worked on removing jQueryUI.

#### jQueryUI - Cons
- jQueryUI is old, barely supported and rather large 
   - jQueryUI doesn't support Touch very well (mobile devices)
   - jQueryUI is rather large at 250+31Kb (`min.js|css`) while SortableJS is 44Kb
#### SortableJS - Pros
- SortableJS is 
  - much smaller 44Kb (`min.js`)
  - supports Touch (mobile)
  - much smoother UX and better performance

#### Library Changes & Alternatives
Below are alternative 3rd party libs that you can use to replace some of jQueryUI features, those are just suggestions. The sizes shown below are all minified versions (`min.js|css`)

| prior | after |
|-------|-------|
| jQueryUI (250+31Kb) | SortableJS (44Kb) |
| UI Date Picker | [Flatpickr](https://flatpickr.js.org/) (JS+CSS, 49Kb+15Kb) |
| UI Slider | PureJS (less than 10 lines of code) |
| UI Autocomplete | [Kraaden Autocomplete](https://github.com/kraaden/autocomplete) (JS+CSS, 5Kb+1Kb) |

If we calculate all alternatives sizes grouped together, we get to a total size of 114Kb which is still a lot smaller than jQueryUI at 281Kb and all these libs do work better with touch devices. 


### What about jQuery?
So now you might think, great jQueryUI is no longer required then when will jQuery be dropped? Well... that's a whole different story, it would take a considerable amount of work to rewrite everything as pure JavaScript. Obviously the first step was to remove jQueryUI, which we just did, and the next step would be to rewrite all jQuery code into pure JS implementation but that is an even greater work for an Open Source project that is maintained on our free time. If you want to get involved that would be awesome, if not then we're not sure if we'll ever tackle this and jQuery at 88Kb (min.zip) is still an improvement over jQuery + jQueryUI at 338Kb