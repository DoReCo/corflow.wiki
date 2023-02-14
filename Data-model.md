Corflow uses a data model that, by legacy, is called 'Transcription', contained in 'Transcription.py'. That file contains five classes:

* [Conteneur](https://github.com/DoReCo/corflow/wiki/Conteneur) [wip]

* [Corpus](https://github.com/DoReCo/corflow/wiki/Corpus) [wip]

* [Transcription](https://github.com/DoReCo/corflow/wiki/Transcription) [wip]

* [Tier](https://github.com/DoReCo/corflow/wiki/Tier) [wip]

* [Segment](https://github.com/DoReCo/corflow/wiki/Segment) [wip]

We'll talk here more generally about how the information is structured (Section 1), then focus on the data (Section 2) and the metadata (Section 3) with a discussion on the limits of that model (Section 4).

# 1. Structure <a name="struct"></a>

Oral corpus linguistics requires time-aligned text: the transcription of recordings with each transcribed part matching a span of sound. This means that the minimal unit, called here a '[Segment](https://github.com/DoReCo/corflow/wiki/Segment)', is a chain of characters (string) with two time codes (float). 

A list of such Segments can transcribe a whole recording, but if there are more than one speaker, or if annotations are added, etc., more layers of Segments will be needed. Each such layer is a '[Tier](https://github.com/DoReCo/corflow/wiki/Tier)', with each tier having its own set of Segments. The set of Tiers in turn will constitute a 'Transcription' (a technical term, since it can also contain annotations, etc.). Finally, a set of Transcriptions will constitute a 'Corpus' (again, a purely technical term). 

Corpus > Transcription > Tier > Segment
```
Transcription
    Tier1
        0.0-1.2 "this is a segment"
        1.2-1.6 "and"
        1.6-3.1 "this is another one"
        ...
    Tier2
        0.0-1.2 "first-clause"
        1.2-1.6 "connector"
        1.6-3.1 "second-clause"
        ...
```
A corpus is a list of Transcriptions; a Transcription a list of Tiers; a Tier a list of Segments. They all derive from the base class 'Conteneur' (from the French _container_). 

# 2. Data <a name="data"></a>

The base class 'Conteneur' has three properties: 'start' (float), 'end' (float) and 'content' (string). Those are the time codes and content. The latter should only be relevant for Segments while Tiers and Transcriptions have use for start and end time codes, to match that of the recording.

'Conteneur' also has an 'elem' (list) property meant to store a set of elements: Tiers for a Transcription, Segments for a Tier, etc. 'elem' should be irrelevant to Segments. The index a given element occupies in that list is stored separately, in the 'd_elem' (dictionary) property explained below.

Due to earlier versions, that data has a hard-coded structure called here 'parenting'. It is essentially a relation between Tiers, where one subordinates another: typically annotations subordinated to their transcription, etc.
```
tier1,tier2 = trans.elem[0],trans.elem[1]
tier2.setParent(tier1)    # parent the tiers
for seg2 in tier2:        # parent the segments
    seg1 = trans.getTime(seg2.start,tier1)
    seg2.setParent(seg1)

tier1.setChildTime()      # attribute time codes to child segments
#tier2.timeParent(tier1)  # alternative to lines 2-5
```
Say you have two tiers with 'tier1' being a set of words and 'tier2' being their syntactic categories (Part-of-Speech): we'll want for 'tier1' to be the _parent_ of 'tier2', conversely 'tier2' to be the _child_ of 'tier1': this creates the expectation that sub-elements (here Segments) will also be parented, hence the _for_ loop so that each 'seg2' gets parented to a 'seg1'. A method specific to Tiers is 'timeParent()' to parent the tier and its segments, assuming time codes are already in place.

All of this is only relevant for specific formats, but quite a few methods exist about it. For example, 'setChildTime()' will derive time codes for all child elements based on the parent one. 

That structure is stored in the 'd_elem' property: that dictionary has element instances (here Segments) as keys and a list as values. Each list starts with the index (integer) of that element in 'elem', then that element's parent (element) with the default being _None_. Those two should always be in the list: whatever comes after are children (element) of that key. For example:
```
tier1.d_elem = {seg10:[0,None,seg20],seg11:[1,None,seg23,seg24],...}
```
An element can only have one parent but can have as many children as it wants. Ideally the user should never have to call 'd_elem' directly: methods are in place to use it while ensuring it remains consistent at all time.

Note that 'Conteneur' has another property called 'struct'. Take every Segment 'seg1' in 'tier1', that is every element of 'tier1.elem': each of those Segments has 'tier1' stored in 'seg1.struct'. This is for easy navigation throughout the Corflow structure, so a user can access the Tier from a Segment, etc. 
```
Conteneur
    .name
    .start .end .content
    .elem .d_elem .struct
    .metadata
```

# 3. Metadata <a name="meta"></a>

The base class 'Conteneur' has two last properties: 'name' (string) and 'metadata' (dictionary). Technically 'name' is metadata, that is anything beyond chains of characters between two time codes; but it is frequently used for operations, if only for the file's name, and so is stored separately.

The 'metadata' dictionary has a complex structure. Simply put, metadata is the hardest information to track and convert, and so Corflow gave up trying.

Therefore, metadata is divided, with each (sub)division being a key (string) of 'metadata', with the value being another dictionary. A division corresponds to the format's name, to hopefully never cause conflict: the 'praat' division, if Praat had metadata, would contain metadata from a Praat (.TextGrid) file. Three keys are reserved, that is, used by import/export scripts:
* 'omni': any metadata hopefully shared by all formats
* 'tech': any metadata for technical operations within Corflow
* 'speakers': a special division for the transcription's speakers
Each division as said stores a dictionary dict<str:list<str>>, with keys being strings and values being a list of strings, as the same key can have more than one value (multiple names, etc.). This is true for 'omni' and generally for 'tech', and imports will generally store metadata that way too, even if it means not parsing it when it would require more complex structures. Import-exports of the same format are built to read that unparsed information and reconstitute a carbon copy of the metadata, but any export to another format will rely solely on 'omni'. 

The 'speakers' division is particular, in that it contains speaker names as keys and for each key a dictionary value with the actual metadata for that speaker, again of type dict<str:list<str>>. One exception exists however: the 'tiers' key has a list of tiers (element) as value, to keep track of which tiers belong to that speaker.
```
for spk,d_vals in trans.metadata['speakers'].items():
    print(d_vals.get('name'))
for spk,d_vals in trans.iterMeta('speakers'):
    print(d_vals.get('name'))
```
So for example a transcription's language might be stored in 'trans.metadata['omni']['lang']'. Note that, like 'd_elem', the user isn't meant to use 'metadata' directly: methods are provided to do so, like 'iterMeta()'. 

It cannot be stressed enough that metadata remains a thorn in file conversion. Not only do formats share different metadata with different complexity but users might also use those fields in unpredictable ways. Corflow will only copy the raw metadata for a given format, try and derive a minimal set of 'omni' values and either paste the raw metadata if the format doesn't change on export, or rely solely on 'omni' from there on. Users should parse format metadata at their own risk.

# 4. Limits of the model <a name="limit"></a>

If this wasn't made clear, a core weakness of Corflow is handling metadata. Only through extensive user manipulation can some metadata, like Elan/Exmaralda dictionaries, be made evailable internally or for export in another format. However, other limits exist.

Multi-level annotation (like Analec or MMAX2), for example, has no hard-coded structure in place and would have to rely on a 'metadata' subdivision, despite being technically data (an annotation tier). Essentially, Corflow started with Praat, hence the tier structure, then adapted to Elan, Transcriber and Exmaralda, hence the parenting structure, but none of those are adapted to an annotation unit attached to different sets of words or overlapping units (like syntagms). If an MMAX2 project can't be converted cleanly into an Elan file, Corflow becomes clueless.

The model is also fairly permissive, which can allow for a series of errors to occur. 

Nothing constrains Segment ordering: in other words, Segments can overlap, have gaps, inverted start/end time codes or simply be in disorder:
```
seg1: 12.178,12.403, "je"
seg2: 12.403,11.06, "suis"
seg3: -1.,-1., "complètement"
seg4: 8.333,12.202, "perdu"
```
Corflow will import whatever information is in the file, no matter how broken, and will let the user break it further. While a few methods exist to try and clean that mess, eventually the input is too unpredictable and users should build their own solutions. Do keep in mind, however, that Corflow assumes and expects, for its own methods, the Segments to be ordered by time codes, without overlap. This is particularly critical when using methods such as 'getTime()'.

Finally, while Corflow has been used extensively on three different corpora, this is far from covering every possible case. Unexpected situations might cause unforeseen errors. Do not confuse those with errors caused by the input (meta)data. Currently (08.23.2022) Corflow offers no custom error message, making the task even harder.