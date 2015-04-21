**Front page**

* **Menu :** Will be recreated using HTML/CSS instead of graphics --> Bruno
* **Intro-Tile :** The background shot will change to another piece of classic box art at each refresh. Currently another world. Make smarty pick a random image, place the images in a trivia folder within templates. Boxart snippets need to be the same size as the one of AW we have now
* **Latest news tile :** I'm not satisfied with the overal finished look. I still would recommend creating an extra field in the news tab containing a short description especially for the front. Also, the news title needs to be reviewed and perhaps changed for the last 6 DB entries and for the future inputs. Title can't be too long. Also, the graphics used for the news entries NEED to be changed (and perhaps even historically) as I hate the look of them in the new site (but that is maybe overkill?)
* **Who is it, Screenstar, hotlinks :** The alignment of the transparant box with the bottom of the screenshot isn't perfect when resizing. I need to figure something out, and the 'anker' is at the top of the picture. Also, I prefer adding a PHP function to resize images of these 3 tiles to exactly the same dimensions before outputting them to smarty. A function could be used. Finally, what about the text lenght? Will we add a limitiation of the comment length?
* **Date tile :** DB entries are needed for this, and a new table
* **Statistics :** Looks a bit boring. Perhaps we can add some slight text colors or something, making the numbers stand out a little more?
* **Hotlinks :** is just a dummy and need php/mysql.
* **Hotlinks images:** the images in the links archive are too small and needs to be redone.


**Directory structure**

* Clean up of the picture (dummy) folder in the template dir


**PHP code**

* Clean up of the includes folder files
* Clean up of the php files in the include folder --> determine which functions are unnecessary and removed these from the files 