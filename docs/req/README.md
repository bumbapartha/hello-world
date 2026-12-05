# Hello World App Requirements

### HW-9 Greeting endpoint

Type: functional · Priority: P0 · Status: proposed

The backend provides a REST endpoint implemented in Spring Boot that accepts a name and returns a greeting message based on the server time (morning, afternoon, evening, or night).

### HW-10 Health check endpoint

Type: functional · Priority: P1 · Status: proposed

The backend provides a health check REST endpoint implemented in Spring Boot that returns a simple status indicating the service is running.

### HW-11 Frontend greeting input

Type: functional · Priority: P0 · Status: proposed

The frontend is implemented in Vue.js and provides a text input for the user to enter their name and submit it to the backend to receive a greeting message.

### HW-12 Greeting display

Type: functional · Priority: P0 · Status: proposed

The frontend displays the greeting message returned by the backend after the user submits their name.

### HW-13 Greeting update

Type: functional · Priority: P1 · Status: proposed

The greeting message updates only when the user submits their name; it does not update automatically if the time period changes while the page is open.