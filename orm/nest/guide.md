# dev

## 开发

```bash
npx prisma init --db


npx prisma migrate dev --name init

npx prisma db seed
```

## 测试

```bash
# Fetch a single post by its ID
curl -X GET http://localhost:3000/post/1

# Fetch all published posts (with optional query parameters)
curl -X GET "http://localhost:3000/feed?searchString=prisma&take=2&orderBy=desc"


# Fetch a user's drafts by their ID
curl -X GET http://localhost:3000/user/3/drafts


# Fetch all users
curl -X GET http://localhost:3000/users


# Create a new post
curl -X POST http://localhost:3000/post \
     -H "Content-Type: application/json" \
     -d '{
           "title": "My New Post",
           "content": "This is an example post.",
           "authorEmail": "mahmoud@prisma.io"
         }'

# Create a new user
curl -X POST http://localhost:3000/signup \
     -H "Content-Type: application/json" \
     -d '{
           "email": "ankur@prisma.io",
           "name": "Ankur Datta",
           "postData": [
             {
               "title": "Hello World",
               "content": "This is the content of the post"
             }
           ]
         }'


# Toggle the publish status of a post
curl -X PUT http://localhost:3000/publish/4


# Increase the view count of a post
curl -X PUT http://localhost:3000/post/2/views


# Delete a post by its ID
curl -X DELETE http://localhost:3000/post/1

```
