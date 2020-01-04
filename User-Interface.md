# Libraries: User Interface
## OCDraw (Low-end managed graphics)
OCDraw allows buffered operations to wait for an event for being drawn to screen.

**/!\ It isn't double-buffering!**

It caches all the operations of a context into an internal buffer, the operations can be done (flushed) by calling drawContext(ctx). The operations are flushed in the same order they are queued.

Methods:
- `closeContext(ctx)` - Close the context
- `drawContext(ctx, keep)`  - Flush the context operations, if keep, then the draw will be cached for later use. If already cached, then it will be copied to where target. If there were changes using canvas, then the cache will be changed to reflect it. The program shouldn’t take in account caching method. And caching might fail if not enough space.
- `newContext({x, y, width, height})` - Creates a new context, both x, y, width and height are optional. They are used to add bounds to context (a sort of clipping)
- `canvas(ctx)` - Create a canvas for the context, used to buffer operations

Canvas Methods:
- `fillRect(x, y, width, height, color)` - Fill a rectangle at [x, y] with size width, height and color color
- `copy(x, y, width, height, x2, y2)` - Different from GPU method, it will copy an area defined by [x, y], width and height to [x2, y2], and [x2, y2] doesn't acts as offset like in GPU method
- `drawText(x, y, text, foreground[, background])` - "Draw" text "text" at [x, y] with foreground "foreground". Background is set by the background color at [x, y] when the operation is flushed.