
For how to "install" (e.g clone), see the [README of schc-hackathon](https://github.com/openschc/schc-hackathon/blob/hackathon103/README.md).

The following repositories are used for the Hackathon (additional, non-used, code is listed in this [wiki page](https://github.com/openschc/doc/wiki/External-Ressources--(Code))) . For simplicity, they have all been put back in the ```openschc```
organization.

| Repository | Default Branch | Content | How to use |
| ---------- | -------------- | ------- | ----------- |
| [schc-hackathon](https://github.com/openschc/schc-hackathon) | hackathon103 | Meta-repository | See README (e.g. ``make``) _XXX to be updated_ |  
| [openschc](https://github.com/openschc/openschc) | hackathon103 | Mostly empty for now | _can be automatically cloned from `schc-hackathon`_ | 
| [micropython](https://github.com/openschc/micropython) | hackathon103 | Clone of `micropython` repository | _can be automatically cloned from `schc-hackathon` Makefile_ | 
| [micropython-lib](https://github.com/openschc/micropython-lib) | hackathon103 | Clone of `micropython-lib` repository | _can be automatically cloned from `schc-hackathon` Makefile_  | 
| schc-test | the last used, is a [merge of branches](https://github.com/adjih/schc-test/tree/hackathon103) before Hackathon 103  | Soichi's code, basis of previous hackathons 101, 102 |  Now merged `openschc` in branch hackathon103 in subdirectory [``openschc/src/schctest``](https://github.com/openschc/openschc/tree/hackathon103/src/schctest) |



***

## Directory tree

After following the [README of schc-hackathon](https://github.com/openschc/schc-hackathon/blob/hackathon103/README.md), the directory structure should be as follows (copied from that README):

|Repository | Content/Purpose |
|-|-|
|schc-hackathon | meta-repository|
|schc-hackathon/openschc | where `openschc` is straighforwardly cloned |
|schc-hackathon/openschc/src | where **code for the "new" openschc will be put** |
|schc-hackathon/openschc/src/schctest | where there is a full copy of **the last version of [schc-test](https://github.com/tanupoo/schc-test)** before hackathon103 with submodules |
|schc-hackathon/micropython | where `micropython` is straighforwardly cloned |
|schc-hackathon/micropython-lib | where `micropython-lib` is straighforwardly cloned |

***

Extra repositories 

| Repository | Default Branch | Content | How to use |
| ---------- | -------------- | ------- | ----------- |
| doc | | | |
