Project Requirements Document
Objective: Create a requirements document for your project 
1. Introduction (20 pts)
• Brief project description
• Problem statement
• Identify stakeholders
The Movie Review API is a RESTful web service designed to allow users to manage a collection of movies and submit reviews. The application provides endpoints for creating, retrieving, updating, and deleting movies and reviews. It also calculates average movie ratings based on user reviews and allows users to search for movies by title, genre, director, and release year. The API will be developed using Java, Spring Boot, Spring Data JPA, MySQL, and Maven. Swagger/OpenAPI will be integrated to provide interactive API documentation.
Movie enthusiasts often use multiple websites to keep track of movies and reviews, but many systems are overloaded with unnecessary features or lack simple developer-friendly APIs. Developers also need sample REST APIs to learn backend development and database integration. The Movie Review API addresses this problem by providing a clean, organized backend service that allows users and developers to manage movie information and reviews through standardized REST endpoints.
Stakeholders include users who want to browse movies and submit reviews, anybody who might want to implement this into their own existing projects, and others.

2. Requirements Gathering (20 pts)
• Explain how requirements were identified

Requirements were identified through comparison of what we wanted to create with existing platforms. We also had to decide what we wanted the users to be able to do proceed from there.

3. Use Cases (40 pts)
• Write at least 2 use cases using Cockburn’s template
• Include: Goal, Scope, Preconditions, Success/Failure conditions, Actors, Trigger, Main scenario, Extensions/Variations, Related info, Open issues


Section	Details
Goal in Context	Allow users to add a new movie to the database
Scope	Movie review api
Level	User
Precondition	The api is running and the database is connected
Success End Condition	Movie added
Failed End Condition	Incorrect/missing required fields
Primary Actor	Movie fans
Trigger	Post request 
Main Success Scenario	
1 User sends a POST request to /movies.
2 The system validates the request.
3 The system saves the movie.
4 The database assigns a unique ID.
5 The API returns HTTP 201 Created.
6 The new movie is available for future requests.
Extensions	Time is wasted and the movie/reviews cannot be found
Variations	Duplicate movie titles may be allowed if they represent different release years.
Related Information	Uses imdb
Schedule	Planned for initial release
Open Issues	none

Section	Details
Goal in Context	Providing information and reviews about movies
Scope	imdb
Level	User Goal
Precondition	The movie must exist on imdb
Success End Condition	Reviews of the searched movie are provided
Failed End Condition	“Movie not found”
Primary Actor	Movie fans
Trigger	Movie searches movie
Main Success Scenario	
1 Open
2 Searches
3 Reads
4 Continue with life
Extensions	Time is wasted and the movie/reviews cannot be found
Variations	None
Related Information	Priority, performance, frequency, channels, secondary actors
Schedule	Planned for initial release
Open Issues	none



4. Validation (20 pts)
• Explain how requirements will be validated

The project requirements will be validated through several techniques. Unit testing will verify that the service layer performs CRUD operations correctly. Integration testing with MySQL will confirm that data is stored and retrieved accurately. Swagger and Postman will be used to manually test each API endpoint and verify that the expected HTTP status codes and JSON responses are returned. Input validation will ensure required fields are present and ratings remain within the accepted range. Exception handling will be tested by intentionally submitting invalid requests, such as requesting nonexistent movies or entering invalid ratings. Finally, the completed API will be compared against the original functional requirements to verify that all required features have been implemented successfully.

