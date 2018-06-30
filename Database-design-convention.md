# Avoid prefixing column names with table names

For example use `game_release.id` rather than `game_release.game_release_id`.

This avoid repetition and makes SQL queries shorter and easier to understand:

```sql
SELECT * FROM  game_release
LEFT JOIN game ON game_release.id = game.id
WHERE game.name = 'Gods'
```

As opposite to:

```sql
SELECT * FROM  game_release
LEFT JOIN game ON game_release.id = game.game_id
WHERE game.game_name = 'Gods'
```

# Table and columns should have comments

Add comments when creating new table and columns

```sql
CREATE TABLE game_release (
    `id` INT NOT NULL AUTO_INCREMENT COMMENT 'Unique ID of a release',
    `game_id` INT NOT NULL COMMENT 'ID of the game the release is for',
    `name` VARCHAR(255) NULL COMMENT 'Optional alternative name of the release',
    `date` DATE NULL COMMENT 'Release date',
    PRIMARY KEY (`id`),
    FOREIGN KEY (game_id) REFERENCES game(game_id)
)
COMMENT = 'A single release of a game'";
```

This makes the DB schema auto-documenting and helps developers make sense of it without having to read a separate documentation.