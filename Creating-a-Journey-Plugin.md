## What are Plugins?
Journey plugins are [Lua](http://www.lua.org/) scripts that will be executed when a custom helper in your theme is called.

Consider the following line in a .hbs file within your theme:

    <h1>{{customheader}}</h1>

The `customheader` helper is not part of the standard repertoire of Journey. The helper will output an empty string, which means the above line will be rendered as:

    <h1></h1>

However, once you write a plugin in Lua, put it your `/path/to/journey/content/plugins` directory, and register it as the `customheader` helper, the above line could look like this:

    <h1>The string your Lua script returns from its customheader function</h1>

## How to Write a Plugin
Let's write a plugin that implements the `customheader` helper. A plugin only needs to implement two functions (`register` and a function with the name of the helper) to be fully operational.

Create a new file in `/path/to/journey/content/plugins` and name it `customheader.lua`.

Paste in the following code
```
function register()
	return {"customheader"}
end

function customheader()
	return "This is great!"
end
```
and save the file.

Here's what you just did:
- You created the `register` function which needs to return a table with the names of the helpers you want this Lua script to implement.
- Then you created the `customheader` function which gets called every time an .hbs template with the `{{customheader}}` helper is rendered. That function needs to return a string. That string will replace the helper in the source of the rendered html page.

Now restart Journey to load the plugin. Assuming that you have a theme with the following line in a .hbs file:

    <h1>{{customheader}}</h1>

that line will now be rendered as:

    <h1>This is great!</h1>

## Notes
- If you'd like to use your custom helper as an if argument, you need your Lua function to return an empty string ("") for false, any other string (e.g. "t") for true.