#Installation and Setup:#

To begin installation, clone the repository into the directory of your choice.

    git clone https://github.com/3See/eReader.git

Go to the root of the directory and install all dependencies using

    npm install

To run the application, run grunt at the root of the repository.

    grunt

The application will run on localhost:3000.

#Setting up the Database:#

   navigate to the directory "config/env/" and add in this file:
   (Replace the values in db to connect the database.)
   development.json5
   `{
    // This is your MYSQL Database configuration
    // Fill in the appropriate key values
    db: {
        name: "<CLIENT ID>",
        password: "<CLIENT PASS>",
        username: "<CLIENT USERNAME>",
        host: "<CLIENT HOST>",
        port: <CLIENT PORT>
    },
    app: {
        name: "eTect eReader - Development"
    },
    // You will need to get your own client id's before this will work properly
    facebook: {
        clientID: "<CLIENT ID>",
        clientSecret: "<CLIENT SECRET>",
        callbackURL: "http://localhost:3000/auth/facebook/callback"
    },
    twitter: {
        clientID: "<CLIENT ID>",
        clientSecret: "<CLIENT SECRET>",
        callbackURL: "http://localhost:3000/auth/twitter/callback"
    },
    google: {
        realm: "http://localhost:3000/",
        callbackURL: "http://localhost:3000/auth/google/callback"
    }
}`