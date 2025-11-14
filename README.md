# React E-commerce App

This is a production-ready React.js e-commerce web application with a public storefront and an admin panel.

## Getting Started

### Prerequisites

* Node.js (v18 or later)
* Firebase CLI

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd react-ecommerce-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory and add the following:

   ```
   REACT_APP_FIREBASE_API_KEY="your-firebase-api-key"
   REACT_APP_FIREBASE_AUTH_DOMAIN="your-firebase-auth-domain"
   REACT_APP_FIREBASE_PROJECT_ID="your-firebase-project-id"
   REACT_APP_FIREBASE_STORAGE_BUCKET="your-firebase-storage-bucket"
   REACT_APP_FIREBASE_MESSAGING_SENDER_ID="your-firebase-messaging-sender-id"
   REACT_APP_FIREBASE_APP_ID="your-firebase-app-id"

   STRIPE_SECRET_KEY="your-stripe-secret-key"
   STRIPE_WEBHOOK_SECRET="your-stripe-webhook-secret"

   SENDGRID_API_KEY="your-sendgrid-api-key" # Optional
   ```

### Running Locally

```bash
npm start
```

This will start the development server at `http://localhost:3000`.

### Running Tests

```bash
npm test
```

### Deployment

1. Build the application:
   ```bash
   npm run build
   ```

2. Deploy to Firebase Hosting:
   ```bash
   firebase deploy --only hosting
   ```

## Seeding Data

To seed the database with sample data, run the following command:

```bash
node src/seed.js
```
