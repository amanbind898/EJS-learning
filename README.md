# DevFolio - Developer Portfolio

DevFolio is a web application that allows developers to create a personal profile showcasing their coding journey and achievements from various platforms like LeetCode, Codeforces, and GitHub. It provides a centralized place to display your coding stats and share your profile with others.

## Features

- **User Authentication:** Secure user registration and login system using JWT.
- **Personal Dashboard:** A personalized dashboard for every user.
- **Sharable Profiles:** Publicly accessible profile pages to share with the community.
- **LeetCode Integration:** Fetches and displays LeetCode statistics on the profile page.
- **Profile Customization:** Users can add and update their usernames for LeetCode, Codeforces, and GitHub.
- **Responsive Design:** User-friendly interface that works on different devices.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens (JWT), bcryptjs
- **Templating Engine:** EJS (Embedded JavaScript)
- **HTTP Client:** Axios

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You need to have Node.js and npm (Node Package Manager) installed on your machine. You also need a MongoDB instance (local or cloud).

- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)

### Installation

1.  **Clone the repository:**
    ```sh
    git clone <repository-url>
    cd <project-directory>
    ```

2.  **Install NPM packages:**
    ```sh
    npm install
    ```

### Running the Application

1.  **Set up environment variables:**
    Create a `.env` file in the root directory and add the following variables:
    ```env
    MONGODB_URI=your_mongodb_connection_string
    S=your_jwt_secret
    ```

2.  **Start the server:**
    ```sh
    node app.js
    ```

The application will be running at `http://localhost:3000`.

## Environment Variables

- `MONGODB_URI`: Your MongoDB connection string.
- `S`: A secret key for signing JWTs. You can use a long, random string.
- `PORT`: The port on which the server will run (defaults to 3000).
