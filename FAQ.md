# FAQ

## Template File Explained
### The template is a good starting point
* Red columns are required and blue are repeatable
  * Other columns may be repeatable but probably not necessary
  * Only one name primary in mods
  * Mods validation will tell you if you created a problem, so experiment.
* Due to heuristic obstacles some columns need to follow others
  * `name-personal-primary-date` must follow `name-personal-primary`
* Red columns are typically top-level and required elements found in mods
  * `filename` is not mods but required for naming the transformations

## MODS Explained
MODS is a schema for describing a resource such as a book, photograph, digital object or any number of items.
Any particular xml file that adheres to the mods schema can be loaded into an online catalog or library that is capable of processing that file.
### MODS has rules
* There are several top level elements.
  * Some can be repeated. ex `<titleInfo>`
  * Some cannot. ex `<originInfo>`
* There is a whole bunch of rules in fact.
  * [MODS specifics](http://www.loc.gov/standards/mods/userguide/generalapp.html)
