# Hello World App Requirements

## Overview
This app is a simple web page served by a Java Spring Boot backend. It allows a user to input their name and receive a greeting message from the backend.

## Functional Requirements

### Frontend
- Provide an input field for the user to enter their name.
- Provide a submit button to send the name to the backend.
- Display the greeting message returned by the backend.
- Developed using Vue.js.

### Backend
- Expose a REST API endpoint accepting a JSON request with the user's name.
- Respond with a JSON containing the greeting message "Hello, <name>".
- Implemented using Java Spring Boot.

### Interaction
- The frontend sends the name to the backend only when the user clicks submit.
- No input validation is performed.
- The greeting message is displayed only after receiving the backend response.

## Non-functional Requirements
- The backend API should follow REST principles.
- The system should be deployable using Docker.

## Out of Scope
- Input validation.
- User authentication.
- Styling beyond basic usability.

