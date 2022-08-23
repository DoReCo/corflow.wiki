Corflow uses a model that, by legacy, is called 'Transcription', contained in 'Transcription.py'. That file contains five classes:

* [Conteneur](https://github.com/DoReCo/corflow/wiki/Conteneur)

* [Corpus](https://github.com/DoReCo/corflow/wiki/Corpus)

* [Transcription](https://github.com/DoReCo/corflow/wiki/Transcription)

* [Tier](https://github.com/DoReCo/corflow/wiki/Tier)

* [Segment](https://github.com/DoReCo/corflow/wiki/Segment)

We'll talk here more generally about how the information is structured (Section 1), then focus on the data (Section 2) and the metadata (Section 3) with a discussion on the limits of that model (Section 4).
```
[1. Structure](#struct)
[2. Data](#data)
[3. Metadata](#meta)
[4. Limits](#limit)
```
# 1. Structure <a name="struct"></a>

Oral corpus linguistics requires time-aligned text: the transcription of recordings with each transcribed part matching a span of sound. This means that the minimal unit, called here a 'Segment', is a chain of characters (string) with two time codes (float). 

A list of such Segments can transcribe a whole recording, but if there are more than one speaker, or if annotations are added, etc., more layers of Segments will be needed. Each such layer is a 'Tier', with each tier having its own set of Segments. The set of Tiers in turn will constitute a 'Transcription' (a technical term, since it can also contain annotations, etc.). Finally, a set of Transcriptions will constitute a 'Corpus' (again, a purely technical term). 

Corpus > Transcription > Tier > Segment

A corpus is a list of Transcriptions; a Transcription a list of Tiers; a Tier a list of Segments. They all derive from the base class 'Conteneur' (from the French _container_). 

# 2. Data <a name="data"></a>

[wip]