# New User Management

`Database changes  `
`ALTER TABLE  `users` ADD  `sha512_password` CHAR( 128 ) NULL AFTER  `password`  `
`ALTER TABLE  `users` ADD  `salt` CHAR( 128 ) NULL AFTER  `sha512_password`  `
  
`CREATE TABLE `users_login_attempts` (  `
    ``user_id` INT(11) NOT NULL,  `
    ``time` VARCHAR(30) NOT NULL  `
`)  `