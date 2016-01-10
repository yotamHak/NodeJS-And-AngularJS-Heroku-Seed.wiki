# Linking Database

I used [MongoLab](https://mongolab.com/) to store my database as they offer a free 500mb storage, I recommend you doing the same.

Follow their tutorial to create your free database [here](http://docs.mongolab.com/).

After you created your Database, copy your URI and follow these steps:

1. Go to server.js and uncomment all the lines that are commented.
2. Find "mongoose.connect", link your MongoDB Database to connect it to your app.