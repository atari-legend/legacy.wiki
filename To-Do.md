**Front page**

* **Welcome tile :** removal of bg image when width of site gets smaller or equal to 639px
* **Menu :** recreated in CSS, only the search box is still to do --> Bruno
* **Latest news tile :** 1) The news images need to be changed 2) a marker will be created to mark a sentence or more of the news update which will be displayed on the front page ([preamble])
* **Who is it :** New screenshots needed.
* **Date tile :** DB entries are needed for this, and a new table
* **Hotlinks images:** the images in the links archive are too small and needs to be redone.


**Directory structure**

* Clean up of the picture (dummy) folder in the template dir


**cPanel**

* Fixing php errors and warnings.
* Create function to move submissions to comments and reviews to comments. Some submissions and comments are either obvious wrong posts or fit better in comments.
* Rewrite all mysql to use the mysqli extenssion as the old mysql extension is deprecated.
* Upgrade Smarty to latest version.
* If we upgrade to smarty, implement inheritance.
* Upgrade html to use more css.
* Implement ajax to get faster and more intelligent edits.

**PHP code**

* Clean up of the includes folder files
* Clean up of the php files in the include folder --> determine which functions are unnecessary and removed these from the files 