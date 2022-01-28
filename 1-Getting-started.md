# AHRI standard production datasets

For the `ahri` library to work, you will need to request five standard
production datasets from the [AHRI Data
Centre](https://www.ahri.org/research/#research-department). For the
2020 release cycle, these standard production datasets are called:

-   RD05-99 ACDIS HIV All.dta

-   SurveillanceEpisodes.dta

-   RD03-99 ACDIS WGH ALL.dta

-   RD04-99 ACDIS MGH ALL.dta

-   RD01-03 ACDIS BoundedStructures.dta

## Folder structure

AHRI releases updates of the standard production .dta datasets annually,
so it is important to agree on a common folder structure. A suggested
folder structure is to create a root folder with subfolders for the
release year. For example, the path to my root folder is
`C:\Users\alainv\AHRI_Data`, and the folder structure looks like:

    AHRI_Data
    |
    |--- 2018
    |     RD05-99 ACDIS HIV All.dta
    |     SurveillanceEpisodesExtended.dta
    |     RD03-99 ACDIS WGH ALL.dta
    |     RD04-99 ACDIS MGH ALL.dta
    |     RD01-03 ACDIS BoundedStructures.dta      
    |---2019
    |     RD05-99 ACDIS HIV All.dta
    |     SurveillanceEpisodesExtended.dta
    |     RD03-99 ACDIS WGH ALL.dta
    |     RD04-99 ACDIS MGH ALL.dta
    |     RD01-03 ACDIS BoundedStructures.dta      
    |---2020
    |     RD05-99 ACDIS HIV All.dta
    |     SurveillanceEpisodes.dta
    |     RD03-99 ACDIS WGH ALL.dta
    |     RD04-99 ACDIS MGH ALL.dta
    |     RD01-03 ACDIS BoundedStructures.dta      

So folder 2020 holds the datasets from the 2020 release year. Please
make sure you are putting the datasets in the proper release year
folder.

## Install the library

The `ahri` library is in development, and can be downloaded from GitHub:
<https://github.com/vando026/ahri_py>. First install the `remotes`
package and then run the following in the R console.

# Setting the file paths

## The SetFiles class

The first thing to do is set the file paths to the AHRI datasets. We use
the `SetFiles` class for this purpose, which is required. In this
example, I point `getFiles` to the 2020 release cycle.

You can inspect the file paths by printing them out:

## Changing to different release versions

Since the standard production .dta names should be consistent, the only
parameter that needs to be changed is the folder path. Thus, to call in
the .dta datasets from the 2019 release cycle, I would do:

Each time you start a new `R` session, the `ahri` library will prompt
you to do `getFiles`. It makes sense to have to manually do `getFiles`
each time, since there is no way to guess which data folder you want for
a given project.

`setFiles` also has capabilities for changing the file names, but choose
to do this only if you know what you are doing.
