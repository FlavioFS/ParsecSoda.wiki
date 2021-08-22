# 1. How do I edit user preferences manually?
In case you want to manually edit user preferences like blocked list, window size and position, room settings, user roles, or even your session cache, all of them are located at the user path: *{user folder}/AppData/Roaming/ParsecSoda*. This is the list of files and what they do:

| File | Handles |
| :------- | :----- |
| banned.json | A list of blocked users. |
| preferences.json | Window size and position, default room details, default audio devices etc. |
| session.json | Your account session cache. **DO NOT SHARE THIS**, it is sensitive data that allows people to login your account directly, even though it is cryptographed. |
| tiers.json | A list of user tiers. |