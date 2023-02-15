# This is an example of the GitHub issue form filled out for a business idea

First, it might be a good idea to read over the following HOWTO document: https://github.com/PHACDataHub/project-intake/wiki/%F0%9F%93%9D-Filling-out-the-Issue-form-template-for-an-Epic-Product

## Where to start ❓
### Picking a milestone
Lets start thinking about a certain milestone we're brainstorming around. My personal interests are around software development, web applications, cloud, and machine learning / AI so I think I'll take a look at the fictional _**M99 - Create a real-time Dashboard web application that provides AI computed metrics about the health of Canadians by Q4 2024**_ milestone.

### Exploring what is out there, what a possible outcome could be, and/or what we could do to advance this milestone 👀
I think _one of the many_ good outcomes or **products** of this milestone could be a data governance document that details all the metrics that Canadians and epidemiologists would deem valuable. This should be the EPIC or Product.

> _NOTE: some other examples could be "A framework document about onboarding other datasets within the environment", or even "An engagement with outside teams to aggregate the needs of others". These are all outcomes or products of the milestone that could help advance it's completion._

## Now that we have a general idea, lets fill out the form to tell others of our brilliant idea ❗
### How do I find and get general information about the form?
See the following link: https://github.com/PHACDataHub/project-intake/wiki/%F0%9F%93%9D-Filling-out-the-Issue-form-template-for-an-Epic-Product

## Lets fill this out together 👥

### Title
I think a catchy title would be something like: _Data governance document that details all the metrics that Canadians and epidemiologists would deem valuable_

![image](https://user-images.githubusercontent.com/39421227/219136679-c3735484-3c31-4fea-ad20-77c06937e51d.png)


### Suggester Name
_Ben Butmir_

![image](https://user-images.githubusercontent.com/39421227/219132457-9379aebc-c84e-47c8-a15f-7cf63c01a94c.png)

### Milestone
We've discussed this above and have chosen the _**M99 - Create a real-time Dashboard web application that provides AI computed metrics about the health of Canadians by Q4 2024**_ milestone.
> _NOTE: This is a fictional milestone, so I will just select "M1 - Establish a governance Secretariat" in this example below._

![image](https://user-images.githubusercontent.com/39421227/219136764-f7f2238e-6f72-418f-a02c-1c6f69445d3b.png)


### Problem Statement
What would be the issue we're trying to solve in a single sentence? Maybe something like: _We currently don't have any modern web application that displays AI generated metrics within a PBMM environment._

![image](https://user-images.githubusercontent.com/39421227/219132654-7da6019f-799b-4c49-bef6-9b79caa24810.png)


### Desired Outcome Summary
If we were to describe what the desired outcome was, how would we frame this? Is this different than the title? It is intended to be different but can be the same. I think I good value proposition is: _We would have a modern full-stack application that can query a GraphQL backend to display AI computed data_

![image](https://user-images.githubusercontent.com/39421227/219132688-85b26f6c-18b9-419d-a5b7-c858939886a7.png)


### Detailed description
This can be as long as you'd like and with as much information as you'd like! The more the merrier! For me, I want to include some information here about some technologies I am thinking of which could be cool to include.
Lets write something like: _An accessibility friendly and modern front-end like Chakra/React. We could use something like Docker to containerize the application and lean more towards to the microservices framework and Kubernetes. We can look into Django into the main controller since it's currently being used within PHAC and is **somewhat** modern. I think it would be good to have something like a PostgreSQL back-end and pgAdmin interface which is fed through an Apollo GraphQL API to the front-end._

![image](https://user-images.githubusercontent.com/39421227/219132741-f0465382-516e-4d5b-a994-8ae9bce9432e.png)


### Feature List
Now that we've got the general idea of what FEATURES the EPIC will need to be 'complete'. This is a good chance to start breaking down the product/epic into it's smaller components. Lets take a look at our detailed description and start from there.
- A modern and accessibility compliant front-end such as Chakra and React
- A PostGreSQL database
- An Apollo GraphQL API
- Django controller to connect all the pieces
- Docker to containerize the application
- Kubernetes in GCP to deploy the web application

![image](https://user-images.githubusercontent.com/39421227/219132860-290bfccf-093b-49c2-aa92-4f523d1073b3.png)


> _NOTE: The reason this is such an important section is that we can take these features and break them down even further into smaller, more tangible work items or USER STORIES. For example, some of the User Stories for the first Feature in the list could be:_

> As a User, I want to be able to log in and out of the application, so that I can control my own access.

> As a User, I want to be able to see a home page with some basic metrics displayed in a graph, so that I can see the important information right away.

> As a User, I want to be able to navigate properly using the 'Tab' key, so that I can utilize the accessibility requirements set by the government.

### Dependencies
I don't currently think this product will have any so we can leave this blank for now.

![image](https://user-images.githubusercontent.com/39421227/219132956-fa40ae4a-052d-4497-b0e9-a8982a525039.png)

### Potential Labels
I think the only area this might be a part of right now would be Technology. So I'll select _Area: Technology_

![image](https://user-images.githubusercontent.com/39421227/219133521-bb3097b7-406a-4a1f-a9ad-4479d28f6651.png)


## Completed form ✨
If you'd like to see the actual completed issue once it's complete you can see it here:
https://github.com/PHACDataHub/project-intake/issues/17