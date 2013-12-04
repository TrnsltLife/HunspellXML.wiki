# How to Add a Language to LibreOffice
1. Step 1: Find & write down basic info about your language
   * ISO 639-3 code for the language from ethnologue.org (3 lower case characters)
   * What is the language's primary name (from the Ethnologue)
   * ISO 3166 country code (two upper case characters)
   * Is your language written Right to Left (RTL)? (e.g. Arabic, Hebrew, Syriac)
   * Does the language use Complex Text Layout (CTL)? (e.g. Arabic, Ethiopic Hebrew, and Syriac scripts)
2. Step 2: Create the LibreOffice locale file using this website: http://www.it46.se/localegen/
   * Fill out all information for your language
   * It is OK to put some information in using a national language, such as month names, day names, or the weird financial info like First Quarter.
   * When you validate each page, ignore the messages that say:
     
     **Deprecated:** Function ereg_replace() is deprecated in
   * Scroll all the way to the bottom and either fix errors you made in the form, or press the Next button.
   * On the final page, you will see a link to download the file at the very bottom. Download it.
3. Step 3: Submit the information to LibreOffice as a feature request.
   * You will need to create an account at: https://bugs.freedesktop.org
   * Log in
   * Then go to this website, which will have information already filled in for requesting a new language:
[Here's the link](https://bugs.freedesktop.org/enter_bug.cgi?product=LibreOffice&component=Localisation&bug_severity=enhancement&rep_platform=All&op_sys=All&short_desc=i18n%3a%20add%20new%20language%20and%20locale%20data%20&assigned_to=erack@redhat.com)
   * In the Description, politely ask for your language to be added. Include all the information from Step 1:
      * Language Code (ISO 639-3): xxx
      * Language Name:
      * Country Code (ISO 3166): XX
      * Written RTL? Y/N
      * Requires CTL? Y/N
      * I'm attaching the locale data for my language.
   * Make sure to click the "Add an attachment" button and attach the locale file that you downloaded in Step 2.
   * When you are done, click the "Submit a Bug" button to send your feature request to the developers.
4. Step 4: Wait for confirmation and respond to any questions from the developer. 
   * You should get emails at the email address you specified when you created your account at 
bugs.freedesktop.org.
   * If the developers have questions or need more information, be sure to respond to them.
   * Your language should be available in the next minor release of LibreOffice.
   * But, once the developer says they have created your language and locale, you may be able to see the 
language in LibreOffice if you download one of the nightly builds.
      * LibreOffice 4 for Windows: http://dev-builds.libreoffice.org/daily/libreoffice-4-0/Win-x86@6/
      * LibreOffice 4 for Mac & Linux: http://dev-builds.libreoffice.org/daily/libreoffice-4-0/

## References: 
1. https://wiki.documentfoundation.org/LibreOffice_Localization_Guide/Adding_a_New_Language_or_Locale
1. https://wiki.documentfoundation.org/LibreOffice_Localization_Guide/How_To_Submit_New_Locale_Data