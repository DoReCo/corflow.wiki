The 'Conteneur' class of the Corflow package is a base class not meant to be used by itself, but from which are derived all the actual classes instanced for corflow's use. It contains a flurry of methods on which sub-classes rely.

# 1. Properties <a name="prop"></a>

**1.1. name** <a name="prop_name"></a>

(string) The object's name. This is a technical information, easily overwritten (for [segments](https://github.com/DoReCo/corflow/wiki/Segment) especially), that shouldn't be considered as significant metadata: if a name is considered as metadata, it should be added to the 'metadata' dictionary. 
```
trans.metadata['omni']['name'] = trans.name = trans_name
```

**1.2. start/end** <a name="prop_time"></a>

(float) The object's start and end time: temporal boundaries to align it to an audio/video recording. 