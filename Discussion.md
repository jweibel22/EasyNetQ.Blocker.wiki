In this note I will share my experiences with writing tests in an EDA. In my opinion writing automated tests against a deployed system, a daunting and difficult task, is vital in ensuring resillience. 

#What's an EDA?
EDA is short for "event driven architecture". It simply means an architecture where the components of the system primarily reacts (to events) rather than acts. The kinds of systems I'm considering in this post are distributed systems built with MicroServices (or SOA, whatever term you prefer) that communicate asynchronously (and mainly reactively) via message passing over some messaging infrastructure. Message passing in an EDA is usually done using the publish/subscribe pattern, where the messaging infrastructure takes care of managing the subscriptions. In this way the subscriber and the publisher are not coupled or even aware of the existence of the other party. They are, however, still coupled to the message schema and to the implicit contracts of the message. We'll come back to this point later.
If the system is of a considerable size it will probably be split up into smaller parts (bounded-contexts in Domain Driven Design terms). From here on I will call such a part a service (so in my terminology a service may consist of many endpoints, windows services and web services, but they all share the same domain model)

#What kind of tests?
Most non trivial software development projects will benefit from continuous integration and continuous delivery being applied. In such a setup the build pipe line will usually consist of (at least) the following steps:

1. Building, unit and integration tests
2. Deployment (with startup checks and smoke tests)
3. System test
4. UAT
5. Production

Continuous integration and continuous delivery is all about minimizing the feedback loop, detecting errors as soon as possible.

1. In the first step a build server wil compile the source code, run unit and integrations tests. 
Each service will have it's own build pipeline to make it possible for the differents services to be deployed independently
The unit and integration tests that are run during the build pipeline will thus only be local to the specific service being built. Code that passes this step conforms to the rules of the type system of the source language and the contracts that are tested in the unit tests, and all interactions with external integration points have been tested in the integration tests. (by external integration points I'm referring to any external system that we're interacting with, i.e. not a service that is part of our EDA system)

2. In this step the service is deployed to a test environment. When the service is started up various sanity checks might be performed (e.g. I call the Automapper method Assert.IsConfigurationValid() at this point) and a smoke test might be run to ensure that all endpoints are up and running.

3. After deployment an automated system wide test is performed. This is a hollistic test that takes the whole distributed system into consideration (and not just the service that was deployed), checks that all bits and pieces can communicate and that the basic workflows of the system are working. **The practice of creating and maintaining these tests is the main topic of this post.**

4. A system that passes the automated system tests might be deployed to some UAT environment where it will go through various manual tests. Catching errors in this environment is naturally more expensive than in the test environment because manual testing is involved. Generally we want to catch problems related to the user interaction with the system at this point and not technical errors, these should be eliminated in the previous steps.

5. The service is deployed to production. Any problems/bugs that goes through all previous steps undiscovered will show up here.

#But why?
**Reason #1: Finding bugs faster and cheaper**
As mentioned earlier, it is desirable to find bugs in the system as soon as possible, and finding them through an automated test is preferred to finding them through a manual testing process. Many bugs arise due to simple misconfigurations of the service, or errors in the DTO/Domain mappings or dependency injection. These bugs are relatively easy to fix once they are detected, but they will not get detected until the code actually executes. Furthermore, these sort of errors will usually appear no matter what input is given. If there is an error in the dependency injection the class that needs the dependency will not be able to instantiate no matter what parameters are passed to its methods. Much of this sort of code is specific to a particular endpoint (at the top of the application stack) which makes it inappropriate to create integration tests that will execute it. A system wide test on a deployed system with a set of test cases that covers all endpoints of all services will guarantee that all infrastructure/setup code is executed and most of these kinds of errors will be detected. The system test doesn't need to be clever about calling services with the right input and construct many different test cases with varying input, it just needs to call the service once!

**Reason #2: Asserting that all basic workflows are working**
In an EDA there's typically so many ways that data can flow through the system that it is simply infeasible to create a test case for each unique workflow. However, there are always a much smaller set of vital/basic workflows that drives the main business and knowing that those workflows will not fail due to some small mapping issue in a newly deployed service is of great value to the business.

**Reason #3: Detecting message contracts misalignments**
One of the main benefits of building a distributed system the microservices way, in which the system is split into independent and autonomous services, is the high degree of decoupling that will naturally arise among the different parts of the system. (this is also one of the dangers because it's hard to refactor if you don't make the correct service boundaries from the start) The decoupling makes it a lot easier to reason about the individual services of the system, they are smaller and more focused (single responsibility). Usually, in my experience, this leads to a better, less entangled design overall. But programming is all about managing complexity, and the complexity in a microservices EDA system is more than the sum of all of its parts. As mentioned earlier the services are all coupled to the schemas and contracts/protocols of the messages they subscribe to. Let P be a service that publishes a message M which is consumed by the two services C1 and C2. If the schema of M changes or P changes the protocol (e.g. how often the message is published or the data previously sent in 1 message is now split into two separate messages) both C1 and C2 are affected. If C1 and C2 are using the message for the same purpose this is fine but if they use them for different purposes the protocol/schema change may be incompatible with the operation of one of the consumers, and this goes undetected until the consumer receives the new changed message M for the first time. All these implicit contracts and assumptions that are bound to the messages that gets passed around in the system are a system-wide concern and any misalignment can only be detected by a system-wide test. 

#What's the problem?
A test usually consists of (at least) these steps

1. Setting up the prerequisities of the test
2. Executing some action
3. Asserting on the outcome or side effects

We need these steps to be executed one after the other. If they run in the wrong order or a step starts executing before the previous step has completed, the result of the test is not well defined. Furthermore, when writing system tests, because of the business workflow nature of the object under test or simply to reduce the execution time, one test often consists of many steps, each step testing one step in the business process. We thus need the system test to be executed as sequence of discrete steps, otherwise the test will not be deterministic and errors reported by an execution of the test might not be reproducible.

Execution in an EDA is asynchronous, which makes it harder to write the test as a sequence of steps, and when using the publish/subscribe messaging pattern, no response will be received at all! There is no function that you can call the will execute and return a result when done. You publish a message onto the bus and need to wait for some indication that the execution has finished. Furthermore, in an event driven system, a cascading of events usually occur when a message is published, so how do you define when the "operation" is done?

In the following I will try to address these issues and propose a solution.
