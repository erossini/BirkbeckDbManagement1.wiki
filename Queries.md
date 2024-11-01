## Find the descriptions of items in the book category which cost less than £5.00 along with the book price. 

```sql
SELECT i.item_description, i.item_price
FROM erossi03dbm.item i
WHERE i.item_category = 'Book' AND i.item_price < 5
```

![image](https://github.com/user-attachments/assets/c70b1a86-601c-46b9-a33f-2beef5a0421e)

## Find the descriptions of items bought by the user with name "Smith"

```sql
SELECT i.item_description
FROM buys b
    INNER JOIN user u ON b.buys_user = u.user_id 
    INNER JOIN item i ON b.buys_item = i.item_id
WHERE (u.name = 'Smith')
```

![image](https://github.com/user-attachments/assets/a666905f-e5a9-471b-ba35-241d94bffd40)

