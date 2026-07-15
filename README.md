# Post Sharing App

A full-stack image post application built with **Express**, **MongoDB (Mongoose)**, **ImageKit**, and **React**. Users can upload an image with a caption and view all posts in a feed.

## Features

- Create a post with an image and caption
- Image upload handled in-memory with Multer and stored via ImageKit
- Fetch and display all posts in a feed
- Simple client-server architecture with CORS enabled

## Tech Stack

**Backend**
- Node.js + Express
- MongoDB with Mongoose
- Multer (in-memory storage) for handling file uploads
- ImageKit (`@imagekit/nodejs`) for image hosting
- dotenv for environment variables

**Frontend**
- React
- React Router DOM
- Axios
- CORS

## Project Structure

```
src/
├── app.js                # Express app setup, middleware, routes
├── DB/
│   └── DB.js              # MongoDB connection logic
├── models/
│   └── post.model.js       # Post schema/model
├── services/
│   └── storage.service.js  # ImageKit upload logic
server.js                  # App entry point, starts the server
.env                        # Environment variables (not committed)
```

## API Endpoints

| Method | Endpoint       | Description                          |
|--------|----------------|---------------------------------------|
| POST   | `/create-post` | Create a new post (image + caption)  |
| GET    | `/posts`       | Fetch all posts                      |

## Environment Variables

Create a `.env` file in the root directory with the following:

```
MONGO_URI=your_mongodb_connection_string
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

## Getting Started

### Backend

```bash
npm install
npm i express mongoose dotenv multer @imagekit/nodejs
node server.js
```

The server runs on `http://localhost:3000`.

### Frontend

```bash
cd client
npm install
npm i react-router-dom axios cors
npm run dev
```

## How It Works

1. The `CreatePost` page collects an image and caption via a form and sends them as `FormData` to `/create-post` using Axios.
2. On the backend, Multer parses the incoming file into a buffer (`req.file.buffer`) and the caption into `req.body.caption`.
3. The buffer is converted to base64 and uploaded to ImageKit, which returns a hosted image URL.
4. The post (image URL + caption) is saved to MongoDB via the `Post` model.
5. The `Feed` page fetches all posts from `/posts` on load using `useEffect` and Axios, then displays them.
6. After a successful post creation, the user is redirected to the feed page using `useNavigate`.

## Future Improvements

- Add user authentication
- Add pagination/infinite scroll to the feed
- Add loading and error states in the UI
- Add image preview before upload
