# Software Operation

## General Operation:
* Transformer has been overhauled.
  * The service now takes excel files.
  * Conversion is handled by a java application included with this service
* Transformer uses sqlite and comes with a simple setup script.
* The default login is admin:admin.
* The admin user may create logins and assign admin designations.
* The service allows multiple users to be logged in with each users own working space.
* All temp space is cleared upon service exit.
* A hash of mods tag associations are definable per user and saved to the database.
* User may reset tags to get new tag definitions and reset default associations

## Limitations
* Only the list of defined MODS tags listed in the MODS mapping are available to use.
* New tags will have to be defined and programmed.

## Transformation Process:
* An Excel file is sent to the service
* The file is converted into an XML format
* Each `<row>` element of this converted file will generate a new XML file in MODS format.
* Each XML file will be validated against the mods schema.
* A collection will be created and stored in a zip file and posted to the GUI.
* A list of errors are generated when there are problems and populated to the GUI.
