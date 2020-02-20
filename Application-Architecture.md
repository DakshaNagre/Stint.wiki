# **Introduction:**

Microservice architecture will be used to separate the responsibilities with the presentation and business logic. The UI is implemented using React(JavaScript) and the business logic(backend) is developed using Flask(Python).

Heroku is used for hosting the application online for public access.

## **Communication among micro-services**

![Architecture Diagram](https://github.com/DakshaNagre/Stint/blob/master/architecture%20diagram.png)

UI communicates with the backend through REST API calls and the backend returns a JSON object in response. The role of UI is to present the data and enable users to interact with it. The backend API will lift the load of business logic, communication with the database and upload images to Amazon-S3.

## **CronJob**

The cronjob runs for every 10 minutes and checks the database for notifications and then triggers notifications through AmazonSES to send emails and/or Firebase Cloud Messaging to send push notifications to android device.