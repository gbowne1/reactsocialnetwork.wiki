# Development

We are editor and IDE agnostic in this project.  You can use whatever editor or IDE you normally use.  If you have not chosen a editor or IDE, we have Visual Studio and Visual Studio Code settings files included that will help you get going to work on this very easily.

## Our stack is:

* SQLite 3
* Express 4
* REACT 18.2
* NodeJS latest LTS
* MUI v5 (UI Library)

We use Jest, Cypress and REACT testing library for all unit, integration and e2e tests.
Most tests are Cypress end-to-end tests though.

This app was bootstrapped with Create React App.

It is not hosted anywhere yet.

## Running the app:
To start the app for development:
* cd to `/client` and run `npm start` and wait for the front-end server to start.
* In another terminal cd to `/server` and run `npm start` and wait for the back-end server to start.

Once both server have started you can check the app at http://localhost:3000/

# Coding Style and Naming Conventions

_**TODO:**_ add coding style conventions:
* Think on current coding style conventions we've been following and add them here.

## Front-end:

### Components:
* Components that are intended to be used as reusable components should be named as `<Custom[ComponentName]>` so a  reusable Alert component should be named `CustomAlert`.
* We name component files the same as the components they represent with an `.jsx` extension so `CustomAlert.jsx`.

### CSS:
* We name CSS files the same as the component they belong to so the CSS file for the `Post.jsx` component would be `Post.css`.
* We name CSS classes using the BEM naming convention in the following manner:
  * `Componenent__inner-element`: So that for the `Post.css` the rule styling the _close button_ would be written as `Post__close-button`.

## Back-end:

### Database:
* We name our database tables with singular and uppercase names: `User`, `Post`, `Event`, `Friendship`, etc.
* We name our database table fields camelcased: `date`, `title`, `locationName`, `imageUrl`, etc.

### Routers:
* We name our routers `<[CRUD action of the router][modelName]Router>` when importing them on server/app.js. 
  A router to add a new user post would be named  `createPostRouter`. 
* The exception is with _Read_ actions instead of calling a router say `readPostRouter` to get all user's posts, it would be named `getPostRouter` so use get instead.
* We create folders for different routes and give them model names: `/users`, `/posts`, `/events`, etc.
* We names router files `<[CRUD action of the router][modelName]>.js` so `getPost.js` or `createPost.js` or `updatePost.js` or `deletePost.js`.

### Endpoints:
* We name endpoints `/api/[modelName]/[:id] (in case id required)` so for Event models CRUD actions endpoints `/api/event/:id` would be used.


## End-to-end Tests:
* We name test files `<[(functionality|component)to test][?-api].cy.js>` so a test for Login functionality test file would be `login.cy.js` and a test for Post functionality would be `post.cy.js` but a test for Post API endpoints would be `post-api.cy.js`.

* Test cases are named using the `"should do X when input Y"` naming convention. So `"should login user when entering valid credentials"` for example.






