## Status
[![Translation status](https://hosted.weblate.org/widgets/gdm-settings/-/language-names/multi-auto.svg)](https://hosted.weblate.org/projects/gdm-settings/language-names)
## Weblate
This app uses Weblate for translations. This is the recommended way of translating the application.
1. Open <https://hosted.weblate.org/projects/gdm-settings/language-names> in your web browser
1. Sign in (if you have not already)
1. Choose your language (or add new one by clicking on "Start new translation")
1. Translate

## Manual Translation

### Prerequisites

You need the following things before starting to translate

- [Poedit](https://poedit.net)

- A copy of the source code for this app

  You can get a [tar.gz](https://github.com/realmazharhussain/gdm-settings/archive/refs/heads/main.tar.gz) archive and extract it **OR** you can run the following command in terminal to get it

  ```bash
  git clone --depth=1 https://github.com/realmazharhussain/gdm-settings.git
  ```

### How to translate?

#### Creating a new translation

1. Open main folder of source code inside a terminal

1. Add your language code (on its own line) to `LINGUAS` file in `po` sub-folder of the source code

   **Language Code examples:** `en` for 'English', `en_US` for 'English (United States)', `ur` for 'Urdu', `ur_PK` for 'Urdu (Pakistan)', `ar` for 'Arabic', etc.

   **Note:** It is recommended (but not necessary) that you keep language codes in `LINGUAS` file alphabetically sorted

1. Run the following command

   ```bash
   ./po/update-files.sh
   ```

1. Open Poedit

1. Click on 'Create new...' and choose newly created `gdm-settings.pot` file

1. Select your language

1. In the top menu-bar, Click on 'Edit' and then on 'Preferences' in the menu that appears

1. Fill in your name and email address and then close the preferences window

1. Start translating

   **Note:** Text `translator-credits` is special. Don't translate it. You can put your information here in place of translated text (in your language) and it will show up in the about dialog of this application. It is recommended that you put text here with following format (including '<' and '>')

   `name <email>`

1. Press 'Ctrl+S' or click on 'Save' button to save your translations

Now, you have successfully created translation for a new language.

#### Updating an existing translation

1. Open main folder of source code inside a terminal

1. Run the following command

   ```bash
   ./po/update-files.sh
   ```

1. Open Poedit

1. Click on 'Browse files' and choose `.po` file for your language

   For example, `ur.po` for Urdu, `ur_PK.po` for Urdu (Pakistan), `en_US.po` for English (United States), etc.

   **Note:** `.po` files are located in `po` sub-folder of the source code

1. In the top menu-bar, Click on 'Edit' and then on 'Preferences' in the menu that appears

1. Fill in your name and email address and then close the preferences window

1. Start translating

   **Note:** Text `translator-credits` is special. Don't translate it. You can put your information here in place of translated text (in your language) and it will show up in the about dialog of this application. It is recommended that you put text here with following format (including '<' and '>')

   `name <email>`

1. Press 'Ctrl+S' or click on 'Save' button to save your translations
   
#### Submitting your translation

Create a pull request

**OR**

[Open an issue](https://github.com/realmazharhussain/gdm-settings/issues/new?assignees=&labels=translation&template=translation_submission.yml) and provide your translation file there

## Get notified when translations need updates

You can subscribe to the '[Translation Updates](https://github.com/realmazharhussain/gdm-settings/discussions/23)' discussion and get notified when there's a new release coming and requires translations to be updated for new/modified text.