The 'Conteneur' class of the Corflow package is a base class not meant to be used by itself, but from which are derived all the actual classes instanced for corflow's use. It contains a flurry of methods on which sub-classes rely.

1. [Properties](#prop)

* [name](#prop_name) - [start/end](#prop_time) - [content](#prop_cont) - [elem](#prop_el) - [d_elem](#prop_del) - [struct](#prop_struct) - [metadata](#prop_meta)

2. [Methods](#met)

**a. technicals**

* [\_\_bool\_\_](#met_bool) - [\_\_len\_\_](#met_len) - [\_\_iter\_\_](#met_iter1) - [iter](#met_iter2) - [_decimal](#met_decimal) - [_split](#met_split)

**b. metadata**

[meta](#met_meta) - [checkMeta](#met_chmeta) - [setMeta](#met_setmeta) - [getMetaGroup](#met_metagroup) - [iterMeta](#met_itermeta)

**c. speakers**

[getSpk](#met_getspk) - [addSpk](#met_addspk) - [setSpk](#met_setspk) - [remSpk](#met_remspk)

**d. parenting**

[index](#met_index) - [parent](#met_parent)

# 1. Properties <a name="prop"></a>
* [\_\_bool\_\_](#met_bool) - [\_\_len\_\_](#met_len) - [\_\_iter\_\_](#met_iter1) - [iter](#met_iter2) - [_decimal](#met_decimal) - [_split](#met_split) - [meta](#met_meta) - [checkMeta](#met_chmeta) - [setMeta](#met_setmeta) - [getMetaGroup](#met_metagroup) - [iterMeta](#met_itermeta) - [getSpk](#met_getspk) - [addSpk](#met_addspk) - [setSpk](#met_setspk) - [remSpk](#met_remspk) - [index](#met_index) - [parent](#met_parent)

## 1.1. name <a name="prop_name"></a>

(string) The object's name. This is a technical information, easily overwritten (for [segments](https://github.com/DoReCo/corflow/wiki/Segment) especially), that shouldn't be considered as significant metadata: if a name is considered as metadata, it should be added to the 'metadata' dictionary. 
```
trans.metadata['omni']['name'] = trans.name = trans_name
```

## 1.2. start/end <a name="prop_time"></a>

(float) The object's start and end time: temporal boundaries to align it to an audio/video recording. If no time code is available, by convention it is defaulted to -1. (as the alignment can't be lower than 0.).

## 1.3. content <a name="prop_cont"></a>

(string) The object's content: the text aligned to the audio/video recording. This should only be relevant for [segments](https://github.com/DoReCo/corflow/wiki/Segment).

## 1.4. elem <a name="prop_el"></a>

(list<object>) A list of objects: the segments of a [tier](https://github.com/DoReCo/corflow/wiki/Tier), the tiers of a [transcription](https://github.com/DoReCo/corflow/wiki/Transcription), etc. Segments are expected to be temporally ordered (by start/end properties). Due to 'd_elem', elements should not be added, moved or removed directly.

## 1.5. d_elem <a name="prop_del"></a>

(dict<object:list<integer,objects>>) A dictionary containing for each object in 'elem' its position in 'elem' (integer), its parent object (object) and its children (objects). This is a technical property that should not be called directly. Due to this property, removing elements can take time: when removing many elements, it might be faster to make an empty copy and fill it with all the elements to be kept:
```
cop = self.copy(empty=True) # make an empty copy
for el in self:
    if el.start > 100.:     # stop at temporal boundary '100.'
        break
    cop.add(-1,el)          # add a copy of the element
self.elem = cop.elem; self.d_elem = cop.d_elem # overwrite
```
Rather than remove all elements above '100.', for example, it might be faster to add all elements under that threshold.

## 1.6. struct <a name="prop_struct"></a>

(object) The object's container, if that object is an element of another object, appearing in that other object's 'elem' list. If no such object exists, 'struct' == None.

## 1.7. metadata <a name="prop_meta"></a>

(dict<str:dict<str:list<str>>>) The object's metadata: a dictionary containing any information beyond time-aligned text. 

Due to the complexity of handling metadata, that dictionary is subdivided into a dictionary of dictionaries: the first set of keys gives the subdivision. By convention 'omni' is shared by all formats, 'tech' is reserved for operations internal to the Corflow package and 'speakers' is a special set of metadata for the speakers that requires yet one more layer of dictionaries (one for each speaker). Within a subdivision, each metadata has a key/name and a number of values stored in a list: str:list<str>. Usually only the first value matters. Format-specific subdivisions can differ from this convention but should if possible follow it.

# 2. Methods <a name="met"></a>

* [\_\_bool\_\_](#met_bool) - [\_\_len\_\_](#met_len) - [\_\_iter\_\_](#met_iter1) - [iter](#met_iter2) - [_decimal](#met_decimal) - [_split](#met_split) - [meta](#met_meta) - [checkMeta](#met_chmeta) - [setMeta](#met_setmeta)

Note that this is not an exhaustive list. Functions preceded by "_" are technical, for internal use, and not meant to be called by users.

## 2.1. \_\_bool\_\_ <a name="met_bool"></a>

Arguments: None

Returns: 

* (boolean) Checks whether the object has elements in 'elem', /!\ not whether the object exists.

## 2.2. \_\_len\_\_ <a name="met_len"></a>

Arguments: None

Returns: 

* (integer) Returns the length of the 'elem' list.

## 2.3. \_\_iter\_\_ <a name="met_iter1"></a>

Arguments: None

Returns: 

* (generator) Iterates over each element of 'elem'.

## 2.4. iter <a name="met_iter2"></a>

Arguments: None

Returns: 

* (generator) Like '\_\_iter\_\_' but returns a tuple <element's name, element's index, element>.

## 2.5. _decimal <a name="met_decimal"></a>

Arguments: 

* num:    (float) a number
* dec:    (integer) the number of decimals

Returns: 

* (float) Converts the float to a string, then the string to a float to limit its number of decimals.

## 2.6. _split <a name="met_split"></a>

Arguments:

* l_el:    (list<object>) a list of elements
* pel:     (object/tuple<float>) overloaded, an object or a pair of floats
* dec:     (integer) default '4', number of decimals

Returns: 

* (None) distributes pel's time codes proportionally among each element of 'l_el'.
```
l_el,pel = [seg1,seg2,seg3,seg4],(4.,8.)
self._split(l_el,pel)
l_el[1].start # 5.0
```
Note: calls '_decimal' if 'dec' >= 0.

## 2.7. meta <a name="met_meta"></a>

Arguments: 

* key:      (string) The metadata's key/name
* div:      (string) The metadata subdivision (default "omni")
* ch_list   (boolean) Whether to return all values (default 'False')
* empty     (?) Default value to return (default string "")

Returns:

* (string) Returns the value(s) of the metadata.

Note: since multiple metadata can share the same name (for example a list of languages or of audio files), metadata values are stored in a list. By default only the first value is retrieved but 'ch_list' lets the user get all values. 'Empty' is returned if no value was found; if 'ch_list' is true, then that default value is added to the list wherever a value is False (like an empty string).

Note: another method 'getMeta' does exactly the same thing.

## 2.8. checkMeta <a name="met_chmeta"></a>

Arguments: 

* key:      (str) The metadata's key/name
* val:      (str) A value to verify (default "")
* div:      (str) The metadata subdivision (default "omni")
* struct:   (object) The object whose metadata should be checked (default None)

Returns:

* (boolean) Whether the metadata exists.

Note: if no 'val' is provided, only the existence of 'div' and 'key' are checked; otherwise 'val' must be in the list of values for that key.

Note: if no 'struct' is provided, it defaults to None, which means 'self'.

## 2.9. setMeta <a name="met_setmeta"></a>

Arguments: 

* key:    (str) The metadata's key/name
* val:    (str) The metadata's value
* div:    (str) The subdivision to use (default "omni")
* i:      (integer) The value's index (default 0)

Returns: (None) Adds the metadata to 'metadata', in the given subdivision.
```
trans.setMeta("version","1.4.32","tech")
trans.meta("version","tech") # 1.4.32
trans.metadata['tech']['version'][0] # same
```
Note: If subdivision/key doesn't exist, it creates it. If values are already there by default it prepends (index 0), so that the newest value is always accessed by 'meta()'.

## 2.10. getMetaGroup (deprecated) <a name="met_metagroup"></a>

Arguments:

* group:    (string) A key identifier for the metadata group, within a subdivision (default "spk")
* div:      (string) The metadata's subdivision (default "omni")
* sym:      (string) A symbol to separate the 'group' from the rest of the key (default "_")

Returns:    (dictionary) Part of a subdivision by dividing a key into 'group-sym-key".

Note: This was an attempt at solving the 'speaker' metadata, but was eventually abandoned.

## 2.11. iterMeta <a name="met_itermeta"></a>

Arguments:

* div:     (str) The metadata's subdivision (default "omni")
* ch_list  (boolean) Whether to return a list or the first value (default False)

Returns:   (generator) Iterates over all metadata of all or a given subdivision.

## 2.12. getSpk <a name="met_getspk"></a>

Arguments:

* div:     (string) The metadata's subdivision (default "speakers")
* key:     (string) The tier metadata's key (default "speaker")
* el:      (string) The metadata's key for tier objects values (default "tiers")

Returns: (dictionary) All speakers' metadata, with the speaker's name as key and their metadata as a dictionary for value; that metadata includes all tiers associated to that speaker in the 'el' (see arguments) key. 

Note: There is not yet a method to retrieve a single speaker. 

Note: If 'key' is provided, the method will update the dict' of speakers according to tier metadata. Otherwise it will update the 'el' key's values according to tier metadata. Either way it tries to maintain coherence between the speakers and the tier metadata.

## 2.13. addSpk <a name="met_addspk"></a>

Arguments:

* spk      (string) The speaker's name/key
* d_vals   (dictionary) That speaker's metadata to be added (default {})
* div:     (string) The metadata's subdivision (default "speakers")
* key:     (string) The tier metadata's key (default "speaker")
* el:      (string) The metadata's key for tier objects values (default "tiers")

Returns:   (dictionary) That speaker's metadata.

Note: It will add 'spk' as a key in the metadata's 'div' subdivision. If 'd_vals' is empty, it will at least add 'name' as key with 'spk' as the value.

Note: The method also checks tier metadata and will attribute tiers to that speaker accordingly.

## 2.14. setSpk <a name="met_setspk"></a>

Arguments:

* spk:     (string) The speaker's name/key
* k:       (string) The metadata's key
* v:       (string) The metadata's value
* div:     (string) The metadata's subdivision (default "speakers")
* key:     (string) The tier metadata's key (default "speaker")
* el:      (string) The metadata's key for tier objects values (default "tiers")

Returns:   (dictionary) That speaker's metadata.

Note: Adds the key-value pair to that speaker's metadata by calling 'addSpk()'.

## 2.15. remSpk <a name="met_remspk"></a>

Arguments:

* spk:     (string) The speaker's name/key
* div:     (string) The metadata's subdivision (default "speakers")
* key:     (string) The tier metadata's key (default "speaker")
* el:      (string) The metadata's key for tier objects values (default "tiers")

Returns:   (None) Removes a speaker from the metadata's subdivision.

## 2.16. index <a name="met_index"></a>

Arguments: None

Returns: (integer) The object's index in the 'elem' list of the object containing it. Returns -1 if no index exists.

Note: Checks whether the retrieved index is valid. Updates that index in 'd_elem' if need be.

## 2.17. parent <a name="met_parent"></a>

Arguments: 

* det:     (boolean) Whether to return (if True) a full reference (name,index,object) or (if False) just the object (default False)

Returns:   (object) That object's parent.

Note: The parent isn't the object that contains it but another object it is assumed subordinated to, like an annotation to a token.

WORK_IN_PROGRESS