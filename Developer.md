# Developer Notes

Extra information for those who may wish to play with the source.

## Command Line Arguments
The program does support two command line options, both of which are aimed at development use and not needed for normal operation.

| Short | Long Name | Description                                                                                                                                       |
|:-----:|:---------:|---------------------------------------------------------------------------------------------------------------------------------------------------|
| -d    | -debug    | Outputs the selected bindings data as an XML file                                                                                                 |
| -p    | -profiles | Space delimited list (e.g. `-p 0 2 5`) of profiles to select by number, starting at 0. Only useful if you are running the program multiple times. |


## Developer Utility
Included in the source code (but not the releases) is the developer utility `FSProfiles.Builder`, which allows adding new menu items
to the `KnownBindings.xml` file. This file is used to generate the bindings report, by supplying the mapping between the `Controls Options`
list and the action bindings recorded against controller inputs.

From time to time, Asobo adds additional control options, so this program is used to build a new `KnownBindings.xml` file.
To use the utility (once built). Add new menu options to the `FS2020 Options.csv` file, then run the utility.
