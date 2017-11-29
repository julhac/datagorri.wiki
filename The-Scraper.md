The scraper needs a page model and a list of URLs to scrape. The following figure depicts this part of the application.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/scraper.png|alt=The scraper]]

The following describes the individual parts and their usage.

## Page model selection
This dropdown menu is used to select the page model, which will then be used by the scraper.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/pagemodelselection.png|alt=Page Model Selection]]

## Link list
This text field contains the list of URLs. Every URL gets an own line. The page model will be applied on these links and the scraping results come from these defined pages.

Link lists do not have to be generated over and over again, because there is a save function. Just enter a name for the link list and press the "SAVE" button. Those lists can then be imported again via the respective dropdown menu. To remove a saved link list, just go to `DataGorri_Output/link_lists/` (located on the desktop) and remove the file manually.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/linklist.png|alt=Link list]]

## Range adder
This feature can be used to create similar URLs, in which just one numerical index changes. This is often the case for very similar pages and thereby very useful for the page model approach.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/rangeadder.png|alt=Range adder]]

The placeholder for this feature is {X}, so in the figure above as an example would create the following links:
```
http://example.example/?id=0
http://example.example/?id=1
http://example.example/?id=2
...
http://example.example/?id=20
```
Pressing "ADD" will then create the URLs and add them to the link list.

## Scrape bar
This bar can be used to give the result a user-defined name. The result will be saved to a .CSV file, which is Microsoft Excel compatible. The default name is "result" concatenated with a timestamp.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/scrapebar.png|alt=Scrape bar]]

## Log console
This field is logging actions in chronological order. It will help the user to keep track of the scraping process and to see possible problems. At the end a report with warnings and failures is printed. Warnings in this report are common and do not mean that the scraping somehow failed. It is only useful to detect URLs to which the page model is not appropriate, because a lot of warnings will refer to this URL. Nonetheless, failures should be extensively inspected.
[[https://github.com/julhac/datagorri/blob/master/docs/wiki/logconsole.png|alt=Log]]