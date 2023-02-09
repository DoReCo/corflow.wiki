**Corflow** is a Python package for oral corpus linguistics, aimed at file conversion / manipulation. 

It started around 2015 to anonymize and convert files for the [OFROM](www11.unine.ch) corpus (at Neuchatel, Switzerland). Initially in C++, it was reworked between 2016-9 in the ANR-DFG [SegCor](segcor.cnrs.fr) project (at Orleans, France) and translated in Python. This was version 1, named 'multitool'. Version 2 was developped around 2019 within the ANR-DFG [DoReCo](doreco.info) project (at Lyon, France). Version 3, renamed 'corflow', started around late 2021 and only became stable enough for release by mid-2022.

Corflow follows the same Swiss-army knife logic as [Pepper](https://corpus-tools.org/pepper/), with three parts:
* [Import](https://github.com/DoReCo/corflow/wiki/Import)
* [Operation](https://github.com/DoReCo/corflow/wiki/Operation) [wip]
* [Export](https://github.com/DoReCo/corflow/wiki/Export) [wip]

The two differences with Pepper are the language (Pepper is in Java) and the data model, with Pepper's [Salt](https://corpus-tools.org/salt/) model being universal while Corflow's [Transcription](https://github.com/DoReCo/corflow/wiki/Transcription) is more restricted. (Also, the available imports/exports diverge.)

Corflow is targeted at linguists with basic programming skills. The objective is for them to not only be able to easily use this package but also access, understand and edit the source code according to their own needs. Corflow should be seen as a base toolbox to build with, not a solution keys-in-hands: the latter is suicidal in the jungle of corpus linguistics.

Last updated on 08.23.2022.