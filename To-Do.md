**Front page**

* **Latest news tile :** 1) The news images need to be changed 2) a marker will be created to mark a sentence or more of the news update which will be displayed on the front page ([preamble]) 3) We would prefer the checkered board look from the original design (black/green)
* **Who is it :** New screenshots needed for the DB
* **latest reviews :**more quality control on reviews. Some reviews need to be translated to comments.
* **Date tile :** DB entries are needed for this, and a new table
* **Hotlinks images:** the images in the links archive are too small and needs to be redone and added in the DB. DB cleanup needed of this section
* **welcome tile:** Make the images random (don't always start with Another world) and max 4 should be loaded (for space)
* **screenstar tile:** padding of 'random comment' should be same as game title, a bit space from the bottom of the comment section (also for other tiles)
* **contact tile:** 'contact us by email' has 2 white lines which need to be removed (border)
* **frontpage:** we have a rez problem at 1280. This could be serious and needs to be checked thouroughly! 
* **frontpage:** check all files used in front page and see where we can compress. How big is the front? Is it too have in data size?
* **frontpage:** Check the animation of the tiles in CHrome and solve 
* **frontpage:** Remove invaders and add 'Alf' from Union demo, and other art and make it trivia perhaps. Also, sharpen up the bomb in the bottom bar.
* **screenstar tile:** add a delay on this animation, so it starts after the tiles have slide in position
* **frontpage:** find a higher rez version of the bomb ... it is not looking as sharp as the bee

**cPanel**

* Fixing php errors and warnings.
* Fixing smarty errors and compile warnings.
* There are some php pages that need to be separated, several php pages create more then one template file. This is a achived by using conditions. The code is very hard to read and would be simplified by splitting into different files.
* Separate database modification from the php pages and create separate db_mod_files where modifications are done. **Interview section**
* Rewrite the users section to properly take into account our new user_management.
* Upgrade html to use more css.
* Separation of html and php, there are some places where html is molded into the php files.
* Implement ajax to get faster and more intelligent edits.
* Error messages, can $_SESSION be used to pass edit/error messages?

**Project**
* WE need to check all the JS files (are they all necesarry) and they should be replaced by compressed versions