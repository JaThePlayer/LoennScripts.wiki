# Script Handler Table:
This table needs to be returned by your script file
```lua
{
  -- required fields
  name:string -- internal name of this script
  displayName:string -- the name used in the sidebar
  -- optional fields
  minimumVersion:string -- new in 1.0.3, if the current Loenn Scripts version is lower than this, the script will not load and the user will be informed of this
  tooltip:string -- the tooltip displayed when the user hovers over the script in the sidebar
  tooltips:table -- tooltips to use for script parameters
  {
    paramName:string = tooltip:string
  }
  parameters:table -- if present, a new window will open when the user runs the script. Here, they can set parameters for the script
  {
    paramName:string = defaultValue:any
  }
  fieldOrder:table -- list of strings, which define the order in which fields appear in the parameter edit window. Equivalent to fieldOrder for entities
  fieldInformation:table -- defines extra information for field validation. Equivalent to fieldInformation for entities
  ignoredFields:table -- defines which fields present in the script instance should be ignored by the parameter edit window. Equivalent to ignoredFields for entities
  useSelections:bool -- if true, makes the script tool render the current selections. In the future, the selections will also be accessible via the `ctx` table. New in 1.0.8
  run:function(room, args, ctx) -- see documentation below
  prerun:function(args, mode, ctx) -- see documentation below
  draw:function() -- called each frame to draw additional things for your script via love2d. New in 1.0.8
}
```

# Script Context Table - New in 1.0.3
This table is passed as one of the parameters to script.run and script.prerun
```lua
{
  mouseX:number, mouseY:number -- the screen position of the mouse when the script was ran. While this is exposed, you probably shouldn't use it for anything.
  mouseRoomX:number, mouseRoomY:number -- the position of the mouse when the script was ran, in the room this script is currently running in. Useful for placing entities, for example. Note that his position is *not* snapped to the grid!
  mouseMapX:number, mouseMapY:number -- the map position of the mouse when the script was ran.
}
```

# script.run(room, args, ctx)
This function gets ran for *each* room the script is meant to run in. Any changes to the room done by this function will be revertible with CTRL+z automatically.


Arguments:
```lua
room:table -- the room the script is currently running in
args:table -- if the script has parameters, this table will contain all of them, in the same format as entities
ctx:table|nil -- new in 1.0.3. The Script Context Table, described above. On versions < 1.0.3, this will be `nil`, and those versions also don't check for minimum versions, so check for `nil` before using this!
```

# script.prerun(args, mode, ctx)
This function gets called exactly *once* per script execution, regardless of how many rooms get affected by it. Changes done by this script **cannot** be automatically reverted by CTRL+Z - to allow for this, you'll need to manually make a `snapshot`, and return it from the function. Loenn Scripts will handle adding this snapshot to history automatically.

Arguments:
```lua
args:table -- if the script has parameters, this table will contain all of them, in the same format as entities
mode:string -- the mode used when calling this script. As of 1.0.3, this can be either "Current Room" or "All Rooms"
ctx:table|nil -- new in 1.0.3. The Script Context Table, described above. On versions < 1.0.3, this will be `nil`, and those versions also don't check for minimum versions, so check for `nil` before using this!
```

Return Value:
```lua
snapshot|nil -- if a snapshot is returned, it will be added to history, allowing the effects of this function to be reverted by CTRL+Z
```

