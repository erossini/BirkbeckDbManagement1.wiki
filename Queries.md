## Find the descriptions of items in the book category which cost less than £5.00 along with the book price. 

```sql
SELECT i.item_description, i.item_price
FROM erossi03dbm.item i
WHERE i.item_category = 'Book' AND i.item_price < 5
```

![image](https://github.com/user-attachments/assets/abb1d43c-bb63-4618-b99c-b2f789b8ea9f)

## Find the descriptions of items bought by the user with name "Smith"

```sql
SELECT i.item_description
FROM buys b
    INNER JOIN user u ON b.buys_user = u.user_id 
    INNER JOIN item i ON b.buys_item = i.item_id
WHERE (u.name = 'Smith')
```

![image](https://github.com/user-attachments/assets/a666905f-e5a9-471b-ba35-241d94bffd40)

## Find the names of users who have bought items with a total value of more than 1000

```sql
SELECT SUM(i.item_price) AS Total, u.name
FROM buys b
    INNER JOIN user u ON b.buys_user = u.user_id 
    INNER JOIN item i ON b.buys_item = i.item_id
GROUP BY u.name
HAVING (SUM(b.buys_price) > 1000)
```

![image](https://github.com/user-attachments/assets/503b09c4-1ef2-40f2-b716-0cc9f06a9d43)

## For each category, find the average current price of items in that category

```sql
SELECT i.item_category, AVG(i.item_price) AS AvgPrice
FROM item i
GROUP BY i.item_category
```

![image](https://github.com/user-attachments/assets/dda49157-423d-4522-8d49-74571065a6f1)

## Find the descriptions of items which have not been rated by any user

```sql
SELECT item_description, item_id
FROM   item
WHERE (NOT (item_id IN
                 (SELECT rates_item
                 FROM rates
                 GROUP BY rates_item)))
```

![image](https://github.com/user-attachments/assets/a4b3855f-7351-4ce8-bc5c-18af07997498)

## Find the descriptions of items which have been bought by the most users

```sql
SELECT i.item_description, COUNT(u.user_id) AS NumberOfUsers
FROM item i 
INNER JOIN buys b ON i.item_id = b.buys_item 
INNER JOIN user u ON b.buys_user = u.user_id
GROUP BY i.item_description
HAVING COUNT(*) = (
	SELECT COUNT(u.user_id) AS NumberOfUsers
	FROM item i 
	INNER JOIN buys b ON i.item_id = b.buys_item 
	INNER JOIN user u ON b.buys_user = u.user_id
	GROUP BY i.item_description
	ORDER BY NumberOfUsers DESC
	LIMIT 1
)
ORDER BY NumberOfUsers DESC
```

![image](https://github.com/user-attachments/assets/f5f09e9e-4d1b-412b-9fd1-5bc4e5971daf)

## List the category and current price for all items costing more than 100, ordered by ascending category and, within category, by descending price

```sql
SELECT i.item_category, i.item_price
FROM item i
GROUP BY i.item_category, i.item_price
HAVING (i.item_price > 100)
ORDER BY i.item_category, i.item_price DESC
```

![image](https://github.com/user-attachments/assets/767ff1b1-8b37-4951-b95e-fa9a361c884d)

## Find the name(s) of users and description(s) of item(s) such that the user bought the item for a price greater than the current price.

```sql
SELECT u.name, i.item_description, b.buys_price, i.item_price
FROM user u 
    INNER JOIN buys b ON u.user_id = b.buys_user 
	INNER JOIN item i ON b.buys_item = i.item_id AND b.buys_price > i.item_price
GROUP BY u.name, i.item_description, b.buys_price, i.item_price
```

![image](https://github.com/user-attachments/assets/7cf37e35-f000-4d21-ae77-68dfe75327c9)

## For each user, find the descriptions of items they have bought but not rated

```sql
SELECT u.name, i.item_description
FROM user u 
    INNER JOIN buys b ON u.user_id = b.buys_user 
    INNER JOIN item i ON b.buys_item = i.item_id 
    LEFT OUTER JOIN rates r ON u.user_id = r.rates_user
GROUP BY u.name, i.item_description, r.rates_rating
HAVING (r.rates_rating IS NULL)
```

![image](https://github.com/user-attachments/assets/5cb878be-86d0-4894-91fe-9f744da7de2c)

## For each item which has at least 2 ratings, find the average rating for the item

```sql
SELECT COUNT(r.rates_item) AS SellingTotal, i.item_description, 
    AVG(r.rates_rating) AS AvgRating
FROM user u 
    INNER JOIN buys b ON u.user_id = b.buys_user 
    INNER JOIN item i ON b.buys_item = i.item_id 
    INNER JOIN rates r ON u.user_id = r.rates_user
GROUP BY i.item_description
HAVING (COUNT(r.rates_item) >= 2)
```

![image](https://github.com/user-attachments/assets/4b9bac1d-1e4e-4e7e-8940-60c6b07bcb86)
