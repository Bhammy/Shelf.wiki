     {
      books: {
        1: { title: "Foundation",
          author: "Isaac Asimov",
          coverImageURL: "/assets/...img.png",
          avgRating: 4.8,
          reviews: { 
            1: { reviewAuthor: 2,
              reviewRating: 5.0,
              reviewBody: "A very good book."
            },
            2: { reviewAuthor: 2,
              reviewRating: 3.0
              reviewBody: "It was ok."
            },
          },
          tags: ["science fiction", "space opera"]
        },
        2: { title: "Startide Rising",
          author: "David Brin",
          coverImageURL: "/assets/...img.png",
          avgRating: 4.7
          tags: ["science fiction"]
        },
        3: { title: "The Art of War",
          author: "Sun Tzu",
          coverImageURL: "/assets/...img.png",
          avgRating: 4.2,
          reviews: {
            { 3: reviewAuthor: 1,
              reviewRating: 4.5
              reviewBody: "It was a classic."
            },
          },
          tags: ["classics", "military strategy", "nonfiction"]
        },
        4: { title: "War and Peace",
          author: "Leo Tolstoy",
          coverImageURL: "/assets/...img.png",
          avgRating: 4.9,
          tags: ["classics", "fiction"]
        }
      },

      bookshelves: {
        1: { userId: 2,
          title: "Currently Reading",
          books: [1, 2, 3]
        },
        2: { userId: 2,
          title: "Want to Read",
          books: [4, 5, 6, 21, 23, 18]
        },
        3: { userId: 3,
          title: "Read",
          books: [3]
        }
      },

      users: {
        1: { userId: 1,
          username: user1,
          shelves: [1, 3, 8],
          ownedBooks: [3, 9, 2],
          readBooks: [3, 9],
          followedBooks: [ 4, 10, 11, 12],
          reviews: [3],
          userRatings: {
            3: 4.0,
            9: 3.8
          }
        },
        2: { userId: 2,
          username: user2,
          shelves: [2, 4, 9],
          ownedBooks: [1, 2, 3],
          readBooks: [3],
          followedBooks: [ 9, 8, 13, 12],
          reviews: [1],
          userRatings: {
            3: 2.1
          }
        },
        3: { userId: 3,
          username: user3,
          shelves: [3, 5, 6, 7],
          ownedBooks: [1, 2, 3],
          readBooks: [1, 2, 3],
          followedBooks: [ 8, 9, 7, 6],
          reviews: [],
          userRatings: {
            1: 4.3
          }
        }
      },

      ui: {
        num_notifications: 3;
        generalQuery: "Query String", //for searching users, shelves, etc
        bookQuery: "Book Title"
      },

      errors: {
        login: ["username or password are invalid"]
        shelf: ["shelf name cannot be blank"]
      },

      session: {
        session_token: someHash,
        username: user
        current_user
      }
    }