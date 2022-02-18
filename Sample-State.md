```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "greatest movie of all time",
        movieId: 1
        authorId: 1,
      },
      2: {
        id: 2,
        body: "poor dialogue but great acting",
        movieId: 1,
        authorId: 2,
      },
      3: {
        id: 3,
        body: "too campy",
        movieId: 2,
        authorId: 2,
      }
    },
    users: {
      1: {
        id: 1,
        username: "casual_viewer",       
      },
      2: {
        id: 2,
        username: "movie_buff"
      }
    },
    ratings: {
        1: {
           id: 1, 
           userId: 1,
           reviewId: 1,
           movieId: 1,
           rating: 10
        },
        2: {
           id: 2, 
           userId: 2,
           reviewId: 2,
           movieId: 2,
           rating: 6
        }
    },
    movies: {
        1: {
           id: 1, 
           title: 'Terminator 2'
        },
        2: {
           id: 2, 
           title: 'Titanic'
        }
    }
  },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username or password"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```