## What is SO Platform?  
SO Platform is an object-oriented framework for developing enterprise Java applications with a PostgreSQL database back-end. It is 
a Low-Code platform with developer-friendly features for RAD (Rapid Application Development). Developers typically write *"data classes"* (classes that represent tables in the database) and *"logic classes"* (classes implementing UI, reporting and processing logic etc.) in Java. All such developer-defined classes are stored in the database itself like any other business data. Logic classes can be attached to "menu options" of the application and the logic executes when the menu option is selected by the end-user. Note: [This section](https://github.com/syampillai/SOTraining/wiki/0150.-More-about-Logic-Classes) gives more details on *logic classes*.  

*Data classes* represent tables in the database and all data manipulations and retrievals happen in such classes and developers do not otherwise directly deal with the database. A data class knows how to save the respective data to the database table when appropriate methods are invoked from the Java logic written by developers. Data classes also support validations and manipulation of related data classes for implementing any business logic at the data manipulation level. More details on *data classes* are available [here](https://github.com/syampillai/SOTraining/wiki/0008.-Introduction-to-Data-Classes).  
### Application Architecture
SO Platform does not force you to develop monolithic applications. Each *"logic class"* is sort of an independent piece of code and that code will be loaded from the database only if required by a specific service. The code for the *logic* is cached at the services layer but it still has the version checking capability to take care of new versions of the *logic* deployed afterwards. This eliminates the usual problems faced by logic distribution in CI/CD pipelines of DevOps systems. However, those who want to follow the usual CI/CD pipelines, it is not a problem at all because SO Platform follows the standard class-loading process before trying to retrieve the logic from the database.  

Each individual *logic* can act as a microservice by itself because it can be independently developed and deployed. Usually, a bunch of *logic* are put together to define a specific service if the service is more complex. If you want to follow all the principles of Microservices architecture, [*Connector Logic*](https://github.com/syampillai/SOTraining/wiki/0150.-More-about-Logic-Classes#connector-logic) may be used.
### Advantages  
There are myriad advantages of using SO Platform for application development.
* RAD (Rapid Application Development) - The experience so far is great. There are quite complex applications developed using SO Platform with small development teams. These applications are developed for a variety of domains and are running successfully in production environments.  
* Simplified database design - The built-in tools support easy definition of *data classes* that in turn maintains the respective table structures automatically.
* A very rich set of data types are available beyond the standard data types supported by standard databases.
* Automatic version control - Each logic has its own versioning mechanism. Developers can see the full history of version changes and they have the option to roll back to any of the previous versions.
* Easy built-in deployment pipeline.
* All changes to the data are automatically traceable. No need for developers to maintain any history tracking logic.
* All data changes have detailed audit trails.
* All code changes have detailed audit trails and version control.
* No limitations like other Low-Code systems where addition of new features are not that easy.
* Built-in support for bar codes including QR codes.
* Built-in support for charting capabilities.
* Extensive reporting capabilities to produce amy type of output such as PDF, Excel, XML and other formats. Also, supports template-based reporting for creating complex output styles.
* Different messaging capabilities such as Email, SMS, Telegram etc. Alert generation capabilities based on data changes and other application-defined events.
* Capable of supporting XML, JSON and other data structures and their derivatives and/or related technologies such as SOAP, WebSockets, REST etc.
* Capabilities such as IoT, AI etc. are available as part of the platform. For IoT, protocols such as MQTT, BACnet, M-Bus, and Modbus are supported.
* Easy integration with 3rd party systems.
## Training Details  
A bunch of pages are available here and each page is given a 4-digits number that indicates the order in which the page should be read to get a better feel of the flow.

### Expected background knowledge
#### (1) Java
Only core Java.  
Knowledge of functional programming in Java (lambdas) is expected.  
**No** Java GUI experience (such as swing or AWT classes) is required.  
**No** knowledge of specialized areas in Java (such as familiarity with Java EE, Java ME versions, JDBC, Spring & related technologies, Hibernate and so on...) is required.  

##### Note
Please make sure that you have a real passion for programming. Others are not expected here.
#### (2) Vaadin
It will be an added advantage if you are familiar with Vaadin https://vaadin.com/. Vaadin is used to build the UI in SO Platform but don't worry if you are not familiar with it yet.
#### (3) SQL
Very basic concepts only.
#### (4) IDE
IntelliJ IDEA (Community edition will do). Please make sure that you have the most recent version.
#### (5) Linux
This should be the OS on your development machine (desktop/laptop). Ubuntu will do (Version is 22.04 onwards). However, you may use other Linux flavors too.
### Getting ready
Please start reading the wiki pages: [Start](https://github.com/syampillai/SOTraining/wiki/0001.-Before-You-Start)  
