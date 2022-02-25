## HTML
    GET / - StaticPagesController#root

## API Endpoints
    * session
        * POST /api/session - log in
        * DELETE /api/session - log out
    * reviews
        * POST /api/reviews - create review
        * DELETE /api/reviews/:id - delete review
        * PUT /api/reviews/:id - edit review
        * GET /api/reviews/:movie_id - get all reviews for movie
    * ratings
        * POST /api/ratings - add rating
        * DELETE /api/ratings/:id - delete rating
        * PUT /api/ratings/:id - edit rating
        * GET /api/ratings/:movie_id - get average rating for movie
    * movies
        * GET /api/movies/:movie_id - get movie
    * showtimes
        * GET /api/showtimes/:theater_id - get movie showtimes for theater
    
