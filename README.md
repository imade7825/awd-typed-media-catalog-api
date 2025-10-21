# awd-typed-media-catalog-api
That’s a good practice that aligns with modern TypeScript style guides, where the use of the I prefix for interfaces is often avoided in favor of clearer, non-prefixed names.

Here are the updated requirements for the Media Catalog REST API challenge, using the Model suffix for interfaces defining data structure and removing the I prefix from service contracts.

Coding Challenge: Typed Media Catalog API Requirements 🎬
The goal is to build the foundational architecture for a movie database REST API using TypeScript’s advanced Object-Oriented Programming (OOP) features and Express.js.

1. Interfaces (The Contracts) 🏷️
Define two explicit contracts that establish the expected structure and behavior across the entire system:

EntityModel Interface: Define a generic base interface that mandates all primary data objects must include an id (number) and a title (string).
CatalogService<T> Interface: Define a generic service interface that mandates the existence of three specific public methods:
A method to retrieve all entities of type T.
A method to retrieve one entity by its id.
A method to create a new entity, accepting a payload that excludes the id.
2. Abstract Repository (The Foundation) 🧱
Define one abstract base class that will serve as the parent for all concrete data services.

Class Structure: The class must be marked abstract and must declare that it implements the CatalogService<T> interface.
Private Member: Include a private field to manage the internal data store (the array where entities are kept).
Protected Member: Include a protected field to manage the service’s name (e.g., ‘Movies’), allowing only subclasses to access it.
Concrete Methods: Fully implement the common data retrieval methods (getAll, getById) once within this abstract class.
Abstract Method: Define the create method as abstract, forcing all derived classes to implement their own unique creation/validation logic.
3. Concrete Implementations
Define two specific classes that demonstrate the use of the abstract foundation and interfaces:

MovieRepository Class: This class must extend the Abstract Repository. It must successfully implement the abstract create method and apply a business rule (e.g., validate that the runtimeMinutes is over a specific threshold) before adding the new entity to storage.
Requires defining a MovieModel interface.
SeriesRepository Class: This class must also extend the Abstract Repository, demonstrating polymorphism. Its create method must enforce a different rule (e.g., validate the number of totalSeasons is positive).
Requires defining a SeriesModel interface.
4. Express API Integration
Define the requirements for connecting the OOP structure to the server:

Server Setup: Use Express.js to initialize a server on a specified port.
Routing: Create a single route (/movies) that handles both a GET request (to return all movies using the repository’s getAll method) and a POST request (to create a new movie using the repository’s create method).
Error Handling: The POST endpoint must use a try...catch block to handle and return a 400 status code if the repository’s business rule (validation) throws an error.
