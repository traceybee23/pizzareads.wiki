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
    * `coupons` (will navigate to my coupon page)
    * `friends` (will navigate to user's friends page)
    * `shop` (will navigate to shop page)
3. Currently reading column with book cards of books I am currently reading and the progress
4. A button to update progress in each book card
5. A message saying how many books I am away from getting a free pizza if I have not yet met goal.
6. A button saying `click for FREE pizza` if user has met goal to obtain free pizza (will navigate to available coupon page)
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

## My Coupons Page

As a user that is logged in and after clicking `coupons` in the dropdown
1. A list of all of my coupons including the redeemed coupons
2. I can delete an already redeemed coupon 
3. I can click a button on the coupon to get the coupon code which then marks the coupon as redeemed

***

## Available Coupon Page

As a user that is logged in and after clicking `click for FREE pizza` on the user's '/' page
1. A single coupon is visible with the `couponName` `couponDescription` and the `click for FREE pizza` button on it
2. I can click `click for FREE pizza` to add coupon to my coupon inventory
3. After clicking I am navigated to my coupons page

***

## My Books Page

As a user that is logged in and after clicking `books` in the dropdown
1. I am navigated to my books page that will show all books i am currently reading
2. Books will be listed in rows with the following columns:
    * `cover`
    * `title`
    * `author` 
    * `shelves`
    * `date added` 
    * `edit`
    * `delete` 
3. clicking `edit` will let me update my reading progress (add page number)
4. clicking `delete` will delete the book from the list (it should be removed from `readingProgress` only)

***

## My Friends Page

As a user that is logged in and after clicking `friends` in the dropdown
1. I am navigated to my friends page that will show all my friends
2. Friends will be listed in rows with the following columns:
    * `friend profile image`
    * `firstName` || `username`
    * `totalBooksRead` 
    * `cover Image` (friend's BookProgress[0])
    * `title`  (friend's BookProgress[0])
    * `progress bar` & `%` (friend's BookProgress[0])
    * `unfriend` 
3. clicking cover Image or title will navigate to that book's details page
4. clicking `friend image`,`firstname`, `totalBooksRead` will navigate to user's currently reading page (no button for free pizza but list user's amount of free pizzas earned)
5. clicking `unfriend` will remove the user from the list (from friends list only)

***

## Shop Page

As a user that is logged in and after clicking `shop` in the dropdown
1. An alert is thrown saying 'feature coming soon'