### Major Change
Great news we are no longer requiring [jQueryUI](https://jqueryui.com/) in SlickGrid and replaced it with [SortableJS](https://sortablejs.github.io/Sortable/). Note that you can still use jQueryUI if you want but it is now totally optional, however SortableJS is now a new required dependency.

### Why replace [jQueryUI](https://jqueryui.com/) with [SortableJS](https://sortablejs.github.io/Sortable/)?
Prior to this new version, we required jQueryUI be installed even for basic SlickGrid but the fact is that, the only thing we really needed from it was [jQueryUI - Sortable](https://jqueryui.com/sortable/) for column reordering and the fact that we required to download jQueryUI at 250Kb + 31Kb (JS+CSS, `min.[js|css]`) just to get column reordering is a rather large request... You might say, wait a minute we also use jQueryUI Date Picker, Slider, Autocomplete & Draggable... well that could be true **but only** when you chose to add `Slick.Editors`, so at the end we ended up downloading the entire jQueryUI just to get its Sortable feature! Yeah not great, hence why we decided on replacing and removing jQueryUI. Please note that you can still use jQueryUI, it just won't be required anymore by default (however SortableJS is the new default).

#### jQueryUI - Cons
- jQueryUI is 
  - old, barely supported and rather large 
  - it doesn't support Touch very well (mobile devices)
  - it is rather large at 250Kb (.js) + 31Kb (.css)
#### SortableJS - Pros
- SortableJS is 
  - much smaller at 44Kb (`min.js`)
  - touch friendly (mobile)
  - much smoother UX and better performance
  - written in pure JS without any dependencies

#### Library Changes & Alternatives

When creating basic grids, the drop in size is huge since we no longer require the lib `jquery.event.drop-2.3.0` to be loaded (which was only used for column resize), instead we replaced it with our own `Slick.Resizeable` a tiny 100x lines of code included in `slick.core.js` which also works with touch, this allowed us to drop another 10Kb when creating a basic grid. However please note that `jquery.event.drop-2.3.0` is still required when using Cell/Row Selections.

##### Basic Grid
Creating basic grids is where we get the biggest file size difference as you can see below (section on the right)
| before | size | after | size |
|-------|-------|-------|-------|
| jQueryUI | 250+31Kb | SortableJS | 44Kb |
| jquery.event.drop-2.3.0 | 10Kb | optional | 0Kb |
| Total | **291Kb** | | **44Kb** |

##### Grid with Editors

When creating grids with Editors, we provide suggestions of alternative 3rd party libs (all written in pure JS) which you can use to replace some of jQueryUI features (like Editors), note that these are just suggestions and you can choose anything else. The sizes shown below are all minified versions (`min.[js|css]`)

| before | size | after | size |
|-------|-------|-------|-------|
| jQueryUI | 250+31Kb | SortableJS | 44Kb |
| jquery.event.drop-2.3.0 | 10Kb | optional | 0Kb |
|  .. UI Date Picker | | [Flatpickr](https://flatpickr.js.org/) | 49Kb+15Kb (js+css) |
|  .. UI Slider | | PureJS | < 10 lines of code |
| .. UI Autocomplete | | [Kraaden Autocomplete](https://github.com/kraaden/autocomplete) | 5Kb+1Kb (js+css) |
| Total | **291Kb** | | **114Kb** |

If we calculate the total of all alternative file sizes, we get to a total size of 114Kb which is still a lot smaller than jQueryUI at 281Kb and all these libs do work a lot better with touch devices which is a bonus. For a demo of all these alternatives, take a look at [Slickgrid-Universal](https://github.com/ghiscoding/slickgrid-universal) which uses them all.

### What about jQuery?
So now you might think, great jQueryUI is no longer required then when will jQuery be dropped? Well... that's a whole different story, it would take a considerable amount of work to rewrite everything in pure JavaScript. Obviously the first step was to remove jQueryUI, which we just did, and the next step would be to rewrite all jQuery code in pure JS but that is an even greater task especially for an Open Source project. If you want to get involved that would be awesome, and even if we don't tackle this, we still think keeping jQuery at 88Kb is still an improvement over the combo of jQuery + jQueryUI at 338Kb and even with all proposed alternatives it would be a total of 202Kb which is again much smaller than 338Kb.

--- 

## Migration

#### Replace CSS Styling - simple unicode icons instead of jQueryUI icons
```diff
- <link rel="stylesheet" href="../css/smoothness/jquery-ui.css" type="text/css"/>

<!-- optional unicode icons -->
+ <link rel="stylesheet" href="examples-unicode-icons.css" type="text/css"/>
...
```

#### Replace Scripts
```diff
- <script src="../lib/jquery-ui.min.js"></script>
- <script src="../lib/jquery.event.drag-2.3.0.js"></script>
+ <script src="https://cdn.jsdelivr.net/npm/sortablejs/Sortable.min.js"></script>
```

#### Convert jQueryUI Slider to pureJS
```diff
- <div style="width:100px;display:inline-block;" id="pcSlider"></div>
+ <input style="width:100px;display:inline-block;" id="pcSlider" type="range" min="1" max="100" value="1">

- $("#pcSlider,#pcSlider2").slider({
-    "range": "min",
-    "slide": function (event, ui) {
+ var slider = document.getElementById("pcSlider");
+ var sliderCallback = function() {
      // ...
-      if (percentCompleteThreshold != ui.value) {
-        percentCompleteThreshold = ui.value;
+      if (percentCompleteThreshold != this.value) {
+        percentCompleteThreshold = this.value;
      }
    }
  });
```

#### Alternative lib Editors (ie, [Flatpickr](https://flatpickr.js.org/examples/))
```diff
<head>
- <link rel="stylesheet" href="../css/smoothness/jquery-ui.css" type="text/css"/>
+ <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/flatpickr/dist/flatpickr.min.css">
</head>
- <script src="../lib/jquery-ui.min.js"></script>
- <script src="../lib/jquery.event.drag-2.3.0.js"></script>
+ <script src="https://cdn.jsdelivr.net/npm/flatpickr"></script>
+ <script src="https://cdn.jsdelivr.net/npm/sortablejs/Sortable.min.js"></script>
<script>
var columns = [
-  {id: "start", name: "Start", field: "start", minWidth: 60, editor: Slick.Editors.Date, sortable: true},
+  {id: "start", name: "Start", field: "start", minWidth: 60, editor: Slick.Editors.Flatpickr, sortable: true},
]
</script>
```