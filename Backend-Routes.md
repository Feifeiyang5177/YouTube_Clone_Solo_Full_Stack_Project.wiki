# HTML
- GET / StaticPagesController#root
# API Endpoints
## user
- GET /api/users  (returns the user information of posted videos, likes, and comments for the User Search feature)
- POST /api/users (sign up)

## session
- POST /api/session (log in)
- DELETE /api/session (log out)

## likes and comments 
- POST /api/likes (like a video)
- DELETE /api/likes/:id (unlike a video)

## comments
- POST /api/likes (comments on a video)
- DELETE /api/likes/:id (delete comment/comments on a video)