# テーブル構造
```sql
CREATE TABLE IF NOT EXISTS `users` (
    `id` int(20) NOT NULL AUTO_INCREMENT,
    `tw_id` varchar(255) NOT NULL,
    `username` varchar(255) NOT NULL,
    `password` varchar(40) DEFAULT NULL,
    `created` datetime DEFAULT NULL,
    `modified` datetime DEFAULT NULL,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 ;
```