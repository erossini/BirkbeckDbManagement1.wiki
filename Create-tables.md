## User table

```sql
CREATE TABLE `erossi03dbm`.`user` (
  `user_id` INT NOT NULL AUTO_INCREMENT,
  `name` NVARCHAR(50) NOT NULL,
  PRIMARY KEY (`user_id`));
```

## Items table

```sql
CREATE TABLE `erossi03dbm`.`item` (
  `item_id` INT NOT NULL,
  `item_description` NVARCHAR(100) NOT NULL,
  `item_category` NVARCHAR(25) NULL,
  `item_price` DECIMAL(6,2) ZEROFILL NULL,
  PRIMARY KEY (`item_id`));
```

## Buys table

```sql
CREATE TABLE `erossi03dbm`.`buys` (
  `buys_id` INT NOT NULL,
  `buys_user` INT NOT NULL,
  `buys_item` INT NOT NULL,
  `buys_price` DECIMAL(6,2) NOT NULL,
  PRIMARY KEY (`buys_id`, `buys_user`, `buys_item`));
```

## Rates table

```sql
CREATE TABLE `erossi03dbm`.`rates` (
  `rates_user` INT NOT NULL,
  `rates_item` INT NOT NULL,
  `rates_rating` INT ZEROFILL NOT NULL,
  PRIMARY KEY (`rates_user`, `rates_item`));
```