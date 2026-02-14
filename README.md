# To-Do List App
## Description
A simple to-do list app to practice JavaScript and Node.js, built over a duration of 4 weeks. The application allows users to create, read, update, and delete (CRUD) to-do list items.

## Features
* Create new to-do list items
* Read and display all to-do list items
* Update existing to-do list items
* Delete to-do list items
* Persistent data storage using MongoDB

## Tech Stack
* JavaScript
* Node.js
* Express.js
* MongoDB

## Installation Instructions
To install the project, follow these steps:
* Clone the repository using `git clone https://github.com/username/to-do-list-app.git`
* Install dependencies using `npm install`
* Start the MongoDB server
* Start the application using `node app.js`

## Usage Examples
* Create a new to-do list item: `curl -X POST -H "Content-Type: application/json" -d '{"title": "New Item", "description": "New item description"}' http://localhost:3000/items`
* Get all to-do list items: `curl -X GET http://localhost:3000/items`
* Update an existing to-do list item: `curl -X PUT -H "Content-Type: application/json" -d '{"title": "Updated Item", "description": "Updated item description"}' http://localhost:3000/items/:id`
* Delete a to-do list item: `curl -X DELETE http://localhost:3000/items/:id`

## Project Structure
* `app.js`: Application entry point
* `controllers/`: Directory containing controller files
* `models/`: Directory containing model files
* `routes/`: Directory containing route files
* `package.json`: Project dependencies and scripts

## Configuration
The application uses environment variables for configuration. Create a `.env` file in the root directory with the following variables:
* `PORT`: Application port
* `MONGODB_URI`: MongoDB connection string

## Testing Instructions
To run tests, use the command `npm test`. The application uses Jest for unit testing and Supertest for integration testing.

## Future Improvements
* Implement user authentication and authorization
* Add due dates and reminders for to-do list items
* Improve the user interface using a front-end framework

## Contributing Guidelines
Contributions are welcome! To contribute, follow these steps:
* Fork the repository
* Create a new branch for your feature or bug fix
* Submit a pull request with a clear description of your changes

## License
The To-Do List App is licensed under the MIT License. See LICENSE for details.