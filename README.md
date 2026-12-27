# React Bootstrap Register and Login

A simple signup and login app with a React client and an Express/MongoDB server.

## Environment setup

The backend reads secrets from environment variables. Do not hardcode credentials in source files.

1. Copy the example env file:

   ```bash
   cp server/.env.example server/.env
   ```

2. Set `MONGODB_URI` in `server/.env` to your MongoDB connection string:

   ```bash
   MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER_HOST/DATABASE
   ```

3. Start the server from `server/` (`npm start`). The process exits if `MONGODB_URI` is missing.

Keep `.env` out of git. Rotate any database credentials that were previously committed to this repository.
