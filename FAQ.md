[FAQuesitonLists]: https://github.com/indiajoe/OpticalPhotoSpecPipeline/wiki/FAQ#frequently-asked-questions-faq "List of FAQs"
## Frequently Asked Questions (FAQ) ##

1. [How to give Regular Expression input for the Flats/Lamps?][flatregex]
2. [How do I specify my favourite text editor?][texteditor]
3. [Why do we have to give `.*filename.*` instead of `*filename*` in regexp?][pyregex]

[flatregex]: https://github.com/indiajoe/OpticalPhotoSpecPipeline/wiki/FAQ#1-how-to-give-regular-expression-input-for-the-flatslamps  "Flat Regex"
### 1. How to give Regular Expression input for the Flats/Lamp? ###
A typical input request by the pipeline for selecting flat is shown below.
> "Enter regular Expression for the flat of filters ('Grism8')(default: .\*Halogen.\*)"

It is asking user for the regular expression to find out the flats for this filter setup V.
Typically we name spectroscopic flats with "Halogen" filename. (Lamp spectra with "FeNe" filename).
Hence when you give `.*Halogen.*` to select filenames which match that regular expression.
The code will pick all the files observed in same filter setup which has "Halogen" string in it.

But usually we don't want Halogen flats taken for other objects in same filter also to be included. That is why there is an option to give a range of filenumbers. Open ObsLogofImages.txt of that night and find out the range of filenumbers correspond to this source. After that, you can give the lower limit and upper limit of filenumbers along with `.*Halogen.*`

For example   `.*Halogen.* 220 330`
Will select all the files which has the string "Hanlogen" in it, and filenumber in the range 220 to 330, and also same filter configuration.

[Back to Top][FAQuesitonLists]

[texteditor]: https://github.com/indiajoe/OpticalPhotoSpecPipeline/wiki/FAQ#5-how-do-i-specify-my-favourite-text-editor  "Text Editor"
### 2. How do I specify my favourite text editor?###
It is important that whatever text editor you use, it should be opening in blocking mode. So that the execution of the script will be paused till you save and close the editor.

Following are the ways you can specify some of the commonly used text editors.
* Emacs : `"emacs -nw" `
* vi    : `"vi"`
* gedit : `"gedit -w"`
* nano  : `"nano"`
 
[Back to Top][FAQuesitonLists] 

[pyregex]:https://github.com/indiajoe/OpticalPhotoSpecPipeline/wiki/FAQ#6-why-do-we-have-to-give-filename-instead-of-filename-in-regexp "Python regex"
### 3. Why do we have to give `.*filename.*` instead of `*filename*` in regexp?###
`.*` is the standard regular expression which python follows for matching any character multiple number of times. It is equivalent to `*` in shell terminal. Hence in python, instead of `*filename*` one should follow the standard regexp, ie. `.*filename.*` to match filenames containing the string `filename` in it.

For more details on other features of python regexp see [PythonReDoc](https://docs.python.org/2/library/re.html), [ReHowTo](https://docs.python.org/2/howto/regex.html).

You can use the power of Regexp to select any complicated pattern of filenames you want in pipeline.

[Back to Top][FAQuesitonLists] 