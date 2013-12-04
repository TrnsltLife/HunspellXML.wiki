These are instructions on how to export a Hunspell-usable wordlist with affix flags from [FLEx (Field Works Language Explorer)](http://fieldworks.sil.org/). It assumes 
an example database of English words like the "Simple" FLEx database.

1.  In FLEx, open the Lists tab on the side.
2.  Choose the Insert->Custom List... menu item.
   a.  Name the List: Hunspell Flags
   b.  Uncheck "Allow duplicate item names"
   c.  Data in Analysis Writing Systems
   d.  Display items in the list by: Abbreviation - Name
   e.  Click OK to create the list.
3.  Use the Insert->List Item menu or List Item button to create new list items:
   a.  Description: Noun with plural in -s;   Name&Abbreviation: NS
   b.  Description: Regular Verb;      Name&Abbreviation: VB
   c.  Description: Past Participle in -en;   Name&Abbreviation: VN
   d.  Description: Verb with present in -s  Name&Abbreviation: VS
4.  (You can choose different flags than NS, VB, VN, VS, if you want. Here are the rules:)
   a.  All your flags must be of the same type(see below)
   b.  Two-character codes (like NS, VB, VN, C2)
   c.  One-character codes (like S, V, n, #)
   d.  A number between 1 and 65000
5.  Go to the Lexicon tab.
6.  Choose the Tools->Configure->Custom Fields... menu item.
   a.  Click the Add button to add a new field.
   b.  Name the Custom Field Name: Hunspell Flags
   c.  Location: Entry
   d.  Type: List Reference (multiple items)
   e.  List: Hunspell Flags
   f.  Writing System(s): First Analysis Writing System.
   g.  Click OK to create the custom field.
7.  Add flags to the Hunspell Flags field for some of your words. Using Bulk Edit Entries, it is easy to do this.
   a.  Find all your regular verbs and add the VB flag
   b.  Find irregular verb forms like "broke" and "spoke" and add the VN flag.
   c.  Find irregular verbs like "speak", "break", "say", "ring" and add the VS flag.
   d.  Add the NS flag to most of your nouns.
8.  Now we'll find out how to export this data so you can use it in your Hunspell dictionary.
   a.  First, Go to the Dictionary view in the Lexicon tab. 
   b.  Use the Tools->Configure->Dictionary... menu item.
   c.  At the top, click the Manage Views link.
      i.  Select the Stem-based dictionary from the list and click the Copy button.
      ii.  Name the new dictionary view "Stem-based Hunspell Export" and click OK.
   d.  Change the select box at the top to Stem-based Hunspell Export.
   e.  Under the Main Entry, uncheck everything except for Headword and Hunspell Flag.
   f.  Click Headword.
      i.  Change the Character Style to <none>
      ii.  Click the Configure Homograph Number link and Hide the number.
      iii.  Delete all characters and spaces from the Before:, Between:, and After: fields.
   g.  Click on Hunspell Flags.
      i.  Change Character Style for Content to <none>
      ii.  Remove all characters and spaces from the Before:, Between:, and After: fields. Put a single slash "/" in the Before: field.
   h.  Repeat steps e - g, but this time for Minor Entry instead of for Main Entry.
   i.  Click the OK button at the bottom.
9.  In Lexicon Edit, set the filter on headword to exclude spaces. 
(Regular Expression: ^[^ ]*$). And set the Morph Type filter to exclude all prefixes, suffixes, 
infixes, etc. 
The resulting dictionary view should look something like below. The headword, followed by 
a slash, optionally followed by the Hunspell Flags (2 letter codes with no spaces between
them).
```
break/VS
bright
bright
bring
broke/VN
bye
car/NS
cat/NS
cheerio
color/NS
colour/NS
cross/VBNS
```
10.  In Dictionary view, press Ctrl+A to Select All the text. 
   a.  Press Ctrl+C to copy it to the clipboard. 
   b.  Now open a simple text editor like Notepad or Notepad++, and paste the word list into a new text file. 
   c.  Look at the number of words in the word list (you can see this in the bottom right status bar in FLEx) and type that number at the top of the file before the very first word. 
   d.  Finally, save the text in UTF-8 format as en_US.dic. 
```
85
aardvark/NS
across
bank/NS
...
```