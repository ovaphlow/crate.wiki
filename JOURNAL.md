# Journal

## 说明

保存目录类数据：消息、收藏、反馈、日志、文件、设置（？）

## Structure

```sql
CREATE TABLE `journal` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `ref_id` bigint NOT NULL,
  `ref1_id` bigint NOT NULL,
  `publish_time` datetime NOT NULL,
  `tag` json NOT NULL,
  `detail` json NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=400536052047020140 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci COMMENT='新目录类数据。消息，收藏，反馈，日志，文件，设置';
```

## 接口

