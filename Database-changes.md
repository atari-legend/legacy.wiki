# New User Management<br>
<br>
Database changes<br>
> 
`ALTER TABLE  `users` ADD  `sha512_password` CHAR( 128 ) NULL AFTER  `password`<br>`
`ALTER TABLE  `users` ADD  `salt` CHAR( 128 ) NULL AFTER  `sha512_password`<br>`
<br>
CREATE TABLE `users_login_attempts` (<br>
    `user_id` INT(11) NOT NULL,<br>
    `time` VARCHAR(30) NOT NULL<br>
)<br>

Add more indexes to game_id in different game table to speed up queries

There are some naming inconsitencies, I have noticed a few like game_user_comments.comment_id is the fkey to comments.comments_id.

The following need to be added to import stonish db

```php
INSERT INTO menu_types_main (menu_types_text) VALUES ('Game');
INSERT INTO menu_types_main (menu_types_text) VALUES ('Demo');
INSERT INTO menu_types_main (menu_types_text) VALUES ('Tool');
INSERT INTO menu_types_main (menu_types_text) VALUES ('Music'),
INSERT INTO menu_types_main (menu_types_text) VALUES ('Source');
INSERT INTO menu_types_main (menu_types_text) VALUES ('Picture');
INSERT INTO menu_types_main (menu_types_text) VALUES ('E-zine/doc');
```

```php
CREATE TABLE IF NOT EXISTS `menu_stonish` (
  `menu_stonish_id` int(255) NOT NULL AUTO_INCREMENT,
  `sofware_type_id` int(255) NOT NULL,
  `software_name` varchar(255) NOT NULL,
  `id_software` int(255) NOT NULL,
  `menu_disk_id` int(255) NOT NULL,
  `iddemozoo` int(255) NOT NULL,
  PRIMARY KEY (`menu_stonish_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;
```