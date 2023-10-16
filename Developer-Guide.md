# Development

We are editor and IDE agnostic in this project.  You can use whatever editor or IDE you normally use.  If you have not chosen a editor or IDE, we have Visual Studio and Visual Studio Code settings files included that will help you get going to work on this very easily.

Our stack is:

SQLite 3
Express 4
REACT 18.2
NodeJS latest LTS

The UI library is MUI v5

We use Jest, Cypress and REACT testing library for all unit, integration and e2e tests.

This app was bootstrapped with Create React App.

It is not hosted anywhere yet.

The development server runs at http://localhost:3000/

To start the app for development, cd to server and run npm start and wait for the server to start.

In another terminal, cd to client and run npm start and wait for the client to start.

# Coding Style and Naming Conventions

_**TODO:**_ add coding style conventions:
* Think on current coding style conventions we've been following and add document them here.

_**TODO:**_ add naming  conventions:

## Front-end naming conventions:
* Components that are intended to be used as reusable component should be named as `<[Custom]ComponentName>` so a  reusable Alert component should be named `CustomAlert`.
* We name component files the same as the components they represent with an `.jsx` extension so `CustomAlert.jsx`.
* We name CSS files the same as the component they belong to so the CSS file for the `Post.jsx` component would be `Post.css`.
* We name CSS classes using the BEM naming convention in the following manner:
  * `Componenent__inner-element`: So that for the `Post.css` the rule styling the close button would be written as `Post__close-button`.

## Back-end naming conventions:
* Mention how database tables are named.
* We name our database tables with singular and uppercase names: `User`, `Post`, `Event`, `Friendship`, etc.
* We name our database table fields camelcased: `date`, `title`, `locationName`, `imageUrl`, etc.
* 
* 
* Mention how backend files(router, endpoints routes) are named.
* 


## Testing naming conventions:
* Mention how test files are named.
* Mention how test cases are named.







