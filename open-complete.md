This is related to https://github.com/Ixox/preenFM2/issues/1 but is probaby updated more often.

Looks like an awesome project (found it via http://audiocookbook.org/the-most-powerful-tiny-fm-synth-preenfm2/). 

however, there is an issue. this repo contains the sourcecode, but what is missing is

* user manual (now separate at http://ixox.fr/preenfm2/manual/, but in fact intimately linked to the firmware!!! imagine you add a feature to the firmware... you would also have to add changes to the manual! and in an ideal world, all those changes are done on a branch...)
* PCB (manual, diagrams, ..., now at https://docs.google.com/spreadsheets/d/1Xt8gQqbJvMSSZ3lOPazCrE3Qu6qT4qbJweNDEm-yr78/edit#gid=0, and http://ixox.fr/preenfm2/build-it/thebuild/, rather linked to the firmware, no? just imagine you replace a encoder knob with more capabilities - it is likely the software would have to be updated too!)
* build manual (now at http://ixox.fr/preenfm2/build-it/, not so linked with the sourcecode, but linked to the PCB, right? and think of the knob that changed... this must also be mentioned in the build manual, right? and I just discover the [P3 change](http://ixox.fr/forum/index.php?topic=69166.msg71603#msg71603), that will have to be documented somewhere, right!)
* pictures (https://www.facebook.com/PreenFM/photos/)

and maybe also
* alternative banks (http://ixox.fr/preenfm2/download/)
* case design files (with branches containing variants, such as the [Eurorack](http://ixox.fr/forum/index.php?topic=69166.0) one for example )
* links to interesting sites, such as https://www.youtube.com/watch?v=ZzsBu9vx98Q (which you should put in a playlist, so you can collect all related videos and link to it!)
* FAQ (presently at http://ixox.fr/forum/index.php?topic=63377.0, could easily be a Markdown file that can - again - be shared and updated by everyone!)
* the editor!
* home page http://ixox.fr/preenfm2/
* Forum page http://ixox.fr/forum/index.php
* mouser cart - http://ixox.fr/preenfm2/build-it/thebuild/

and maybe also the compiled artefacts (that are now on http://ixox.fr/preenfm2/download/)! this is undoubtedly open for discussion, as derived artefacts don't really belong in a repo for various reasons; but while you're at concentrating everything, and because the binaries are not that big, why not version them too? then you don't need to update the preenFM2 site or use Dropbox (gah!) any more. (and BTW - there is only one firmware binary, called `pfm2` or even `pfm`, no need to add version numbers!).

and it doesn't matter that soft- and hardware might be designed by several people, the end result is one object that has a history, revisions, of various artefacts that evolve together! those different people should clone the repo and contribute as necessary.

also, by versioning everything, anyone trying to track updates only needs to perform a pull, and presto! (s)he can immediately see everything that has changed since whenever (s)he last made a pull, without having to search on http://ixox.fr/preenfm2/ to find out what changed (and probably miss things): manuals, firmware, ...

now imagine you want to make version 3... new PCB, new firmware, maybe a slightly different case.... you likely won't start from scratch, but tweak a version 2 system (maybe a lot, yet...), right? maybe versions will share code? imagine that someone finds a bug in a model 3, and that bug also appears in model 2, and the correction is almost the same in all models? you will have to juggle with branches, but all information is centralised in **one repo**. if those were in different repos, owners of different models might not be aware of issues that might be common to all models...
just by looking at your model PreenFM1, I can see version 2 is an evolution (even if much changed), so it belongs in the same project! and a new project would start off as a branch... because your version 2 might continue to evolve long after you've given up on it, think of the owners of a v2 that still want to contribute with forked code... imagine they find things that could also apply to newer versions...

here is another example that everything should live in one repo: http://ixox.fr/forum/index.php?topic=69166.msg71614#msg71614

*edit added: meanwhile I discover that [you are a SW engineer](http://ixox.fr/preenfm2/credit/), so I don't need to explain in so much details...*

notes to self:
* encode the entire manual and push