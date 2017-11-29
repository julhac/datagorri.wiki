The modeler is used to inspect a website's structure and to define the contents in which the user is interested in. The result of this is a page model that can be used for multiple website that share a similar page structure.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/modeler.png|alt=The modeler]]
The following describes the individual parts of the scraper and their usage.

## URL bar
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/urlbar.png|alt=URL bar]]
Insert here the URL of the website from which the page model should be created and press the "START" button to analyse the page and to display the tables of the respective website.

## Table view
After starting the modeler, the tables are displayed that are not placed within other ones. First only very basic information is visible like the consecutive numbering and table headers if available. On the right hand side is also a check button next to the "Repetitive" label. By ticking it, the user can define whether the table is repetitive or not. Tables 1 and 2 describe both types of tables.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/tableview.png|alt=Table view]]
After defining the type of the table, a click will expand it and display information about what in this table is scrapeable and show further child tables. Just mark here with the checkbox the desired contents to scrape and specify the \Output-Label". This output-label will later be used to label the scraped result values.

Table 1: **Repetitive Table:** A table where every column has the same type of content and a row represents one instance of similar information according to its semantic.

| **Object** | **Cost** | **Availability** |
| :--------: | :------: | :--------------: |
|   table    |   250    |       yes        |
|   chair    |    50    |       yes        |
|    bed     |   150    |        no        |

Table 2: **Non-repetitive Table:** A table where no column and row represents the same kind of information according to its semantic.

|                  |       |
| :--------------- | :---: |
| **Object**       | table |
| **Cost**         | 250   |
| **Availability** | yes   |
|                  |       |

To simplify the collecting of URLs, contents of type "Link" can be used to directly add them to the link list of the scraper (see also Section 4.2). Every content of this type has a blue link
> Add all similar links to the scraper's linklist

All of the URLs in the respective column of the table will directly be added to the scraper's link list by clicking on it. For repetitive tables multiple URLs are added by clicking at one representative.

## Generate page model bar
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/generatepagemodelbar.png|alt=Generate page model bar]]
The input in the bar at the bottom of the modeler can be used to give the page model a user-defined name. The default name is the domain name of the URL in the URL bar concatenated with a timestamp. Pressing "GENERATE PAGE MODEL" creates the page model that is from now on available in the scraper. To remove this generated page model, just move to the directory `DataGorri_Output/page_models/` (located on the desktop) and remove the file manually.