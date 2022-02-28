Translations are managed through weblate at https://hosted.weblate.org/projects/brightid/.

# Recipes

## Add new strings
**Precondition:** Install i18next-parser (npm add --global i18next-parser`)
1. Add new string to application using the `t('<translation key>', '<default english value>')'` method.
   
   **Important:** Don't use underscores ("_") in translation keys. They are reserved for defining plural 
   variant of keys. 

   **Important:** Don't use expressions for translation keys. This will work at runtime, but the i18next parser can not evaluate
   these expressions and fail to add the new keys to the translation files.
1. Execute `i18next`. This will scan all source files and add new keys to the english translation 
   file (`locales/en/translation.json`). It will also set the default english value you supplied to the 
   `t()` function.
1. Once the updated english translation.json is merged to the DEV branch it will be picked up by weblate and is ready to be translated there.
1. When translations are added/modified in weblate, a PR against DEV will be created automatically. 

## Adding a new language
### Create new translation file
New languages should be added via weblate. Just start a translation of a new language there and the next Webplate PR will
include the new translation file.
### Activate translation in app
When you are satisfied with the quality of the new translation you can activate it in the app by importing and adding it to the
`translations` array in https://github.com/BrightID/BrightID/blob/master/BrightID/i18n.js:
```js
const translations = {
  de: {
    translation: germanTranslation,
  },
  en: {
    translation: englishTranslation,
  },
  fr: {
    translation: frenchTranslation,
  },
  es: {
    translation: spanishTranslation,
  },
};
```

# Notes
- To prevent merge conflicts in the translation files you should avoid editing a translation.json by hand. Ideally translation files should be changed only 
  - by running i18next locally (this will update only the english translation.json)
  - by Pull Requests from weblate
If you do a local change to a translation file and commit this to DEV, weblate will try to integrate this change.

   Weblate **will** pickup manual changes in translation files, but it is not the recommended workflow.