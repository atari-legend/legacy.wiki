**Front page**

* **Latest news tile :** 1) The news images need to be changed 2) a marker will be created to mark a sentence or more of the news update which will be displayed on the front page ([preamble]) 
* **Who is it :** New screenshots needed for the DB
* **Date tile :** DB entries are needed for this, and a new table
* **Hotlinks images:** the images in the links archive are too small and needs to be redone and added in the DB. DB cleanup needed of this section
* **welcome tile:** Make the images random (don't always start with Another world) and max 4 should be loaded (for space)
* **frontpage:** check all files used in front page and see where we can compress. How big is the front? Is it too have in data size?
* **frontpage:** Check the animation of the tiles in CHrome and solve 
* **screenstar tile:** add a delay on this animation, so it starts after the tiles have slide in position
* **TOS 2.07/PICASSO skin:** Search bar - the results use the font of the legacy skin, where do I change this?
* **TOS 2.07/PICASSO skin:** side menu skin selector - the hover effect is different than the others, but I can't seem to change this - anyone?
* **TOS 2.07/PICASSO skin:** buildup of sliding tile not completely correct, compared to legacy, which is. The tops of the tiles appear when page is loaded, instead of when sliding.

**Main game page**
* Add a 'flag' when a game is completed, when all data is there (publisher, dev, box ...) 
* Add a 'last updated by' text


**cPanel**

* There are some php pages that need to be separated, several php pages create more then one template file. This is a achived by using conditions. The code is very hard to read and would be simplified by splitting into different files. Demo_music, game_music...
* Rewrite the users section to properly take into account our new user_management.
* Upgrade html to use more css.
* Implement ajax to get faster and more intelligent edits.
* Error messages/notifications, implement messages using $_session('edit_message')
* **LINK SECTION ** : adding link --> KARMA stuff has been commented out as I can't get the MYSQL to work
* **LINK SECTION ** : when going to a rez of about 750pix wide (when there is no left menu), the adding of a category in the modify links section is not working anymore. When going even less wide, it works again ... 

**Project**
* WE need to check all the JS files (are they all necesarry) and they should be replaced by compressed versions