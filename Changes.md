# Iteration 1 to Iteration 2

## Features

* Added data persistence to the server side of ScheduleLynx.
* Created new ability to log-in and sign up as a user.
* Massive refactoring of the front-end code to separate concerns for readability (currently awaiting merge in branch SCRUM 29).
* Ability to edit (in branch SCRUM 29) and delete events and tasks.
* New wiki pages on how to use the API to create your own front-end client.

## Persistent Issues

* Log-in / log-out buttons on the front end are not in-sync with the actual user session status so may say to log-in when already logged-in or vice versa.