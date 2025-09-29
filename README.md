# local_passport_auth_service

Service implementing local Passport authentication (server-side) with Express, Passport-local and Mongoose.

Dependencies
- express
- passport
- passport-local
- express-session
- mongoose
- bcryptjs
- ejs

Setup
1. Install dependencies: `npm install`
2. Configure MongoDB connection in `app.js` or environment variables.
3. Start the app: `node app.js`
4. Visit the service endpoints to register and login users.

Notes
- This project provides the authentication service used by the `local_passport_website` demo.
