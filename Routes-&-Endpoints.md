# Routes and Endpoints
## Back-end Routes
The following are the current routes found in app.js on the back-end:
* Home route:
  * `/`: not really used by itself.

* Authentication routes:
  * `POST /api/login` -> Login user.
  * `POST /api/user`-> Register new user.

* Users routes:
  * `GET /api/users` -> Get all users.
  * `GET /api/user/:id`-> Get specific user.
  * `PATCH /api/user/:id`-> Update specific user.
  * `DELETE /api/user/:id`-> Delete specific user.
  * `GET /api/users/delete-test-users`-> Delete all test users.

* Friends routes:
  * `GET /api/users/:userId/friends` -> Get all friends from a user - **NOT WORKING YET**.
  * `GET /friend-requests/received/:userId`-> Get pending friend requests received by the user  - **NOT WORKING YET**.
  * `GET /friend-requests/sent/:userId`-> Get pending friend requests sent by the user  - **NOT WORKING YET**.
  * `POST /api/friend-requests/`-> Send a friend  request  - **NOT WORKING YET**.
  * `POST /api/friend-requests/accept/:requestId`-> Accept a friend  request  - **NOT WORKING YET**.
  * `POST /api/friend-requests/reject/:requestId`-> Reject a friend  request  - **NOT WORKING YET**.
  * `DELETE /friends/:friendshipId`-> Unfriend a  specific user - **NOT WORKING YET**.

* Posts routes:
  * `GET /api/posts` -> Get all posts.
  * `GET /api/post/:id`-> Get specific post.
  * `POST /api/post/`-> Create post.
  * `PATCH /api/post/:id`-> Update specific post.
  * `DELETE /api/post/:id`-> Delete specific post.
  * `GET /api/posts/delete-test-posts`-> Delete all test posts.

* Events routes:
  * `GET /api/events` -> Get all events.
  * `GET /api/event/:id`-> Get specific event.
  * `POST /api/event/`-> Create event.
  * `PATCH /api/event/:id`-> Update specific event.
  * `DELETE /api/event/:id`-> Delete specific event.
  * `GET /api/events/delete-test-events`-> Delete all test events.

## Front-end Routes
The following are the current routes found in App.js and the components they render:
* `/` -> Timeline component - Accessible after logging in.
* `/dashboard` -> Dashboard component - **NOT accessible via UI**.
* `/settings` -> Settings component - Accessible via UI.
* `/user-profile` -> UserProfile component - Accessible via UI.
* `/friends` -> Friends component - Accessible via UI.
* `/events` -> Events component - Accessible via UI.
* `/profile` -> Profile component - Accessible via UI.
* `/post` -> Post component - **NOT accessible via UI**.
* `/terms` -> Terms component - Accessible via UI - Pretty much empty component.
* `/feedback` -> Feedback component - Accessible via UI.
* `/help` -> HelpCenter component - Accessible via UI.
* `/admin` -> AdminDashboard component - Accessible via UI.

## Screenshots:

### Timeline:
<img src="https://github-production-user-asset-6210df.s3.amazonaws.com/4129325/279184072-a6cb42c8-ae3e-4eac-bf42-21cbc661da76.png" alt="Timeline component" width="600" height="auto" />

### Dashboard:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/c20d3da5-0d5e-4bff-a17e-5fda7ef05ce6" alt="Timeline component" width="600" height="auto" />

### Settings:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/6268cdb8-848a-4604-a632-4602363e8ae4" alt="Timeline component" width="600" height="auto" />

### UserProfile:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/1231ba93-c4b7-478e-827f-c9f4b7bafa30" alt="Timeline component" width="600" height="auto" />

### Friends:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/0e7c9398-8b0a-4234-9541-4f4a71215b73" alt="Timeline component" width="600" height="auto" />

### Events:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/7976a8b5-ec61-4e59-be83-0ac6fd129b2f" alt="Timeline component" width="600" height="auto" />

### Profile:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/e72d011f-ec0c-4dd0-a83f-687dfda29d94" alt="Timeline component" width="600" height="auto" />

### Post:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/2e2d565a-ba09-4d98-aa0b-6be9d9b4aa8b" alt="Timeline component" width="600" height="auto" />

### Terms:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/8559ebf1-ab95-43d8-b7e8-20105d160320" alt="Timeline component" width="600" height="auto" />

### Feedback:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/ba05aa2e-224f-459b-b1fe-ef9eb2a1416c" alt="Timeline component" width="600" height="auto" />

### HelpCenter:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/bbf557a1-1235-43a1-9274-720c368c5864" alt="Timeline component" width="600" height="auto" />

### AdminDashboard:
<img src="https://github.com/gbowne1/reactsocialnetwork/assets/4129325/2dbc1c1a-a843-4a30-84cc-62676f8f82b8" alt="Timeline component" width="600" height="auto" />