## New User Management<br>
<br>
Database changes<br>
```php
ALTER TABLE  `users` ADD  `sha512_password` CHAR( 128 ) NULL AFTER  `password`
ALTER TABLE  `users` ADD  `salt` CHAR( 128 ) NULL AFTER  `sha512_password`

CREATE TABLE `users_login_attempts`
    `user_id` INT(11) NOT NULL,
    `time` VARCHAR(30) NOT NULL
)
```
Add more indexes to game_id in different game table to speed up queries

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

## Notes on creating a database update section in the cpanel.

The idea is that we create small php scripts(see example below) that do certain db update tasks. We then put them in a certain folder on the server. When placed there the cpanel will detect this new update file and display it in a section of the cpanel where the updates are performed. In this section we can the choose to run the update script. After the script has completed it will be automatically deleted but saved in a logg table for the updates.

**We need a table where we logg database changes/updates with fields such as:**

1. Update description.
1. Actual alter code for alter history purpose, perhaps save the content of the entire php script file.
1. Execute timestamp.
1. Implementation state.
1. Script file name.
1. Unique identifier - not autoincrement but dev assigned.
1. Unique identifier - an autoincrement primary key.

**Thoughts regarding the actual update script**

1. script should have a test and execute part.
1. Test part should check if table, table field or index exist.
1. The exectute part should if the above IF statement returns FALSE execute.

**Example code**

```php

$description = "Create a stonish table which will be needed to import the 
Stonish database into AL";
$database_update = 1;

$test = $mysqli->query("SELECT * FROM information_schema.tables 
WHERE table_schema = 'atarilegend' AND table_name = 'menu_stonish' LIMIT 1";

if ($test==0) {
	
	$mysqli->query("CREATE TABLE IF NOT EXISTS `menu_stonish` (
	`menu_stonish_id` int(255) NOT NULL AUTO_INCREMENT,
	`sofware_type_id` int(255) NOT NULL,
	`software_name` varchar(255) NOT NULL,
	`id_software` int(255) NOT NULL,
	`menu_disk_id` int(255) NOT NULL,
	`iddemozoo` int(255) NOT NULL,
	PRIMARY KEY (`menu_stonish_id`)
) 	ENGINE=InnoDB DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;";
	
}
```
