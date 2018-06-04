Functionality and Overview:


- log in with user account
- browse books 
- buy books 



models:

user:
- first name
- last name
- password (secure)
- email address
- address 
- phone number
- admin

book:
- title
- author
- date created
- quantity
- price
- genres
- description
- publisher
- condition 
- number sold
- imageurl

author:
- firstname
- lastname
- books
- bio
- D.O.B
- country of origin
- imageurl

review:
- reviewed by
- booking be reviewed
- rating
- review content
- date 


hooks - BEFORE PURCHASE
- number puchased increases after purchase 
- quantity decreases after purchased


associations - use aliases for simplicity
author has many book
book has one author
user has many books
books has many users 




routes:

- find-all book

- find all genre

- find all author

- find all reviews

- add book

- edit book

- add author

- edit author 

- delete author

- add review 

- edit review

- delete

querying:




