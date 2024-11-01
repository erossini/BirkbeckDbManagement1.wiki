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
HAVING (SUM(i.item_price) > 1000)
```

![image](https://github.com/user-attachments/assets/21077221-84d7-4ba1-9c2b-ab61e1916cb7)
