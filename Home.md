## Welcome to the Corporate wiki!

### This is the structure of the Corporate website. 

![Corporate](https://user-images.githubusercontent.com/81531291/125634776-36f6f01c-3b1c-4329-aa2c-c8324e3b8225.png)

* Each event has its HTML file as well as an image folder (where are the images specific to that event) and a styles folder (where are the .scss files that are compiled into .css files).
* The root website has its HTML files and an image folder (that has images used in the root website as well as images common to all websites) and a styles folder (that has .scss files that are used for the root website as well as .scss files common to all websites).

### This is the styles folder inside the Corporate folder

![Styles folder](https://user-images.githubusercontent.com/81531291/125635806-9696a142-f978-48c9-8eb7-fbe29301f976.png)

* The _general.scss file has code that can be applied to all websites (for instance the code of the header, footer, etc... is equal in all websites because the header and footer are always the same except for the color).
* The _events.scss file has code that is common to all events.
* The _colors.scss file has the colors used in the root website.
* The main.scss file has code only specific to the root website.

### This is the styles folder inside the BIV folder

![BIV Styles Folder](https://user-images.githubusercontent.com/81531291/125636365-1d0bdd22-8aa1-4f71-8ba9-f5d744fc0386.png)

This folder is very similar in other events' website
* The biv_main.scss has the code specific to the BIV
* The _biv_colors.scss has the colors of the BIV