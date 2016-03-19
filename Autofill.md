## Autofill

This app can fill password fields in native apps, Google Chrome, and WebViews. When you tap on a password field a dialog will pop up offering to fill the field for you. To enable this feature, find the 'Autofill' section in the settings and turn on the accessibility service.

Under 'App and website settings' you can assign different behaviors for each installed app or website (added with the fab):

**Use default** - use the setting specified by the checkbox in the main 'Settings' page

**Automatically match** - attempt to automatically find a matching password by searching for passwords containing the app's name or, for websites, passwords whose names are contained in the website title or URL

**Match with...** - in the popup only offer to fill using these passwords you specify. Tap the '+' button to add another password, tap a password to remove it from the list

**Never match** - never show the autofill dialog in this app/website

### Known quirks

* Accessibility services like this can't be enabled alongside apps like Lux. https://github.com/zeapo/Android-Password-Store/issues/171

* Enabling accessibility services will disable 'screen-lock to enhance data encryption'. You can re-enable it. https://github.com/zeapo/Android-Password-Store/issues/166