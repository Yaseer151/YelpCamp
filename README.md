 YelpCamp – Campground Review Platform

YelpCamp is a full-stack web application that allows users to discover campgrounds, create campground listings, upload images, and share reviews.

The project demonstrates backend development, RESTful routing, authentication, authorization, database relationships, and server-side rendering.

 Features

- User registration and login
- Secure authentication using Passport.js
- Create, view, edit, and delete campground listings
- Upload campground images using Cloudinary
- Add and manage campground reviews
- Authorization to restrict campground and review modifications to their owners
- Server-side form validation using Joi
- MongoDB database integration
- Session management and flash messages
- Responsive user interface using Bootstrap

Tech Stack

Category| Technologies
Backend| Node.js, Express.js
Database| MongoDB, Mongoose
Frontend| EJS, HTML, CSS, JavaScript
Styling| Bootstrap 5
Authentication| Passport.js
Image Storage| Cloudinary, Multer
Validation| Joi
Session Management| Express Session

Project Structure

YelpCamp/
├── controllers/
├── models/
├── routes/
├── views/
├── public/
├── cloudinary/
├── seeds/
├── utils/
├── app.js
├── middleware.js
├── schemas.js
├── package.json
└── README.md

Installation and Setup

1. Clone the repository

git clone https://github.com/Yaseer151/YelpCamp.git
cd YelpCamp

2. Install dependencies

npm install

3. Configure environment variables

Create a ".env" file in the root directory.

Add the environment variables required by the application, including:

- MongoDB connection URL
- Session secret
- Cloudinary cloud name
- Cloudinary API key
- Cloudinary API secret

Use the exact variable names expected by the application configuration.

Never commit your ".env" file.

4. Start the application

npm start

If your "package.json" does not define a start script, use the appropriate Node.js entry-point command.

Open:

http://localhost:3000

Architecture

The application follows the Model-View-Controller (MVC) architecture.

- Models: Manage MongoDB data and relationships.
- Views: Render dynamic pages using EJS.
- Controllers: Handle application logic.
- Routes: Define application endpoints.
- Middleware: Handle authentication, authorization, and validation.

Security

- Password authentication through Passport.js.
- Authorization middleware for protected operations.
- Server-side request validation using Joi.
- Environment variables for sensitive configuration.

Learning Outcomes

This project helped me strengthen my understanding of:

- Full-stack web development
- RESTful API design and routing
- MVC architecture
- Authentication and authorization
- MongoDB relationships and Mongoose
- Middleware and error handling
- Third-party cloud service integration

Author

Yaseer Arfat

GitHub: https://github.com/Yaseer151

---

Built as a full-stack web development project to demonstrate practical backend and frontend development skills.
