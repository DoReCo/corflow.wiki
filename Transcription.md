Corflow uses a model that, by legacy, is called 'Transcription', contained in 'Transcription.py'. That file contains five classes:

* [Conteneur](https://github.com/DoReCo/corflow/wiki/Conteneur)

* [Corpus](https://github.com/DoReCo/corflow/wiki/Corpus)

* [Transcription](https://github.com/DoReCo/corflow/wiki/Transcription)

* [Tier](https://github.com/DoReCo/corflow/wiki/Tier)

* [Segment](https://github.com/DoReCo/corflow/wiki/Segment)

We'll talk here more generally about how the information is structured (Section 1), then focus on the data (Section 2) and the metadata (Section 3) with a discussion on the limits of that model (Section 4).

# 1. Structure <a name="struct"></a>

Oral corpus linguistics requires time-aligned text: the transcription of recordings with each transcribed part matching a span of sound. This means that the minimal unit, called here a 'Segment', is a chain of characters (string) with two time codes (float). 

A list of such Segments can transcribe a whole recording, but if there are more than one speaker, or if annotations are added, etc., more layers of Segments will be needed. Each such layer is a 'Tier', with each tier having its own set of Segments. The set of Tiers in turn will constitute a 'Transcription' (a technical term, since it can also contain annotations, etc.). Finally, a set of Transcriptions will constitute a 'Corpus' (again, a purely technical term). 

Corpus > Transcription > Tier > Segment

A corpus is a list of Transcriptions; a Transcription a list of Tiers; a Tier a list of Segments. They all derive from the base class 'Conteneur' (from the French _container_). 

# 2. Data <a name="data"></a>

The base class 'Conteneur' has three properties: 'start' (float), 'end' (float) and 'content' (string). Those are the time codes and content. The latter should only be relevant for Segments while Tiers and Transcriptions have use for start and end time codes, to match that of the recording.

'Conteneur' also has an 'elem' (list) property meant to store a set of elements: Tiers for a Transcription, Segments for a Tier, etc. 'elem' should be irrelevant to Segments. The index a given element occupies in that list is stored separately, in the 'd_elem' (dict) property explained below.

Due to earlier versions, that data has a hard-coded structure called here 'parenting'. It is essentially a relation between Tiers, where one subordinates another.
```
tier1,tier2 = trans.elem[0],trans.elem[1]
tier2.setParent(tier1)
for seg2 in tier2:
    seg1 = trans.getTime(seg2.start,tier1)
    seg2.setParent(seg1)

tier1.setChildTime()
```
Say you have two tiers with 'tier1' being a set of words and 'tier2' being their syntactic categories (Part-of-Speech): we'll want for 'tier1' to be the _parent_ of 'tier2', conversely 'tier2' to be the _child_ of 'tier1'. In turn, this creates the expectation that sub-elements (here Segments) will also be parented, hence the _for_ loop so that each 'seg2' gets parented to a 'seg1'. (Note that each parenting is done separately, as no safe method can exist.)

That structure is stored in the 'd_elem' property: that dictionary has element instances (here Segments) as keys and a list as values. Each list starts with the index (integer) of that element in 'elem', then that element's parent (element) with the default being _None_. Those two should always be in the list: whatever comes after are children (element) of that key. For example:
```
tier1.d_elem = {seg10:[0,None,seg20],seg11:[1,None,seg23,seg24],...}
```
An element can only have one parent but can have as many children as it wants. Ideally the user should never have to call 'd_elem' directly: methods are in place to use it while ensuring it remains consistent at all time.

# 3. Metadata <a name="meta"></a>

[wip]