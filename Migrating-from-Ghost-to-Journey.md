**You can use your existing Ghost data with Journey if you'd like to!**

It's a simple five step process:

1. **Copy your `ghost.db` (or `ghost-dev.db`, depending on which one you want to convert) from `ghost/content/data` to `journey/content/data`.**
2. **Copy all folders from `ghost/content/images` to `journey/content/images`.**
3. **Copy all folders from `ghost/content/themes` to `journey/content/themes`.**
4. **Start Journey. Your Ghost database will be converted to `journey.db`.**
5. **Log into the Journey admin interface with your Ghost credentials (remember to use your user name, not you email as you do with Ghost). Under Settings, change the theme to the one you used with Ghost.**

NOTE: You cannot share the same database between Journey and Ghost. As Journey will convert some crucial database columns such as dates to its own format.