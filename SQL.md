# テーブル構造
```sql
CREATE TABLE IF NOT EXISTS `users` (
    id int(20) NOT NULL AUTO_INCREMENT,
    username varchar(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    img VARCHAR(300) NOT NULL,
    tw_name varchar(255) NOT NULL,
    created datetime DEFAULT NULL,
    modified datetime DEFAULT NULL,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 ;
```
```sql
CREATE TABLE IF NOT EXISTS `favorites` (
    id      int(20) NOT NULL AUTO_INCREMENT,
    user_id int(20) NOT NULL,
    word1   varchar(255) NOT NULL,
    word2   varchar(255) NOT NULL,
    created datetime DEFAULT NULL,
    modified datetime DEFAULT NULL,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 ;
```

```sql
insert into favorites (user_id, word1, word2) values (1, 'テポドン', '月面着弾');
insert into favorites (user_id, word1, word2) values (1, 'テポドン', '脱北');
insert into favorites (user_id, word1, word2) values (2, 'ガンダム', 'ブロッコリー');
``` 
```sql
CREATE TABLE IF NOT EXISTS `search_keys` (
    id      int(20) NOT NULL AUTO_INCREMENT,
    user_id int(20) NOT NULL,
    word   varchar(255) NOT NULL, 
    created datetime DEFAULT NULL,
    modified datetime DEFAULT NULL,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 ;
```