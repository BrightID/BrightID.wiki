# Overview

# Recipes

## Adding a new string to the application
#### Create the string constant and actual string in translations/english.json.
Example: `"signup.text.whatsYouName": "What do your friends know you by?"`

With variables: `"qrcode.text.pendingConnections": "You have {{count}} pending connection"`

#### Use the new string in the application
Use the translation function `t` to provide the string constant and optional variables. 

Example (using hooks):
```  
import { useTranslation } from 'react-i18next';
[...]
const { t } = useTranslation();
[...]
<Text style={styles.infoBottomText}>
  {t('qrcode.text.pendingConnections', {count: pendingConnectionSizeForChannel})}
</Text>
```

## Add new strings to existing translations
A newly added string is only available in english. To add translations of the new string in other languages do:
1. Copy the corresponding line from `translations/english.json` to the target language file (e.g. `translations/french.json`)
1. Replace the english string with translation. Make sure to *not* change variable names like `{{count}}`!

## Adding a new language
To add e.g. spanish translations:
1. copy `translations/english.json` to `translations/spanish.json`
1. translate strings in `translations/spanish.json`
1. Add the new translation to `i18n.js`:
    1. import the new translation file:  
     `import * as spanishTranslation from './translations/spanish.json';`
    1. add imported translations to `translations` array:  
`
es: {
    translation: frenchTranslation
}
`

