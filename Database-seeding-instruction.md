Database Seeding
To quickly populate the PostgreSQL database on NeonDB with test data, you can use curl commands to send requests to the running backend API. This is a great way to get a local development environment up and running with a sample dataset for testing.

Prerequisites
Ensure your Flask backend is running locally. Navigate to the backend/ directory and run:

flask run

Your local backend must be configured to connect to your NeonDB instance. The connection string should be available in your local environment variables.

Seeding the Database with curl
Open a new terminal window to execute the following curl commands.

Create a Sample Ward

This creates a new hospital ward that the patient submissions will be linked to.

curl -X POST -H "Content-Type: application/json" -d '{"name": "Ward Alpha", "urlkey": "ward-alpha-123"}' [http://127.0.0.1:5000/api/wards](http://127.0.0.1:5000/api/wards)

Create Sample Submissions

These commands add a variety of patient feedback entries. The ward_urlkey in each payload must match the urlkey of the ward you just created.

Negative Submission

curl -X POST -H "Content-Type: application/json" -d '{"ward_urlkey": "ward-alpha-123", "atmosphere": 1, "direction": -1, "comment": "The ward was very loud, it was difficult to rest.", "causes": ["ward environment"]}' [http://127.0.0.1:5000/api/submissions](http://127.0.0.1:5000/api/submissions)

Neutral Submission

curl -X POST -H "Content-Type: application/json" -d '{"ward_urlkey": "ward-alpha-123", "atmosphere": 3, "direction": 0, "comment": "", "causes": ["personal feelings"]}' [http://127.0.0.1:5000/api/submissions](http://127.0.0.1:5000/api/submissions)

Positive Submission

curl -X POST -H "Content-Type: application/json" -d '{"ward_urlkey": "ward-alpha-123", "atmosphere": 5, "direction": 1, "comment": "I felt very cared for by the staff.", "causes": ["the staff"]}' [http://127.0.0.1:5000/api/submissions](http://127.0.0.1:5000/api/submissions)

Feel free to run these commands multiple times to generate more data for testing the application's dashboards and analytics features.