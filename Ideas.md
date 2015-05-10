* Log on using facebook
check out http://hybridauth.sourceforge.net/ this could possibly do what we want.

* When a news update is performed, this should automatically be posted on the AL facebook page
* When an admin log on to AL main page, a link to the admin pages should be provided
* At the user profile page, people should be able to enter their facebook, twitter, email and AF profile. Also cool would be 'currently playing', 'currently listening', 'currently watching' ... 
* Instead of creating completely new skins (which also mean completely new HTML programming) it could be a better idea to just change the color scheme of the CSS and add a new top and bottom graphic
* New skin ideas : AL classic – Classic AL tribute, AL Graveyard - ST Graveyard tribute, AL Paci – Pacidemo tribute, AL Zone – Atarizone tribute
* Change log.
Quick sketch for changelog.

table changelog<br>

changelog_id - auto increment<br>
user_id - who did the deed<br>
change_type - boxscan upload/screenshot upload/image upload/etc<br>
section - game/demo/company/news/link/interview/article/<br>
timestamp - when did it happend<br>
change_text - short text describing the change. something like 25-30 chars<br>

table changelog_game<br>

changelog_game_id - auto increment<br>
game_id - well you know...<br>
changelog_id - refering to main changelog table<br>


* Rollback change feature.
<br>
This is no easy nut crack, however here is an idea.<br>
<br>
With every query which changes the database we create a query to revert the change and save it as text in the database and link it to the changelog table. Dunno how to save file yet.
