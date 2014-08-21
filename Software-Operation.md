# Software Operation

General Operation:
------------------
  * Transformer has been overhauled.
    * The service now takes excel files.
    * Conversion is handled by a java application included with this service
  * Transformer uses sqlite and comes with a simple setup script.
  * The default login is admin:admin.
  * The admin user may create logins and assign admin designations.
  * The service allows multiple users to be logged in with each users own working space.
  * All temp space is cleared upon service exit.
  * User may reset tags to get new tag definitions and reset default associations
