# New User Management<br>
<br>
> Database changes<br>
> ALTER TABLE  \`users\` ADD  \`sha512_password\` CHAR( 128 ) NULL AFTER  \`password\`<br>
> ALTER TABLE  \`users\` ADD  \`salt\` CHAR( 128 ) NULL AFTER  \`sha512_password\`<br>
> <br>
> CREATE TABLE \`users_login_attempts\` (<br>
>     \`user_id\` INT(11) NOT NULL,<br>
>     \`time\` VARCHAR(30) NOT NULL<br>
> )<br>

Add more indexes to game_id in different game table to speed up queries