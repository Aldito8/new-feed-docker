# News Feed Application

A full-stack news feed application consisting of a React frontend, Node.js backend with Prisma ORM, and PostgreSQL database, all orchestrated via Docker Compose.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Installation

1. **Clone the Docker Compose Repository**

   Open your terminal and run the following command to clone the repository containing the Docker Compose setup:

   ```bash
   git clone https://github.com/Aldito8/new-feed-docker.git
   ```

2. **Navigate to the Project Directory**

   Change into the cloned directory:

   ```bash
   cd new-feed-docker
   ```

3. **Clone the Frontend Repository**

   Clone the React frontend repository into the `ui` subdirectory:

   ```bash
   git clone https://github.com/Aldito8/news-feed-ui.git ui
   ```

4. **Clone the Backend Repository**

   Clone the Node.js backend repository into the `api` subdirectory:

   ```bash
   git clone https://github.com/Aldito8/news-feed-api.git api
   ```

   After cloning, your project structure should look like this:

   ```
   new-feed-docker/
   ├── docker-compose.yml
   ├── ui/
   │   ├── Dockerfile
   │   ├── package.json
   │   └── ... (other frontend files)
   └── api/
       ├── Dockerfile
       ├── package.json
       ├── prisma/
       └── ... (other backend files)
   ```

## Setup and Run

1. **Build and Start the Services**

   From the root directory (`new-feed-docker`), run the following command to build the Docker images and start the services:

   ```bash
   docker-compose up --build
   ```

   This command will:

   - Build the frontend and backend images.
   - Start the PostgreSQL database.
   - Run database migrations using Prisma.
   - Start the backend server on port 3000.
   - Start the frontend development server on port 5173.

2. **Access the Application**

   - **Frontend**: Open your browser and navigate to `http://localhost:5173`
   - **Backend API**: The API will be available at `http://localhost:3000`
   - **Database**: PostgreSQL is accessible on port 5432 (for development purposes)

## Usage

- Register a new account or log in via the frontend.
- Create and view posts in the news feed.
- Follow other users and manage your follow list.

## Environment Variables

The application uses the following environment variables (already configured in `docker-compose.yml`):

- **Frontend**:

  - `VITE_API_URL`: URL of the backend API

- **Backend**:
  - `DATABASE_URL`: PostgreSQL connection string 
  - `JWT_SECRET`: Secret key for JWT authentication
  - `ORIGIN`: Allowed origin for CORS
  - `PORT`: Port for the backend server

## Troubleshooting

- If you encounter issues with database migrations, ensure Docker is running and try restarting the services.
- Check the Docker logs for detailed error messages: `docker-compose logs`

## License

This project is licensed under the ISC License.
