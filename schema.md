## Users

 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | username | string | not null |
 | password_digest | string | not null | 
 |session_token | string |   |

## Books
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | title | string | not null |
 | author | string | not null |
 | image_url | string |  |
 | avg_rating | float |  |

## Bookshelves
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | shelf_title | string | not null |
 | user_id | integer | not null |
 
## Shelf Membership
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | shelf_id | integer | not null |
 | book_id | integer | not null |

## Book Owners
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | book_id | integer | not null |
 | user_id | integer | not null |

## Books Read
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | book_id | integer | not null |
 | user_id | integer | not null |

## Books Users Want To Read
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | book_id | integer | not null |
 | user_id | integer | not null |

## Reviews
 | Column Name | Column Type | Column Restriction |
 | ----------- | ----------- | ------------------ |
 | id | integer | not null, primary key |
 | book_id | integer | not null |
 | user_id | integer | not null |
 | review_rating | float |   |
 | review_bodyd | text | not null |