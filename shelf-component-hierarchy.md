## Functional Component Hierarchy
###
* `Root`
  * `App`
    * `NavBar`
    * `Main`
      * 
    * `Footer`

## NavBar
###
* `NavBar`
  * Components
    * `SessionButtonsContainer`
      * `NavButtons`
      * `SearchBar`
        * State: `query`
      * `SessionButtons`
        * State: `session`

## Main
###
* Main
  * FrontPage
    * Components
      * `Sidebar`
        * State: books
        * `BooksContainer`
          * `RecentBooks`
            * State: `books[:id], books[:reader_id]`
          * `WantToReadBooks`
            * State: `books[:id], books[:follower_id]`
          * `OwnedBooks`
            * State: `books[:id], books[:owner_id]`
          * `RecommendedBooks`
            * State: `books[:id], books[:tag]`
      * Social
        * State: users, activities
        * `ActivitiesContainer`
          * `Activities`
            * State: `activity[:id], users[:id], users[:followed]`
          * `Comments`
            * State: `activity[:id], comment[:id]`
          * `Likes`
            * State: `activity[:id], like[:id]`
  * Books
    * Components
      * `BookshelfContainer`
        * `SideBar`
          * `BookShelves`
            * State: `users[:id], bookshelf[:id]`
      * `BooksIndexContainer`
        * `BooksNavBar'
        * `BooksGrid`
          * `Book`
            * State: `bookshelf[:id], book[:id]`
          