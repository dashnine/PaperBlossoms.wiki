Translation comes in two parts, for Paper Blosossoms: The application, and the database.

# Application
To provide translations for the application, you'll need to edit the .TS file for your targeted language.  These are located in the root of the PaperBlossoms folder.

The .TS files are present in the source control; to modify them, you'll typically need to fork the repository, make your changes, then issue a pull request.  The specifics of using git are discussed across the internet (for example, https://gist.github.com/Chaser324/ce0505fbed06b947d962 ) -- if you've modified a .TS file and want to push it, and aren't able to make Git work, feel free to reach out to me at paperblossoms.l5r@gmail.com, or on the FFG forums (AltitudeMatters) and I'll try to work through your issues with submitting the file!

## Translating the Application
Paper Blossoms uses the QT Internationalization API to facilitate translation into other languages. Let's walk through the steps for translating the application using this API:

1. Add your target language to the .pro file

In PaperBlossoms.pro, a TRANSLATIONS line designates the targeted translations for the application.  To add a targeted language modify is value to include your locale.  In the following example, the application supports English (a dummy value--the application is written in English), French, and Spanish:

`TRANSLATIONS += paperblossoms_en.ts \ `
`                paperblossoms_fr.ts \ `
`                paperblossoms_es.ts`

2. Generate the TS files

To generate and populate the .TS files with currently flagged strings, run lupdate.  This can be done in QtCreator using Tools->External->Linguist->Update Translations. If there are no errors, this will create a .TS file containing strings from the application for each string flagged for translation.  Note that as the application changes, more strings may be added to this file. **For Paper Blossoms, this file is periodically updated for locales I expect to be translated by contributors. Let me know if you need another .TS file generated.**

3. Editing the .TS file

To edit the .TS file, you'll need a tool called Qt Linguist -- this can be installed by installing Qt (see their [documentation](https://doc.qt.io/qt-5/gettingstarted.html) for guidance on installing Qt).  

After downloading or generating the .TS file, you can opening it in Qt Linguist.  This will display all the strings flagged for translation in the application, along with a place to enter the translation, translator's notes, and a preview of the results.

When you have entered one or more translations, you can save the results to the .ts file, and (preferably aftern testing the results) submit a "pull request" to have the changes included.  Once again, if you have trouble with this reach out, and we can look at adding the changes for you or helping you through the submission process.

4. Testing/Integrating the results

To test the results, you need to generate .QM files.  These are compiled versions of the changes you have entered into the TS files.  In Qt Creator, this can be done by opening your project and choosing: Tools->External->Linguist->Release Translations.  Afterwards, to include the translations in the build, you can Clean, run Qmake, and Rebuild.  The resulting binary should include the new translations.

5. Corner Cases and problems

* When a string has not been translated in the selected locale, it will fall back on English (the default language) for that string.  Thus, incomplete .TS files can be submitted without causing problems.
* Certain strings (particularly strings used in the source code) are used as keys for the database.  While the database will be updated to support localization in the future, this is not currently the case--these strings should NOT be tranlsated until the database can accept them as matching keys.  For example: if the School does not equal "Kitsune Impersonator Tradition", the combobox for selecting the imitated school starting outfit will not appear.

## Database
Currently, the database is not arranged in a way that will support localization.  It does support aribitrary descriptions; if you add descritpions via the user_descriptions table, simply ascertain that the entity name matches the names used elsewhere in the database; the description will appear on the character sheet when that entity is chosen.