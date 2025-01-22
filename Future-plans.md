# What the next focus should be
The central point of the advice is the integration of the MATLAB script within the existing system. Several studies are available that explore the possibilities for implementing the MATLAB script. Refer to the following documents for more information:

* MATLAB Data Synchronization and Integration
* MATLAB Integration Research
* Enterprise Software Research

# Other things that should/could be worked on/improved
<html><body>
<!--StartFragment--><html><head></head><body><p>The following elements are recommended to consider when preparing the next iteration of the project. These aspects can also contribute positively to the learning outcomes.</p>

Objective | Description
-- | --
Implementing messaging events | The system includes a connection to a cloud-based message queue. However, no events are currently being sent through it to facilitate processes. We recommend starting with this once an initial understanding of the messaging concept has been explored. For channel and event design, refer to the "Keuzes.docx" document.
Distinguishing between training and exams in the examination service | The examination service currently has limited functionality to differentiate between training and exam concepts. A dedicated analysis could be conducted, and this functionality could be developed accordingly.
Production environment & deployment | Currently, the system runs in a local Docker environment using the shared script. Various studies have explored why Azure might be a suitable environment for cloud deployment. Progress could be made in this area.
Logging, monitoring, and alerting | As a follow-up to the production environment, logging, monitoring, and alerting are crucial next steps. Few analyses or experiments have been conducted in this area, making it an excellent step for the DevSecOps process.
Integration testing between services | To demonstrate integration between the different microservices, integration tests could be developed that combine various microservices. For instance, a Docker image could be introduced during a pipeline. No research has been conducted on this yet.

</body></html><!--EndFragment-->
</body>
</html>

# Currently W.I.P.
* Integrating the back-end funcionality into the front end.