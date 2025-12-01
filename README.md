# Go Web Server

A simple HTTP web server built with Go that demonstrates basic routing, form handling, and static file serving.

## Features

- Static file serving from the `/static` directory
- Form submission handling with POST requests
- Simple GET endpoint that returns a greeting
- Clean error handling and HTTP status codes

## Project Structure

```
.
├── main.go
└── static/
    ├── index.html
    └── form.html
```

## Prerequisites

- Go 1.16 or higher installed on your system

## Installation

1. Clone or download this repository
2. Navigate to the project directory

```bash
cd your-project-directory
```

## Running the Server

Start the server with:

```bash
go run main.go
```

The server will start on `http://localhost:8080`

## Endpoints

### Static Files
- **URL**: `/`
- **Method**: GET
- **Description**: Serves static HTML files from the `static` directory
- **Examples**: 
  - `http://localhost:8080/` - serves index.html
  - `http://localhost:8080/form.html` - serves form.html

### Hello Endpoint
- **URL**: `/hello`
- **Method**: GET
- **Description**: Returns a simple "Hello" message
- **Example**: `http://localhost:8080/hello`

### Form Handler
- **URL**: `/form`
- **Method**: POST
- **Description**: Processes form submissions with name and address fields
- **Form Fields**:
  - `name` (text)
  - `address` (text)
- **Response**: Displays the submitted name and address

## Usage Example

1. Start the server
2. Open your browser and go to `http://localhost:8080/form.html`
3. Fill in the form with your name and address
4. Click Submit
5. View the processed form data displayed on the screen

## Code Overview

- `main()`: Sets up routes and starts the HTTP server
- `helloHandler()`: Handles GET requests to `/hello`
- `formHandler()`: Processes POST form submissions
- `http.FileServer()`: Serves static files from the `/static` directory

## Error Handling

The server includes basic error handling for:
- 404 Not Found errors for invalid paths
- Method not supported errors
- Form parsing errors
