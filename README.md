# Delishia – Recipe Discovery App

Delishia is a full-stack recipe discovery application that helps users explore meals, view recipe details, save their favorite recipes, and organize ingredients in a shopping cart.

**Live Demo:** https://delishia-app.vercel.app/

## Features

- **Recipe Discovery:** Browse and search recipes by name, category, area, and ingredient.
- **Recipe Details:** View meal information, ingredients, measurements, and preparation details.
- **User Authentication:** Create an account and log in.
- **Saved Recipes:** Save favorite recipes to your profile and remove them when needed.
- **Shopping Cart:** Add recipe ingredients and manage quantities.
- **Checkout:** Stripe Checkout integration.

## Technology Stack

### Frontend
- React 18
- React Router
- Apollo Client
- GraphQL
- React Context API and useReducer
- Bootstrap
- TheMealDB API

### Backend
- Node.js
- Express.js
- Apollo Server
- GraphQL
- MongoDB
- Mongoose
- JSON Web Tokens (JWT)
- bcrypt
- Stripe

## Project Architecture

Delishia is separated into two repositories:

- **Frontend:** [Recipe_app_front](https://github.com/fatimazahra199/Recipe_app_front)
- **Backend:** [Recipe-app-back](https://github.com/fatimazahra199/Recipe-app-back)

The React frontend communicates with the backend through GraphQL. Recipe information is retrieved from TheMealDB API.

## Run Locally

### Prerequisites
- Node.js
- npm
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/fatimazahra199/Recipe_app_front.git
   ```

2. Enter the project directory:

   ```bash
   cd Recipe_app_front
   ```

3. Install dependencies:

   ```bash
   npm ci
   ```

4. Create your local environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

5. Add your TheMealDB API key to `.env`:

   ```env
   REACT_APP_THE_MEAL_DB_API_KEY=your_api_key
   ```

6. Start the development server:

   ```bash
   npm start
   ```

The application will be available at `http://localhost:3000`.

**Note:** The GraphQL endpoint is currently configured in `src/App.js` and points to the deployed backend. Local frontend development therefore uses that backend unless the endpoint is changed.

## Deployment

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas
