Lab 2: Monolithic Architecture - PES University
SRN:PES1UG23CS259

Overview
This lab demonstrates the characteristics, advantages, and disadvantages of a Monolithic Architecture using a FastAPI-based college fest application. The application handles registration, event listing, checkout, and a user dashboard within a single codebase and deployment unit.


Lab Objectives
Understand the "Single Point of Failure" in monoliths.

Observe how a bug in one module affects the entire system.

Perform load testing using Locust to identify performance bottlenecks.

Optimize inefficient code logic to improve system response times.

Part 1: Observe & Fix Monolith Failure
During the lab, a "division by zero" error was triggered at the /checkout endpoint. Because this is a monolithic application, this single bug brought down the entire application process.


Fix: The error was resolved by commenting out the buggy logic in checkout/__init__.py.

Part 2: Performance Optimizations
Using Locust, I simulated users hitting various endpoints to measure performance.

Route 1: /events
Bottleneck: The route contained a loop iterating 3,000,000 times performing modulo operations.

Optimization: Removed the waste loop.

Result: Reduced CPU usage and latency; the server now returns event data instantly.

Route 2: /my-events
Bottleneck: A loop running 1,500,000 times to increment a dummy variable blocked the process.

Optimization: Deleted the dummy increment loop.

Result: Significantly lower average response time and improved Requests Per Second (RPS).

Route 3: /checkout

Bottleneck: An inefficient while loop was used to calculate the total fee.


Optimization: Replaced the while loop with a direct for loop iteration over event fees.


Result: The average response time dropped (e.g., from ~113 ms to ~107 ms).

Conclusion
While monolithic applications are simple to deploy and test initially , they suffer from scaling struggles and shared runtimes where one failure impacts all features. These exercises highlight the need for efficient code and the eventual transition to microservices for better reliability.
