# VeteranMeet

A web app where veterans share posts and hobbies, and community organisations publish events for them. University web project, built by a group of three.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![MUI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%206-47A248?logo=mongodb&logoColor=white)

## Team

- Ali Ahmad Jan (team lead)
- Umais Nisar
- Aamna Kamran

## What it does

There are two kinds of account, each with its own menu and pages.

**Veterans**
- View their profile and their own posts
- Add a post with an optional image, and read the shared feed
- Add, list and edit hobbies, each with a category such as "Book Reading" or "Orphanage Visit"
- Browse events
- Follow other veterans

**Communities**
- View their profile and the events they published
- Add an event with a venue, date, category and star rating
- Browse all events

## How it works

The [frontend](frontend) is a Create React App project using React Router, MUI and Axios. The [backend](backend) is an Express REST API over MongoDB, split into routes, controllers and Mongoose models.

- **Two token types.** Veterans and communities get JSON Web Tokens signed with different secrets. [UserToken.js](backend/Middleware/UserToken.js) and [CommunityToken.js](backend/Middleware/CommunityToken.js) check the token and load the matching account for the profile endpoints.
- **Image uploads.** [post.route.js](backend/Routes/post.route.js) uses Multer to save each image under a UUID-prefixed name in `backend/public`. Express serves that folder, and the post stores the image URL.
- **Follows on both sides.** A follow adds an id to one user's `following` list and to the other's `followers` list ([signup.route.js](backend/Routes/signup.route.js)).

| API path | Handles |
|---|---|
| `/signup` | veteran accounts, login, follows |
| `/community` | community accounts, login |
| `/post`, `/hobby`, `/event` | create, read, update and delete |
| `/home/viewprofile`, `/chome/profile` | the signed-in account (token required) |

## Run it locally

You need Node.js, npm and a MongoDB database.

**1. Backend**, on port 5000:

```
cd backend
npm install
```

Set these in `backend/.env`:

| Name | Purpose |
|---|---|
| `SECRET_KEY_USER` | signs veteran tokens |
| `SECRET_KEY_COMMUNITY` | signs community tokens |

The server also needs `MONGODB_URI`. [backend/.env.example](backend/.env.example) lists all three names. Then run:

```
npm start
```

**2. Frontend**, in a second terminal:

```
cd frontend
npm install
npm start
```

If npm reports a peer dependency conflict (the project lists Material UI v4 next to React 18), use `npm install --legacy-peer-deps`. The API address `http://localhost:5000` is written into the components, so keep the backend on that port.

On Linux the backend will not start as it is: some files import `../controllers/`, but the folder is named `Controllers`.

## Status

Finished coursework, not maintained, and not safe to deploy:

- Login only checks that the email exists. The password is not compared, and passwords are stored unhashed.
- Apart from the two profile endpoints, the API does not require a token.
- The sign-up and login pages exist, but their routes are commented out in [App.js](frontend/src/App.js), so the app opens on the community view.
- The follow page calls its follow function while rendering instead of on click.
- Updating or deleting an event, and deleting a hobby, does not act on the requested record.
- There are no automated tests.
