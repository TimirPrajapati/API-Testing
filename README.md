**Session-1 Introduction to API Testing**

**What is client and server?**
<br />A client is a device or application (like a web browser, phone, or computer) that initiates requests for data or services, <br />while a server is a powerful computer that stores, manages, and processes those requests, sending back the requested information. 

**This model powers the internet, with clients typically acting as users and servers as service providers.** 

**Key Differences and Details:**
1) Client (Requester): Initiates communication, asks for information, and displays it to the user (e.g., your browser requesting a YouTube video).
2) Server (Provider): Waits for requests, manages resources (databases, files, apps), and processes them to send a response (e.g., the YouTube server sending the video data).

Communication: They connect over a network (like the internet) using protocols such as HTTP.\
Interaction: A single server can handle multiple clients simultaneously, and one client can interact with multiple servers.

**Types of Client-Server Architecture** 
<br />**1-Tier:** The client, server, and database all reside on the same machine.\
    **2-Tier:** The client directly communicates with the server, common in local applications.\
    **3-Tier:** Features an intermediate application(Business Logic) server between the user interface (client) and the data management (database), common in web apps.

1) Presentation Layer: User Interface [HTML, JavaScript, CSS] Present data to the User.
2) Application Layer: Web Server [Java, .NET, Python] having business logic, and it takes the request from the Presentation Layer, and the same request is sent to the Data layer.
3) Data Layer: Database Server [MySQL, Oracle, PostgreSQL] Data Layer fills the responsibility and sends back to the Application layer.

**What is an API?**
<br />An API (Application Programming Interface) is a set of rules and protocols that allows two different software programs to communicate and exchange data with each other.<br /> It acts as a messenger or a middleman, facilitating interactions without the applications needing to know the internal workings of one another. 

**API is nothing but Application Programming Interface because which is working for the application and it contains programming logic and which is acting as an interface between Presentation and the Database layer so that is the reason we can call it as an API.**

**How APIs Work?**
<br />The interaction between applications using an API typically follows a client-server model through a request-response cycle.
<br /><br />**Request:** A client application (e.g., a mobile app) sends a request to the API for specific data or to perform an action. This request goes to a specific URL, known as an endpoint.
<br />**Processing:** The API receives the request, authenticates the client, and sends the request to the server or backend system that holds the necessary data or logic.
<br />**Response:** The server processes the request and sends the requested data or a status message back to the API, typically in a standardized format like JSON or XML.
<br />**Delivery:** The API delivers the response back to the client application, which then interprets and presents the information to the user in a readable format.

**What is API testing, and why API testing is important?**
<br />API Testing is a type of software testing that validates an Application Programming Interface (API) to ensure it performs as expected in terms of functionality, reliability, performance, and security. 
<br />It involves sending requests directly to the API's endpoints (bypassing the user interface) and comparing the actual responses with the expected outcomes. 

**API testing is important for several reasons:**
1) Enables Early Bug Detection: 
    <br />Testing at the API layer can begin much earlier in the software development lifecycle (known as "shift-left testing"), even before the user interface is complete. 
    This allows developers to find and fix bugs when they are less complex and cheaper to resolve.
2) Ensures Functionality and Reliability: 
		<br />APIs are the core of modern interconnected applications, responsible for managing the business logic and data exchange between different software components. 
   	Testing ensures these foundational components work correctly and consistently, preventing cascading failures across the system.
3) Improves Efficiency and Speed: 
		<br />API tests are generally faster to execute and more stable than UI tests. 
   	This speed enables rapid feedback loops, essential for agile development and continuous integration/continuous delivery (CI/CD) pipelines, accelerating software delivery.
4) Enhances Security: 
		<br />API testing helps identify vulnerabilities, such as improper authentication, authorization flaws, or data leaks, before they can be exploited by malicious actors.
5) Optimizes Performance and Scalability: 
		<br />Performance testing, including load and stress testing, evaluates how the API handles varying levels of traffic and large data volumes. 
   	This helps identify bottlenecks and ensures the application can scale to meet user demand.
6) Reduces Test Maintenance Effort: 
		<br />APIs typically change less frequently than graphical user interfaces, which makes API test suites more stable and easier to maintain over time.
7) Better Test Coverage: 
		<br />API testing provides comprehensive coverage of the system's underlying business logic, which UI testing alone cannot guarantee. 

**Common types of API tests include:**
1) Functional Testing: Verifies that specific API functions work as intended and return the correct data and status codes.
2) Security Testing: Focuses on identifying vulnerabilities and ensuring proper authentication and authorization protocols are in place.
3) Performance Testing: Assesses the API's speed, stability, and scalability under various load conditions.
4) Integration Testing: Confirms that the API interacts correctly and seamlessly with other systems, databases, or external services.
5) Contract Testing: Ensures that the API adheres to the predefined agreement (contract) between the API provider and consumer, which is crucial for microservice architectures.
6) End-to-End Testing: Validates entire user workflows involving multiple API calls to simulate real-world scenarios.





