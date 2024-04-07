## Index Page

As a LOGGED OUT user on the '/' page 
1. I want to be presented with a search bar to search all books in database
2. Have a Login and Signup Button.
3. Cool pizza dude image
4. Name of site in the middle of page.

As a LOGGED IN user on the '/' page 
1. I want to be presented with a search bar to search all books in database
2. Login and Signup Button is now a profile icon with dropdown to select options:
    * `books` (will navigate to books currently reading)
    * `coupons` (will navigate to coupon page)
    * `friends` (will navigate to user's friends page)
    * `shop` (will navigate to shop page)
3. Currently reading column with book cards of books I am currently reading and the progress
4. A button to update progress in each book card
5. A message saying how many books I am away from getting a free pizza if I have not yet met goal.
6. A button saying `click for FREE pizza` if user has met goal to obtain free pizza (will navigate to coupon page)
7. Cool pizza dude image

***

## Books Page

As a user on the '/books' page
1. If search was empty a list of all books in DB.
2. If search wasn't empty a list of books or a single book that matches the search query
3. List of book cards will include cover image on the left and Title, Author, Genre, Description(100) on the right 
4. Each book card is clickable and will navigate to single book details page

***

## Book details Page

As a user on the '/books/:bookId' page
1. A large book card with the specified book details
    * `Cover Image`
    * `currently reading` button (will open modal to add record to `BookProgress`)
        * Modal will have input for user to add their current page number to `BookProgress`.
    * `Book Title`
    * `Author` 
    * `Genre`
    * `Description (FULL up to 500 chars)` 
    * `Total Pages`
    * `Published` 
    * `ISBN`

***

