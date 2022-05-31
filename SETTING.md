# Setting

## 说明

## Structure

```sql
CREATE TABLE `setting` (
  `id` bigint unsigned NOT NULL,
  `category` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL DEFAULT '',
  `ref_id` bigint unsigned NOT NULL DEFAULT '0',
  `ref1_id` bigint unsigned NOT NULL DEFAULT '0',
  `tag` json NOT NULL,
  `detail` json NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
```

## 接口