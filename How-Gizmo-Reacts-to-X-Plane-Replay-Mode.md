* All custom datarefs become read-only.

This is done to stop cockpit inputs leading to strange state.


* All custom dataref values are defined by aircraft scripts.

There is no replay functionality built-in to the Gizmo host plugin at this time.

Creating your own custom replay memory buffers is NOT recommended as it consumes Lua memory pool resources that will be continually scanned by the Lua Garbage collector. 
Built in replay buffer functionality is on the Gizmo roadmap. 
When it is completed, it is likely that your scripts will not be called at all for dataref value functionality.

Custom commands may also need to be bypassed (ignored) during replay modes to stop custom systems becoming de-synched during replay.

Use the x-plane dataref that exposes replay state if you wish to handle replay with more detail.



