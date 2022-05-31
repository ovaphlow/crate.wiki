# BULLETIN

## 说明

公告、通知、新闻、推送等数据

## Structure

```sql
-- bulletin definition

CREATE TABLE `bulletin` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `title` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,
  `publish_time` datetime NOT NULL,
  `expire_at` datetime NOT NULL,
  `tag` json NOT NULL,
  `detail` json NOT NULL,
  PRIMARY KEY (`id`),
  KEY `bulletin_title_IDX` (`title`) USING BTREE
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci COMMENT='公告/annoucement, banner, 系统推送/notification 等';
```

## GET

按tag检索数据

```
/crate-api/koa-ts/bulletin?option=filterBy-tag&tag=${tag}
```