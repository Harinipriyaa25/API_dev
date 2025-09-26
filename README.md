# Flask User Management API

This is a small project I built using **Flask** to manage users. It’s basically a mini API where you can add users, see them, update their info, or delete them. All data is stored in memory, so it’s lost when the server stops—but it’s perfect for learning how APIs work.

## What it can do

- **Add a new user** (`POST /users`)  
- **See all users** (`GET /users`)  
- **See a single user by ID** (`GET /users/<id>`)  
- **Update a user** (`PUT /users/<id>`)  
- **Delete a user** (`DELETE /users/<id>`)

## How to run it

1. Make sure you have Python installed.  
2. Install Flask if you don’t have it yet:

    ```bash
pip install flask 

Open your terminal or command prompt in the folder where the file API dev.py is saved.

Run the server:

python "API dev.py"


You should see something like:

* Running on http://127.0.0.1:5000


That means your API is alive!

How to test it

You can use curl or Postman. Here are some examples using curl:

Add a user

curl -X POST http://127.0.0.1:5000/users -H "Content-Type: application/json" -d "{\"name\":\"Alice\",\"email\":\"alice@mail.com\"}"


See all users

curl http://127.0.0.1:5000/users


See a user by ID

curl http://127.0.0.1:5000/users/1


Update a user

curl -X PUT http://127.0.0.1:5000/users/1 -H "Content-Type: application/json" -d "{\"name\":\"Alicia\"}"


Delete a user

curl -X DELETE http://127.0.0.1:5000/users/1

Important point:

Everything is stored in memory, so if you restart the server, the users disappear.

