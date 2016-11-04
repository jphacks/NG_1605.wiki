# テーブル構造
```sql
CREATE TABLE IF NOT EXISTS `new_users` (
    `id` int(20) NOT NULL AUTO_INCREMENT,
    `tw_id` int(30),
    `username` varchar(255) NOT NULL,
    `password` varchar(40) DEFAULT NULL,
    `oauth_token` varchar(128) DEFAULT NULL,
    `oauth_token_secret` varchar(128) DEFAULT NULL,
    `created` datetime DEFAULT NULL,
    `modified` datetime DEFAULT NULL,
    PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 ;
```