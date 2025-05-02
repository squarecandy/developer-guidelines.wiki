Installing Custom Fonts on Child Theme:

## 1) Locate source files.

From 2025 on we pretty much only need `woff2` files. [Solid cross browser support for a long time now](https://caniuse.com/woff2).

If `woff2` is not available, we `woff` and even `ttf` variable fonts will work fine. But there's no longer a need to install a long list of fallback formats.

In the case of purchased/licensed fonts you'll be supplied with the files if they let you host locally. Otherwise if you have to use typekit or typography.com or similar then these instructions don't apply - use the vendor's instructions instead.

In most other cases, you need to find the best version of the fonts available for the web.
If a variable font is available, we almost always want to use that. Check here first for available variable fonts:  
https://github.com/fontsource/font-files/tree/main/fonts/variable/  
(Note: Please use this github URL because fontsource.org frequently has Variable fonts, but if you use the "Download" button, only the individual static files for each weight are provided.)

If the variable font you're looking for is not there - is it available directly from the foundry?

If you don't find a variable font, you'll need to fall back to individual fonts per weight and style. For this you can go ahead and use the front end search tools on https://fontsource.org/ and then download the full kit to find the files you need. Very few legitimate free fonts are not found on fontsource, but you can look on [fontsquirrel](https://www.fontsquirrel.com/) or other reliable sources to find the WOFF2 files you need.

fontsource.org will be better than Google Fonts website in all cases and is generally kept up to date with all the same fonts. Google makes it hard to download the original WOFF2 files because they want you to use their hosted versions.

Also note that if you really, truly only need one weight of a font - it might be easier to use a static font file for something only used for headings, or something like that.

## 2) Select the files you will need

Things get weird with variable fonts around languages and italics especially. You may need 1, 2, 4 or more files, even for a variable font. It's completely unstandardized, so you need to just learn about the font you're using and install it according to its requirements.

The examples mentioned below can be referenced in https://github.com/squarecandy/squarecandy/ - see /css/fonts/example.scss and /dist/fonts/example[*].woff2

### All-in-one

In some unusual circumstances - you'll get all of the weight and normal/italic you need in one file.  
Example: Jost

### Separate Italics

Many variable fonts have lots of weights, but a separate WOFF file for the italics version.  
Examples: Cooper, Besley, Inter

The CSS for these should have 2 `@font-face` declarations with the same `font-family` name but one with `font-style: normal` the other with `font-style: italic`. See the CSS included from fontsource.org or examples in `squarecandy` base theme.

### Language Extensions

Many google fonts are broken out into latin, latin extended and other available language files. Make a call per project in terms of how extensive you need the characters available to be based on the kind of content anticipated. Some sites just the basic latin file may be fine, but for most we should at least include latin and latin extended.

CSS for these will have identical `@font-face` declarations except with a very specific `unicode-range` for each file. Just copy these from the fontsource.org CSS - these are not really human readable and should not be messed with.

Example of a font that has all weights and italic in one file, but needs a language extension:  
Roboto Flex

### Variable Matrix

Many Variable fonts combine the two types above - so need at least 4 font files just to get all weights, italics and full language support.

Examples:  
Crimson, Source Sans

### Individual Fonts

When a Variable version is not available for a font, static fonts still work fine. For a custom project you really want to just carefully select the weights, italics and language packs you need. Don't load every weight from 100 to 900 if the design only calls for 3 weights.

Example:  
Barlow (see barlow-subset.scss)

All 9 weights of Barlow, times 2 for regular/italic, times 2 for latin/latin_ext = 36 woff2 files needed.  
Times 3 if you need Condensed and SemiCondensed for all of those = 108 font files.  
So that's going to be a huge performance hit compared to just loading what you need. Variable fonts are starting to look pretty good about now!









