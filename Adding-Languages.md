# Adding a new language

| Term      | Description | Example |
| :--- | :--- | :---|
| %state_name%| replacement variable that will be dynamically replaced with content from markdown files| "Register to vote in %state_name%"
| `<LANG-CODE>`   | placement variable for when the 2 character language code for the new language needs to be used. Standardized language codes can be found here: https://www.loc.gov/standards/iso639-2/php/code_list.php | English: en, Spanish: es, French: fr
| `<TEMPLATE>` | the file name for a template page | footer.json, homepage.json, register.json

The excel file for the incoming translation should be in the Google Drive:
Vote.gov\>Development\>Translations\>Original Content Q1 2022

If it is not there, move it into that directory.

## 1. First modify the file on Google Drive

<ol type="a">
  <li>Delete <b>Notes</b> sheet</li>
  <li>Expand all template sheet columns and rows</li>
  <li>Delete the english column for sheets that have it</li>
  <li>Delete the first row highlighted in black containing machine name and translation header</li>
  <li>These sheets do not need to any additional edits: Footer, States, Day Numbers, Days (Names), Years, Ordinal, Search Results</li>
  <li><b>Global</b> sheet:</li>
    <ol type="i">
        <li>Hardcode <b>contentDIr</b> to be content/< LANG-CODE ></li>
        <li>Hardcode <b>params_publishDir</b> to be <b>tmp/public/< LANG-CODE ></b></li>
        <li>Hardcode <b>params__english_languageName</b> to be the name of the language in english</li>
    </ol>
  <li><b>Homepage</b> sheet:</li>
    <ol type="i">
      <li>Fill in <b>registered__resources_link_text</b> from content in <b>registered__resources_intro</b> contents inside the () and replace "(content)" with %link% in the <b>registered__resources_intro</b></li>
      <li>Delete <b>registered__resources__link_on</b> row</li>
    </ol>
   <li><b>Register</b> sheet :</li>
       <ol type="i">
      <li>Fill in <b>by_mail__link</b> from <b>by_mail__intro</b> contents inside the () and replace "(content)" with %link% in the <b>by_mail__intro</b></li>
      <li>Fill in <b>in_person__link</b> from <b>in_person__intro</b> contents inside the () and replace "(content)" with %link% in the <b>in_person__intro</b></li>
      <li>Fill in <b>not_needed__link</b> from <b>not_needed__intro</b> contents inside the () and replace "(content)" with %link% in the <b>not_needed__intro</b>/li>
      <li>Fill in <b>online__answer1_link</b> from <b>online__answer1</b> contents inside the () and replace "(content)" with %link% in the <b>online__answer1</b></li>
      <li>Fill in <b>online__answer2_link</b> from <b>online__answer2</b> contents inside the () and replace "(content)" with %link% in the <b>online__answer2</b></li>
      <li>Fill in <b>alert_state__alert_msg1</b> from <b>alert_state__alert_msg</b> contents inside the () and replace "(content)" with %link% in the <b>alert_state__alert_msg</b></li>
      <li>Replace "(content)" with %link% in the <b>alert_state__alert_after_election</b></li>
      <li>Delete <b>alert_state__alert_msg2</b> row</li>
      <li>Fill in <b>confirm_registration__link</b> from <b>confirm_registration__intro</b> contents inside the () and replace "(content)" with %link% in the <b>confirm_registration__intro</b></li>
      <li>Fill in <b>confirm_registration__link_WY</b> from <b>confirm_registration__intro</b> contents inside the () and replace "(content)" with %link% in the <b>confirm_registration__intro_WY</b></li>
      </ol>
  <li><b>Error</b> sheet:</li>
      <ol type="i">
      <li>Fill in <b>error_msg2_link</b> from <b>online__answer2</b> contents inside the () and replace "(content)" with %link% in the <b>error_msg2</b></li>
      <li>Fill in <b>error_msg3_link</b> from <b>online__answer2</b> contents inside the () and replace "(content)" with %link% in the <b>error_msg3</b></li>
      </ol>
  <li><b>Months</b> sheet:</li>
      <ol type="i">
      <li>Make sure column A is the months in English and column B is the translation</li>
      </ol>
  <li>Final review of all translated content for integrity</li>
  <li>Make sure all Translation rows have values for each sheet</li>
</ol>

## 2. Next modify a copy on your local machine
  <ol type="a">
    <li>Download file to local and make these edits in Excel:</li>
    <li><b>Each sheet:</b></li>
        <ol type="i">
          <li>Delete English column for sheets that have it</li>
          <li>Delete header row highlighted in black</li>
          <li>Copy cells from columns A & B</li>
          <li>Paste (Transposed) data into column C</li>
          <li>Delete columns A & B</li>
        </ol>
  </ol>

## 3. Converting the excel to JSON
  <ol>
    <li>Upload Translation xlsx file to [https://codebeautify.org/excel-to-json](https://codebeautify.org/excel-to-json)</li>
    <li>Download JSON file to local</li>
  </ol>

## 4. Adding the converted template data to the codebase
<ol type="a">
    <li>Create a new folder to hold the template <b>data in data/translations/< LANG-CODE ></b>. Open the JSON file in your code editor and break it into individual JSON files following this structure:</li>

```
    data
    └─── translations
        └─── <LANG-CODE>
            │   accordion.json
            │   day_number.json
            │   error.json
            │   footer.json
            │   homepage.json
            │   months.json
            │   register.json
            │   state_data.json
            │   years.json            
```

  <li>In the <b>state-data.json</b> file make the following adjustments:</li>
  <ol type="a">
    <li>Find and replace <b>"state_object"</b> with <b>{}</b></li>
    <li>Then move properties below into the object for each state</li>
    <li>Then do a find and replace all for <b>_[0-9][0-9]</b> and <b>_[0-9]</b> and replace will empty string</li>
  </ol>
  <li>Within <b>config/_default/languages.json</b> add the global configuration information from the converted JSON for the new language.</li>
  <li>Convert properties prefixed with <b>params</b> to an object <b>"params": {}</b> and remove the prefix
  <li>Below is an example of the format done in English and a description of each parameter value. This step initializes the language in the Hugo environment and provides some global parameters to the template. Check that each value is included in the new language's configuration.
  <li>Format:

  ```
  "en": {

    "contentDir": "content/en",

    "title": "Voter Registration",

    "languageName": "English",

      …

    }
  ```
  <ol type="i">
    <li>convert properties prefixed with <b>params__</b> to an object <b>"params": {}</b> and remove the prefix</li>
  </ol>

  <li>Global Value Descriptions:</li>
    <ol type="i">
      <li>"en": 2 character language code. Use this code list for reference: https://www.loc.gov/standards/iso639-2/php/code_list.php</li>
      <li>"contentDir": Points to the location of the language's markdown files in the content folder. Each language's content directory is set using the contentDir param and must be "content/\<language code\>".</li>
      <li>"title": How the title of the page should appear in the browser tab translated from "Voter Registration".</li>
      <li>"languageName": Endonymic name of the language.</li>
      <li>"weight": Order it displays in the language selector list.</li>
      <li>"Owner": The text that appears above the site logo in the navigation bar.</li>
      <li>"language_direction": The direction the language is read in.
      <ol>
        <li>ltr, for languages that are written from the left to the right (like English)</li>
        <li>rtl, for languages that are written from the right to the left (like Arabic)</li>
      </ol>
      <li>"publishDir": Points to the location of where the files are getting generated and must be "tmp/public/\<language code\>".</li>
      <li>"register_path": The path segment for the registered value. In English it's "register" and in Spanish it's "registrar". All other translations will use the english "register" path.</li>
      <li>"go_back": "Go back" translated to the language being added.
      <li>"skip_text": "Skip to main content" translated to the language being added.</li>
      <li>"meta__title": "Register to vote" translated to the language being added.</li>
      <li>"meta__description": "Find voter registration options in your state." translated to the language being added.</li>
      <li>"english_only": "(in English)" translated to the language being added.</li>
      <li>"last_updated": "Last Updated" translated to the language being added.</li>
      <li>"select_language": "Select Language" translated to the language being added.</li>
      <li>"english_languageName": The English name of the language being added.</li>
    </ol>
  </ol>

## 5. Compiling the content and testing
<ol type="a">
  <li><b>npm run build</b> to convert the data json into markdown content files</li>
  <li><b>npm run dev</b> to test</li>
  <li>Navigate to a state page and check that the "Last Updated" date is formatted properly according to the translation provided. Check that Hugo's date format function properly translates the date. If it does not you will need to create a custom format in <b>layouts/partials/date.html.</b></li>
</ol>

## 6. Updating state data
<ol type="a">
  <li>If you try to edit the .md content files directly, they will be overridden by gulp. Follow these steps to edit state data safely.
  <ol type="i"></li>
    <li>Add or edit state data in data/translations/< LANG-CODE >/state-data.json</li>
    <li>Run <b>`npm run gulp data`</b> to regenerate the content files</li>
  </ol>
</ol>