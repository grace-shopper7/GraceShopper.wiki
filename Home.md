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
- shopping-cart

book:
- title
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
- bio
- D.O.B
- country of origin
- imageurl

review:
- rating
- review content
- date 


hooks - BEFORE PURCHASE
- number puchased increases after purchase 
- quantity decreases after purchased


associations - use aliases for simplicity
- author has many book
- book has one author
- user has many books
- books has many users 
- user has many reviews
- book has many reviews




routes:

- find-all book

- find all genre

- find all author

- find all reviews

- find individual book

- find individual author

- get shopping cart

- add book

- edit book

- add author

- edit author 

- delete author

- add review 

- edit review

- delete review

- add user/member - registry

- edit user/member

- add to shopping cart - put request adding id to user shopping cart - dynamic url

- delete shopping cart






States:

- authors
- books
- current user
- shopping cart



views/components
home page:
- navbar - search, login/user-info, shopping cart
- sidebar
- most purchased
- footer


single book:


single author:


shopping cart:


user page:


genre pages:








