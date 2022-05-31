# Staging

## 说明

临时数据：验证码等

## Structure

```sql
CREATE TABLE `staging` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `publish_time` datetime NOT NULL,
  `ref_id` bigint NOT NULL COMMENT '用户id、',
  `name` varchar(45) COLLATE utf8mb4_general_ci NOT NULL,
  `tag` json NOT NULL COMMENT '类别',
  `detail` json NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_ref_id` (`ref_id`),
  KEY `idx_publish_time` (`publish_time`),
  KEY `idx_name` (`name`) /*!80000 INVISIBLE */
) ENGINE=InnoDB AUTO_INCREMENT=15 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci COMMENT='临时数据，验证码等';
```

## 接口
