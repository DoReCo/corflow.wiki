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

When creating an import script, its main function should always share the same name as the file: "fromX.py > fromX()".

That main function should focus on distinguishing between a file or directory path: if it's a file, we process it and return the Transcription; if it's a directory, we iterate over its files (using the file extension to parse them) and return the corresponding list of Transcriptions. Therefore the actual function to generate Transcription instances is a different one, usually called 'loadX()'. Note that 'fromX()' will also unpack the arguments and send them to 'loadX()' accordingly. Therefore those arguments apply to all Transcriptions in case of a directory.

The 'loadX()' function can either read a file line by line, as is done for Praat, or more usually rely on 'ETree.iterparse()' from the standard 'xml' library. Either way we try and use as little memory as possible in case of heavy files.
```
import xml.etree.cElementTree as ETree
[...]
def loadX(path,name=""):
    trans = Transcription(name=name)
    root = None; b_root = False
    d_args = {}
    for event, elem in ETree.iterparse(path, events=("start","end")):
        if not b_root: # Find root for operation (cleaning)
            root = elem; b_root = True
        elif event == "end":
            f = D_TAG.get(elem.tag)
            if f:
                f(trans,elem,d_args)
                par = root.find(f".//{elem.tag}/..")
                if par:
                    par.remove(elem)
    trans.setBounds()
    trans.renameSegs()
    return trans
```
We import ETree, then in 'loadX()' we initialize our Transcription 'trans' before iterating over each tag ('elem'). We'll need the tree's root to remove html tags we've already processed: this is handled by the boolean 'b_root' and 'root'. Otherwise we wait for relevant tags to end so we can process them ('elif event == "end":). A dictionary 'D_TAG' checks the tag's name ('elem.tag') as key and returns the corresponding function as value. All functions should share the same arguments, hence a 'd_args' dict' of arguments to be shared by all in this example. Once the tag is processed, we find its parent and tell it to remove that tag.

Once the whole file has been processed, we make sure that the Transcription and all of its Tiers have correct time boundaries ('trans.setBounds()'): this does not affect the Segments themselves. We likewise rename all Segments (with a default "a"+str(increment)): any meaningful name should be set as a metadata.

From there, each format requires its own set of functions. 

By convention, all Segments should be given time codes: either '-1.' if no time alignment exists whatsoever or symbolic subdivisions if some form of time alignment exists but the Segment was given none. Segments have a '_split()' function to share their time codes evenly among their children. 

By convention, almost all metadata loaded should be given its own format subdivision. For example Elan's tier types could be loaded as "tier.setMeta("type",X,"elan")". Only the metadata you are certain can be shared by all formats should appear in the default 'omni' subdivision. Likewise, there can be layers of metadata, but the metadata structure should be kept as simple as possible. The solution is usually, upon import, to add the whole tag, raw, as a metadata value: the user can then tamper with it without the import itself risking alterations or an obscure structure.

For shared imports, the script should if possible provide what version of the format it is based on, as well as how data is handled, metadata in particular. 