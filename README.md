# hxtSplitter

A draggable divider between two controls on a card, written as a behaviour
for HyperXTalk. One script-only stack, no compiling, no externals.

## Try it

Open `demo.hyperxtalkscript` in the IDE and choose the browse tool. It
builds a three-pane window from two bars.

`hxtSplitterTest.hyperxtalk` is the same window as a saved stack, with the
behaviour inside it as a substack. Both use the stack name `hxtSplitter`,
so open one or the other in a session, not both.

## Use it

Draw the bar (any control will do; an opaque rectangle graphic is the
usual choice), give it the behaviour and tell it which two controls it
sits between:

```
set the behavior of graphic "Bar" to the long id of stack "hxtSplitter"
set the splitFirst of graphic "Bar" to the long id of group "Sidebar"
set the splitSecond of graphic "Bar" to the long id of field "Content"
```

A tall bar splits left and right, a wide one top and bottom. Dragging it
resizes the control on either side. To follow the window:

```
on resizeStack pWidth, pHeight
   set the splitRect of graphic "Bar" to 0, 0, pWidth, pHeight
end resizeStack
```

The stack `hxtSplitter` has to be in memory, for example as a substack or
by referring to it once by its file path. Use it only as a behaviour: do
not `start using` it.

## Properties

| Property | Meaning |
|---|---|
| `splitFirst` | The control to the left of (or above) the bar |
| `splitSecond` | The control to the right of (or below) the bar |
| `splitOrientation` | `vertical` (an upright bar; the default for a tall control) or `horizontal` |
| `splitPosition` | Size of the first control in pixels. Set a value between 0 and 1 to give a fraction |
| `splitFraction` | The same as a fraction of the room there is (read only) |
| `splitMinFirst`, `splitMinSecond` | Smallest size of each control (default 40) |
| `splitGap` | Space between the bar and each control (default 0) |
| `splitGapFirst`, `splitGapSecond` | The same for one side alone. `splitGap` reads as `first,second` when they differ |
| `splitRect` | The rectangle the two controls and the bar fill. Setting it lays all three out |
| `splitKeep` | What stays the same when the `splitRect` changes: `first` (default), `second` or `fraction` |
| `splitShrink` | What happens to the second control when the bar moves towards it: `resize` (default) makes it smaller; `displace` keeps its size and pushes it along, past the edge of the `splitRect`. The first control is always resized; its outer edge never moves |
| `splitCollapsible` | `first`, `second` or `none` (default): the side a double-click hides and shows |
| `splitCollapsed` | `true` while that side is hidden |
| `splitCursor` | Cursor shown over the bar (empty for the bar's own resize cursor) |
| `splitVisible` | Shows or hides the bar and both controls |

## Messages

Both are sent to the bar, so they can be handled in the bar's own script
or anywhere above it.

| Message | Sent |
|---|---|
| `splitterResized pPosition` | After the bar or its controls have been laid out again, whatever the cause |
| `splitterMoved pPosition` | When the user lets go after a drag, or double-clicks to hide or show a side. The place to save the position |

## More than two panes

Either control can be another bar. The inner bar then stands for
everything it splits:

```
set the splitFirst of graphic "Bar" to the long id of field "Sidebar"
set the splitSecond of graphic "Bar" to the long id of graphic "InnerBar"
```

## Things to know

- The properties are handled by `getProp` and `setProp`, so they do
  nothing while messages are locked.
- The bar remembers its two controls by id. A control pasted into another
  stack gets a new id and has to be set again.
- Each of the two controls is sent `resizeControl` after the bar has
  resized it, as if the user had resized it.
- A group used as a pane has its `lockLoc` set to true, so that it keeps
  the size it is given. What is inside it is not moved: lay that out in
  the group's own `resizeControl` handler, from `the rect of me`.
- State is kept in the bar's custom property set `hxtSplitter` and is
  saved with the stack.

## Tests

```
server-community tests/run-tests.lc
```

runs the property, resize, drag, collapse and nesting checks with the
HyperXTalk server engine.

## Licence

MIT. See `LICENSE`.
