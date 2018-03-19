If you download version 1.8 or above from the [releases](https://github.com/TrnsltLife/HunspellXML/releases), you will be able to use the command line utility to convert HunspellXML to Hunspell or vice versa.

The utility is located in the bin/ folder as a Windows .bat file and as a Unix shell script, so you can use it on Windows (.bat) or on Linux or Mac (shell script).

Once you've added the bin/ directory to your system's PATH variable, you'll be able to use the command from your command line like this:

`HunspellXML -h`

That will list a summary of the command line options which currently look like this:

```
Usage:
*************************************
*Print this HunspellXML help message*
*************************************
HunspellXML -h
*or*
HunspellXML -?

*************************************
*Convert XML file to Hunspell format*
*************************************
HunspellXML [Options] [Output Suppression] [Export Options] hunspellXML_input_file.xml

     [Optional Flags]
-o=file_base       Base filename (no extension) for creating Hunspell dictionary, e.g. path/to/en_US
-l=level           Log level: none, error, warning, info, debug
-rng               Create RelaxNG schema for HunspellXML
-rt                Run dictionary tests

     [Output Suppression]
-s                 Suppress all extra output
-sa                Suppress automatic comments and blank lines
-sab               Suppress automatic blank lines
-sac               Suppress automatic comments
-sd                Suppress metadata output
-sm                Suppress my comments and blank lines
-smb               Suppress my blank lines
-smc               Suppress my comments

     [Export Options: If none are specified, all will be created.]
-hs                Create Hunspell dictionary files
-ts                Create Hunspell test files
-th                Create MyThes thesaurus files
-rm                Create Readme file
-lc                Create License file
-ff                Create Firefox dictionary plugin
-lo                Create LibreOffice dictionary plugin
-op                Create Opera dictionary plugin

*************************************
*Convert Hunspell format to XML file*
*************************************
HunspellXML [Optional Flags] [Output Suppression] [Processing Options] hunspell_input_file.aff
*or*
HunspellXML [Optional Flags] [Output Suppression] [Processing Options] hunspell_input_file.dic

     [Optional Flags]
-o=filename.xml    Filename for exporting HunspellXML file, e.g. path/to/en_US.xml
-oc=output-charset Convert output to this Hunspell character set
-dc=charset        Default charset for reading and exporting if none is 
                      specified in the .aff file.
-df=flag-type      Default flag type if none is specified in the .aff file.
                      [short, long, UTF-8, num]
-dl=lang_code      Default language code if none is specified in the .aff file, e.g. en_US, fr_FR
-l=level           Log level: none, error, warning, info, debug

     [Output Suppression]
-s                 Suppress all extra output
-sm                Suppress my comments and blank lines
-smb               Suppress my blank lines
-smc               Suppress my comments

     [Processing Options: If none are specified, all will be processed.]
-aff               Process the Hunspell .aff file
-dic               Process the Hunspell .dic file
-tst               Process the Hunspell .good and .wrong files
-dat               Process the MyThes .dat file
-dat=thes_file.dat Process the MyThes .dat file named thes_file.dat. This allows the
                      .dat file to start with a different name than the .aff/.dic files.

```

# Convert from Hunspell format to HunspellXML
Let's say you have a Hunspell dictionary with files named `my_dic.aff` and `my_dic.dic`. To convert this into HunspellXML format, the simplest way would be to run this command:

`HunspellXML my_dic.dic`

This will load the files `my_dic.aff` and `my_dic.dic` and convert them to a file named `my_dic.xml` stored in the same directory as `my_dic.aff` and `my_dic.dic`. This .xml file will contain all the affix and dictionary data from the .aff and .dic files.

If you had a MyThes thesaurus file named `thes_my_dic.dat` in the same directory, the above command would have also added a thesaurus section to the .xml file with the thesaurus data included.

If there are files named `my_dic.good` and `my_dic.wrong` which specify tests for matching correctly spelled words (.good) and incorrectly spelled words (.wrong), these files will also be converted and included in the `<tests>...</tests>` section of the HunspellXML file.

## Specify what data to convert
To create a .xml file with only some of the data (only affix data, dictionary data, or thesaurus data), use the -aff, -dic, -dat, and -tst flags to specify what data you want to include. -tst is for .good and .wrong files, and -dat is for thesaurus data.

For example:
`HunspellXML -aff my_dic.dic`
would only export data from the .aff file into the .xml file.

`HunspellXML -dic -dat my_dic.dic`
would export dictionary and thesaurus data into the .xml file but not the affix rule data.

## Specify a different thesaurus file
Thesaurus files are usually named `thes_[name].dat`. HunspellXML knows how to look for this if your .aff and .dic files are named [name].aff and [name].dic. But if your thesaurus is named differently, you can pass this name like this:
`HunspellXML -aff -dic -data=thes_data.dat my_dic.dic`
This will load the `my_dic.aff` and `my_dic.dic` files and the `thes_data.dat` file to output affix, dictionary, and thesaurus data to the `my_dic.xml` file.

## Specify a different output file
You can change the name of the .xml file that will be created using the `-o=` flag.

`HunspellXML -o=MyDic.xml my_dic.dic`

Instead of creating the default .xml file based on the name of the input file (`my_dic.dic` -> `my_dic.xml`), with the above command the converted HunspellXML file would be named `MyDic.xml`

 

# Convert from HunspellXML format to Hunspell
