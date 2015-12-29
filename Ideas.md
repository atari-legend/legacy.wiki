* Log on using facebook
check out http://hybridauth.sourceforge.net/ this could possibly do what we want.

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
