## Microservices

We have three options in terms of languages
- Java
- PHP
- Python

Each language supports building of Microservices. There are multiple frameworks available for each language.

#### Java
- Spring Boot

Spring Boot is one of the best frameworks out there. Very Stable. Since its Java.. it means you have to compile it first. So, it gives an edge in performance over PHP & Python (as they are both interpreted languages). Has good support from the community.

(I work for a company whose client is a logistic giant and we do build Microservices for them.. and they are built in Spring Boot).

You get a very fine control over things.

#### PHP
- Laravel
- CodeIgniter
- CakePHP
etc.

My suggestion would be to no use PHP. As it requires more resources as compared to other languages. Although, the language is very popular and rich in 3rd party libraries.

#### Python
- Flask
- Django

Python is another great language. Flask is good for making prototypes but not so suitable for building enterprise level applications.

Lets look at Django, It is another great framework for building enterprise level applications and it comes with a lot of prebuilt stuff.. just like Laravel.

## UI

- Vanilla HTML, CSS, JS
- Anugular
- React

I only have experience with Angular.. and not going for HTML, CSS, JS.

We would need someone who knows CSS though.. as I am not good with designing stuff (along with screen sizes).

We can convert our UI to ElectronJS and provide an .exe file for installation. It will open like any other application on user's system.
We can also convert UI to Android using Cordova. We can share APK with the user

## Database

- MySQL
- PostGres
- Mongo
- SQLServer

We have to discuss/decide whether to go for relational database or not.

I have never used MongoDB before. Looks like a good opportunity though.

## Deployment & Pipelines

Where will we deploy all these applications?

We can go for Heroku till the time we are in development phase (as it gives free credits every month).
But for future, we have to consider cloud options.

## Version Control

- GitLab
- GitHub
- BitBucket

Need to discuss about this.

## Requirement/User Story Gathering

We will also need to write down stuff/requirements that we want to build. So that, others who are not from technical background can understand what we are developing.

- Agile
- Kanban
- Waterfall

What is a User Story?
[Click Here to know](https://www.visual-paradigm.com/guide/agile-software-development/what-is-user-story/)


In Kanban, you mark stuff in different categories based on progress.. like a production line.

In Agile, you make user stories and also estimate how much time it will take you to finish the user story. Each user story has to be independent and should deliver a working outcome.

I would suggest an hybrid methodology

We will make user stories, each will have acceptance criterias as well. We will place these user stories in a backlog. Based on priority, we will pick up the stories and will place a tag on it that its in progress. Once finished, we will mark it as done.. once it passes the Acceptance Criteria.

Each Story will further be divided into tasks.

This way we will have everything streamlined. And we can avoid the situations where we forget to implement something.

Platform for writing stories: [Trello](https://trello.com/)
We will be writing user stories and placing them on a chart.

We will be writing user stories feature by feature.
For Example, we need to create user authentication. We will name it **_User Authentication_**. Then we will have multiple user stories to achieve that feature. Once all the stories are done, it means that feature is completed.

Then we move to another feature and so on. But we will have to regularly think ahead of us and keep writing stories for future so that there is always something in the backlog. To make this happen, we can setup recurring meeting over conference voice call, to discuss and groom the stories.
