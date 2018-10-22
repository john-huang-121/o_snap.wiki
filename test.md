# SimplyTravel

SimplyTravel is a travel planning application where users are able to drop a location pin anywhere in the world and the app will supply the cheapest and most streamlined way to arrive at that location without the hassle of extensive research. All a user needs to do is drop a pin and go. Check out the site below:

[Live Site](#)

## Background and Overview

SimplyTravel is a MERN stack (MongoDB, Express, React, and Node) project aimed at simplifying the way people think about traveling by eliminating the tedious process of planning their own itinerary and instead be offered an optimal route. This is accomplished through multiple APIs queries with user input specifications, which the application will parse through and calculate the best combination to reach user destination. Once the user has selected and set a destination, the app will begin route guidance and lead the user turn-by-turn whether it's through airlines, ground-transportation, or simply on foot. SimplyTravel will also include recommendations for stay and local attractions in the selected area, reducing the stresses associated with travel planning.

## Functionality and MVP

#### **2. Account creation, logging in(user), guest/demo (10/21/2018 - 10/22/2018)**
* New users can sign up
* Existing users can log in and log out (user auth)
* Users can use a demo log in to check out site
* Restrictions (users can't access features without logging in)
* Smooth bug-free navigation
* Adequate Styling

#### *3. API calls / mapping (10/23/2018 - 10/25/2018)**
* Establish API calls for maps (google maps)
* Establish API calls for transportation (google maps)
* Establish API calls for airlines (skyscanner)
* Establish API calls for events (aribnb events, evenbrite)
* Smooth bug-free navigation
* Adequate Styling
* Seed data for demo

#### **4. Events (10/26/2018 - 10/29/2018)**
* Logged in users can save their specific events they have searched before
* Logged in users can delete saved events
* Smooth bug-free navigation
* Adequate Styling
* Seed data for demo

#### Required Features: 
* API Calls (mapping, transportation, airlines)
* Events
* Search
* Bonus: Reminders
* Bonus: Auto save

Backend:

### API Endpoints

**`users`**
* GET /api/users - User Sign Up form
* POST /api/users - Signs up a new user (create user)

**`session`**
* POST /api/users - Log in/Sign In (create session)
* DELETE /api/users - Log out (delete session)

**`events`**
* GET /api/events - Returns all events for a particular user
* PATCH /api/events/:id - Allows a user to edit a note
* DELETE /api/events/:id - Removes a note (destroy)
* POST /api/events/:event_id/tags - Creates a new tag (create)

Frontend:

**Main Components**

* `App`
* `Main Components`

* `Splash Page/User Authentication`
 * `/`
   * `Main (home page, before home page)`
 * `/login`
   * `Sessionform`
 * `/signup`
   * `Sessionform`
 * `/events`
    * `Events (page for user events)`

* `Events Organization (component)`
 * `/events - A list of all Events that a user can choose from`
   * `/:eventId - Demonstrates an existing Event by clicking`

## Technologies and Technical Challenges

Coded in javascript, some of the technologies featured in SimplyTravel includes:

#### Backend

* MongoDB - NoSQL database in mLab to save user information 
* Express - Router to handle API calls to the database
* Git - version control software for team collaboration
* Heroku - deployment of application to the internet
* Google API - Obtaining an API key to access transporation guidance
* Amadeus API - Obtaining an API key to access flight pricing and data
* Flightradar24 API - Obtaining an API key to access live flight tracking
* Mashery API - Obtaining an API key to access flight pricing and data

#### Frontend

* React Native with Redux/Node.js - Handle user input/pin and seamless transition through web pages. Also allows users to access their saved history

## Things Accomplished Over the Weekend

1) Finalized project proposal and app functionalities goals at completion of project
2) Completed User Authentication(login/sign in/log out)
3) Sought out APIs to be utilized by application
4) Completed README for project's github
5) Delegated duties to each team member for the project's duration

## Group Members and Work Breakdown

#### 10/21/2018 - 10/22/2018
* Account creation, logging in(user), guest/demo, basic styling (Jorge)
* Investigate Google API calls and data (Alejandro)
* Investigate Flight API calls and data (John)
* Investigate Hotel and events API calls and data (Henry)

#### 10/23/2018 - 10/25/2018
* Establish API calls for maps and transportation (Alejandro)
* Establish API calls for airlines (John)
* Establish API calls for hotel and events (Henry)
* Adequate Styling (Jorge)
* Seed data for demo (Whoever finishes early)

#### 10/26/2018 - 10/28/2018
* Comb through app for bugs (John)
* Style application (Jorge)
* Seed more data (Alejandro)
* Test UI and search queries (Henry)

## Plan for getting users and reviews

Our comprehensive plan for obtaining users for our application is first through the proposition of popular travel resources such as TripAdvisor and travel content creators such as Travel + Leisure and AFAR magazines. By reaching out and requesting an opportunity to present our application and its features, we hope to be mentioned or featured in their content as a great upcoming, and free travel planning alternative for users. Secondly, we will build a social media presence by using popular apps such as a Twitter and Facebook to create interest in the application and build brand awareness. Last but not least, we will market ourselves on the Apple and Android App stores to build the user base and brand awareness.

## wireframe