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
) ENGINE=InnoDB AUTO_INCREMENT=0 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
```

## 接口

### 查询指定id的数据

#### URL

```
GET /crate-api/bulletin/:uuid/:id
```

#### SQL

```sql
select cast(id as char) id, title, publish_time, expire_at, tag, detail
from bulletin
where id = ?
```

### 按tag检索数据

#### URL

```
GET /crate-api/bulletin?option=filterBy-tag&tag=${tag}
```

#### SQL

```sql
select cast(id as char) id, title, publish_time, expire_at, tag, detail
from bulletin
where json_contains(tag, ?)
order by publish_time desc
limit ${data.skip}, ${data.take}
```

### 按tag、detail检索数据

#### URL
```
GET /crate-api/bulletin?option=filterBy-tag-detail&tag=${tag}&detail=${detal}
```

#### SQL

```sql
select cast(id as char) id, title, publish_time, expire_at, tag, detail
from bulletin
where json_contains(tag, ?)
    and json_contains(detail, ?)
order by publish_time desc
limit ${data.skip}, ${data.take}
```
