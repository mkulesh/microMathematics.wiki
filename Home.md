# How to activate developer mode
Developer mode in the app allows to perform:
* Automatic tests based on special scripts placed in `app/src/main/assets/ta` directory.
* Export documentation from the application into LaTeX format.
* Export screenshots based on examples placed in `app/src/main/assets/examples` directory. There are different sets of examples for portrait and landscape orientations.

To activate developer mode, do following:
* Select main menu "Open source licenses"
* In the Dialog window, 10x tap on the header "The Apache Commons Mathematics Library" until the toast "Developer mode is activated" appears:
* Restart the app
* In the main menu, "Developer options" is now visible 
 
# How to creating/editing locales and translating documentation
If you want to translate the app, there are two types of resources to be translated:

* The file `app/src/main/res/values/strings.xml` contains the elements of the user interface (in English). It also contains several arrays that shall be handled specially:
     * Not translatable array `<string-array name="language_codes">` contains language codes (without region suffix) for all languages that are already presented in the microMathematics. Add you language to this array.
     * Not translatable array `<string-array name="language_regions">`. If you translation is region-specific, put the code of your region here. If your locale is not region-specific, put an empty string to have the length of `language_codes` and `language_regions` arrays equal.
     * Add the name (in English) of your language in the array `language_names`
     * The array `<string-array name="activity_resources">` and the parameter `activity_welcome` describe the application documentation, see below.

* Application documentation consist of:
    * XML-files placed in the `app/src/main/assets/doc_<locale>` directory. These files are worksheet files in the microMathematics format that contain detailed documentation. Each file represents a chapter of this documentation and can be opened from the application navigation drawer.
    * If you activate the "Developer options" in the main menu, you can export all these chapters including all images in the LaTeX format. The exported files for all languages are stored in the `doc` directory. To build the documentation, see [README.md](https://github.com/mkulesh/microMathematics/tree/master/doc/README.md) in this directory.
    * The PDF files built from LaTeX source are currently attached to the release tag

* The array `activity_resources` and the parameter `activity_welcome` in the `app/src/main/res/values/strings.xml` file contain the links to both XML-files in the corresponding language as well as to PDF files for the corresponding release. 

Therefore, there are two strategies to translate the app:

* The simplest way is to only translate `app/src/main/res/values/strings.xml`, but leave `activity_resources` array and parameter `activity_welcome` in this file unchanged (that means the documentation and “Welcome” page still be in English). This partial translation is not too good, but can be useful in some situations 

* Full translation. In this case, all XML-files placed in the `app/src/main/assets/doc_en` directory shall be translated first and placed into the new directory `app/src/main/assets/doc_<lacale>`. To do it, ether use an XML-editor or edit these files directly in the app using any tablet with hardware keyboard. After the documentation files are translated and formatted in the app, they can be exported into LaTeX format and PDF file can be created. After it, `app/src/main/res/values/strings.xml` can be translated, where `activity_resources` array will than contain links to the previously translated documentation files.

# Android Studio and Linux
In order to be able to download SDK components, the system tmp directory shall not be used for SDK manager since it usually does not have enough capacity. We shall change the location of the temporary directory used by the Java Virtual Machine running Android Studio (and SDK manager). In Android Studio 2.0 or later, select Help -> Edit Custom VM Options. This will create a copy of the installation's vmoptions file in your own configuration directory and open it in the editor. Add the following line and restart:

`-Djava.io.tmpdir=<directory>`

where <directory> is an absolute path to a directory in a partition with enough space. If <directory> doesn't exist, it will be created the next time Android Studio is started.
For more details, see [this](https://stackoverflow.com/questions/38057884/tmp-directory-in-linux-android-sdk)