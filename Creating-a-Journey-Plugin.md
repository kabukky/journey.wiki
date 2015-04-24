## What are Plugins?
Journey plugins are [Lua](http://www.lua.org/) scripts that will be executed when a custom helper in your theme is called.

Consider the following line in a .hbs file of your theme:

    <h1>{{customheader}}</h1>

The `customheader` helper is not part of the standard repertoire of Journey. So ordinarily the helper would output an empty string which means the above line will be rendered as:

    <h1></h1>

However, once you write a Lua script, register it as the `customheader` helper, and put it your `/path/to/journey/content/plugins` directory, the above line could look like this:

    <h1>The string your Lua script returns from its customheader function</h1>

## How to Write a Plugin
Let's write a plugin that implements the `customheader` helper.

Create a new file in `/path/to/journey/content/plugins` and name it `customheader.lua`.

Paste in the following code:

```
function register()
	return {"customheader"}
end

function customheader()
	return "This is great!"
end
```


## Notes
- If you'd like to use your custom helper as an if argument, you need your Lua function to return an empty string ("") for false, any other string (e.g. "t") for true.