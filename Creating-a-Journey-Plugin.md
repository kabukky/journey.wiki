## What are Plugins?
Journey plugins are [Lua](http://www.lua.org/) scripts that will be executed when a custom helper in your theme is called.

Consider this line in a .hbs file of your theme:

    <h1>{{customheader}}</h1>

D

## Notes
- If you'd like to use your custom helper as an if argument, you need your Lua function to return an empty string ("") for false, any other string (e.g. "t") for true.