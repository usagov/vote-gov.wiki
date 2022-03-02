# Adding a new language

| Term      | Description | Example |
| :--- | :--- | :---|
| %state_name%| replacement variable that will be dynamically replaced with content from markdown files| "Register to vote in %state_name%"
| `<LANG-CODE>`   | placement variable for when the 2 character language code for the new language needs to be used. Standardized language codes can be found here: https://www.loc.gov/standards/iso639-2/php/code_list.php | English: en, Spanish: es, French: fr
| `<TEMPLATE>` | the file name for a template page | footer.json, homepage.json, register.json


## 1. Global Configuration

### a. Update global state data in **data/states.json** if necessary

```
    "ct": {
        "crazyegg": "true",
        "state_name": "Connecticut",
        "state_abbreviation": "ct",
        "registration_type": "online" 
    }
```

### b. In **config/_default/languages.json** add the global configuration information for the new language. Below is an example of the format done with English and a description of each parameter value.

#### Format:     
```
"en": {
  "contentDir": "content/en",
  "title": "Voter Registration",
  "languageName": "English",
  "params": {
    "Owner": "Vote.gov",
    "language_direction": "ltr",
    "Referrer_Short_Code": "voteusa",
    "register_path": "register",
    "go_back": "Go back",
    "skip_text": "Skip to main content",
    "meta": {
      "title": "Register to vote",
      "description": "Find voter registration options in your state."
    }
  }
}
```

#### Value Descriptions:
```
“en” --- 2 character language code. Use this code list for reference: https://www.loc.gov/standards/iso639-2/php/code_list.php
“contentDir” --- Points to the location of the language's markdown files in the content folder. Each language’s content directory is set using the contentDir param and can be any valid path.
"title" --- How the title of the page should appear in the browser tab translated from "Voter Registration".
"languageName" --- Name of the language.
"Owner" --- The text that appears above the site logo in the navigation bar.
"language_direction" --- The direction the language is read in. 
    -ltr, for languages that are written from the left to the right (like English)
    -rtl, for languages that are written from the right to the left (like Arabic)
"Referrer_Short_Code" --- The refer code is for state use to track how many users finish registering. Example: “voteusa” for English and “voteusa_<language-code>” for other languages.
"register_path" --- The path segment for the registered value. In English it’s “register” and in Spanish it’s “registrar”. However, in the future we might run into issues with special characters from languages like Vietnamese. We can test this further when such language translations are available to implement.
"go_back" --- "Go back" translated to the language being added.
"skip_text" --- "Skip to main content" translated to the language being added.
"meta": {
    "title" --- "Register to vote" translated to the language being added.
    "description" --- "Find voter registration options in your state." translated to the language being added.
}

```

## 2. Translated Data

### a. Add translations for template data:
    
Translated content for a specific template can be found in **data/translations/`<LANG-CODE>`/`<TEMPLATE>`.json**

1. Make a new directory in data/translations named with the appropriate language code. 
    
2. Inside the new directory you just made add files named footer.json, homepage.json, and register.json. Check that your file structure looks like this:

```
    data
    └─── translations
        └─── <LANG-CODE>
            │   footer.json
            │   homepage.json
            │   register.json
```

3. Using the footer, homepage, and register files in the already existing directory for English (**data/translations/en**) as reference, copy and paste their content into the files you just created and update them according to the new language. Use the glossary above as reference for certain value descriptions that will be dynamically replaced.


### b. Add translation for state data:
If you try to edit the .md content files directly they will be overridden by gulp. Follow these steps to edit state data safely.

1.  Add or edit state data in **data/translations/`<LANG-CODE>`/state-data.json**
2.  Run `npm run gulp data` to regenerate the content files

### c. Other data to consider:
1. Date formatting

    a. If the data format for the new language does not use DD/MM/YYYY or MM/DD/YYYY you may have to update layouts/partials/date.html