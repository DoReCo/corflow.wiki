The 'Conteneur' class of the Corflow package is a base class not meant to be used by itself, but from which are derived all the actual classes instanced for corflow's use. It contains a flurry of methods on which sub-classes rely.

# 1. Properties <a name="prop"></a>

**1.1. name** <a name="prop_name"></a>

(string) The object's name. This is a technical information, easily overwritten (for [segments](https://github.com/DoReCo/corflow/wiki/Segment) especially), that shouldn't be considered as significant metadata: if a name is considered as metadata, it should be added to the 'metadata' dictionary. 
```
trans.metadata['omni']['name'] = trans.name = trans_name
```

**1.2. start/end** <a name="prop_time"></a>

(float) The object's start and end time: temporal boundaries to align it to an audio/video recording. If no time code is available, by convention it is defaulted to -1. (as the alignment can't be lower than 0.).

**1.3. content** <a name="prop_cont"></a>

(string) The object's content: the text aligned to the audio/video recording. This should only be relevant for [segments](https://github.com/DoReCo/corflow/wiki/Segment).

**1.4. elem** <a name="prop_el"></a>

(list<object>) A list of objects: the segments of a [tier](https://github.com/DoReCo/corflow/wiki/Tier), the tiers of a [transcription](https://github.com/DoReCo/corflow/wiki/Transcription), etc. Segments are expected to be temporally ordered (by start/end properties).

Due to 'd_elem', elements should not be added, moved or removed directly.

**1.5. d_elem** <a name="prop_del"></a>

(dict<object:list<integer,objects>>) A dictionary containing for each object in 'elem' its position in 'elem' (integer), its parent object (object) and its children (objects). This is a technical property that should not be called directly. 

Due to this property, removing elements can take time: when removing many elements, it might be faster to make an empty copy and fill it with all the elements to be kept:
```
cop = self.copy(empty=True) # make an empty copy
for el in self:
    if el.start > 100.:     # stop at temporal boundary '100.'
        break
    cop.add(-1,el)          # add a copy of the element
self.elem = cop.elem; self.d_elem = cop.d_elem # overwrite
```
Rather than remove all elements above '100.', for example, it might be faster to add all elements under that threshold.

**1.6. struct** <a name="prop_struct"</a>

(object) The object's container, if that object is an element of another object, appearing in that other object's 'elem' list. If no such object exists, 'struct' == None.

**1.7. metadata** <a name="prop_meta"></a>

(dict<str:dict<str:str>>) The object's metadata: a dictionary containing any information beyond time-aligned text. 

Due to the complexity of handling metadata, that dictionary is subdivided into a dictionary of dictionaries: the first set of keys gives the subdivision. By convention 'omni' is shared by all formats, 'tech' is reserved for operations internal to the Corflow package and 'speakers' is a special set of metadata for the speakers that requires yet one more layer of dictionaries (one for each speaker).

By convention the metadata itself should be a single layer of 'key:value', both of type 'string'. Format-specific subdivisions can be more complex but, ideally and especially for import functions, it should be as predictable as possible and therefore try to remain that simple.