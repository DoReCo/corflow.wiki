The available imports are (08.23.2022):

* [fromPraat](https://github.com/DoReCo/corflow/wiki/fromPraat) [wip]

* [fromElan](https://github.com/DoReCo/corflow/wiki/fromElan) [wip]

* [fromPangloss](https://github.com/DoReCo/corflow/wiki/fromPangloss) [wip]

* [fromTranscriber](https://github.com/DoReCo/corflow/wiki/fromTranscriber) [wip]

* [fromExmaralda](https://github.com/DoReCo/corflow/wiki/fromExmaralda) [wip]

An import script for Corflow is named 'fromX.py' where X is the format, generally name of the format's tool or source. 

Import scripts within the package are universal: what actual data is in the file is unknown. As such, 'fromCSV' or 'fromXML' are impossible. But nothing prevents a user from building a specific import script for their own project. Section (1) will explain how to use imports while section (2) will explain how import scripts are built, to help users read them and/or build their own.

# 1. How to import <a name="ops"></a>

While a user can import the [Transcription](https://github.com/DoReCo/corflow/wiki/Transcription) model directly, usually every work starts with imports:
```
from corflow import fromElan

trans = fromElan.fromElan(path)
```
Here we import the script for Elan (.eaf) files. We then load a Transcription instance (trans) in memory by calling the function within the script. The import function always shares the same name as the file itself and accepts (path) a file path or a folder/directory path as argument. All import functions also accept additional arguments, but those are specific to each import. 
```
from corflow.fromElan import fromElan as fE

trans = fE(path,encoding="utf-8")
print(fE.__doc__)
```
One common additional argument is 'encoding', in case the file to import has a different encoding. By default, Corflow assumes 'utf-8'. All arguments should be specified in the function's docstring. Likewise, the output should always be a Transcription instance (or a list of Transcriptions if 'path' is a directory). Only the path argument is mandatory, all others should have default values.

A default import function 'fromX' also exists. This function will try and guess the right import script based on the file's extension:
```
from corflow.Transcription import fromX

path = "dir/file.ext"
trans = fromX(path)
trans = fromX(path,d_vals={'.ext':'fromElan'} if not trans else trans
```
That function is in 'corflow/Transcription.py' and can be used like any other import script, including with additional arguments. However, it has its own argument 'd_vals'. The function relies on a dictionary dict<str:str> with extensions (lowered) as keys and import script names as values. 'd_vals' lets the user edit that dictionary. This is particularly useful for '.xml' files. Keep in mind that the function relies purely on file extensions: don't use it to try and guess what a file's content is for you.

# 2. Import script structure <a name="build"></a>

[wip]