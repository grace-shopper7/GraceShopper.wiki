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
- admin (boolean)

book:
- title
- date created
- quantity
- price (Integer, divide by 100)
- genre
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

cart: 
- completed (boolean)
- status (shipped/delivered/etc)

address:
- street (name and number)
- zipcode
- city
- state
- country

hooks - BEFORE PURCHASE
- number puchased increases after purchase 
- quantity decreases after purchased


associations - use aliases for simplicity
- author has many book, book has one author
- user has many reviews, review belongs to one user
- book has many reviews, review belongs to one book
- user has many carts, cart has one user
- cart has many books, books belong to many carts (also has quantity)
- user has many addresses, address belongs to one user
- cart has one address, address belongs to many carts


routes:


COMPLETED:
// X
- add book

- edit book

- find individual book

- find-all book

// X
- add author

- edit author 

- delete author

- find all author

- find individual author

// X
- add review 

- edit review

- delete review

- find all reviews

// X
- add user/member - registry ???

- edit user/member


INCOMPLETE:
// 
- add to shopping cart - put request adding id to user shopping cart - dynamic url

- delete shopping cart

- get shopping cart

Requires instance methods to edit amount of stock. Requires eager loading

//

- find all genre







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








