# XylarBlox translations

These are the texts of [XylarBlox](https://github.com/XylarBloxHQ/XylarBlox) in every language.

**Want to help?** Translate on [Crowdin](https://crowdin.com/project/xylarblox). You don't need to know how to code, and what you save there arrives here by itself.

## Good to know

- Keep everything in curly braces as it is: `{app}`, `{version}`, `{error}`. XylarBlox puts the real value there. You can move it around in the sentence.
- Names stay in English: XylarBlox, Roblox, Studio, Rosemary, FastFlags, Vulkan, OpenGL.
- Write like you'd say it to a friend, short and clear.
- A text without a translation shows up in English, so nothing breaks if a language isn't finished.

- The first text asks for the name of your language, like "Italiano". It's what people see in Settings.

## When does a language show up in XylarBlox?

Once at least 80% of it is translated. Until then it waits here, so nobody gets an app that is half in one language and half in another.

## Files

Everything is in `lang/`, with one file per language:

| File | What it is |
| --- | --- |
| `en-US.pot` | English, the texts everyone translates from. Made from the app's code, so don't edit it by hand |
| `it-IT.po` | Italian |
| Other `.po` files | Added by Crowdin |
