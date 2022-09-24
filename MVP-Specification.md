# MVP Specification
## Introduction
This document will specify the requirements and design for our MVP. This version 1 is the minimum functioning product we can offer for our users so that we can gain feedback. 

## Requirements
- The system shall only allow authenticated users to use the app
- The system shall allow the user to upload a file within 1 second of page load
- The system shall return a sharing link to the user immediately after upload
- When the sharing link is requested, the system shall return the file for download
- The users should be able to memorize the sharing link within 30 seconds 
- The system shall remove the file and sharing link after 24 hours have passed

## Architectural Diagram
Simple monolithic web application with file storage and a database. 

![](https://user-images.githubusercontent.com/90533822/190539394-69c9feda-d488-47a8-b840-5ffc161dd81b.PNG)

## UI Mocks
Adams Initial Proposal:![](https://user-images.githubusercontent.com/90533822/190537918-332578fe-bfdd-458f-bc24-062c6b1c96eb.png)

Jacks Idea: https://www.figma.com/file/OlqHkRkmZXuHbGQtaYv6X3/QuickNoteJackVersion?node-id=0%3A1 

## Financial Analysis (Rough Notes will Clean Later)

Assuming we charge 5$ per month to use our app. We could provide roughly 50 GB of S3 storage. Base storage cost in s3 is 0.023$/GB. For 50 GB the cost would be around 1.15$. So 1.15$ per user. Each upload and download costs 0.005 $. Bandwidth costs are free for upload but download is 0.09/GB. If a user uses the full 50 GB and downloads 50 times, then the cost would be 0.09 * 50 * 50 GB = 225$. This case is very extreme but shows the need for a bandwidth cap on our project. A more realistic use case is where all 50 GB is downloaded 3 times. 

0.09 * 50 * 3 = 13.5
13.5 * 1.5 = 20.25

So we would need to charge a subscription of about 20$ for 50 gb to be profitable.  

x is storage we offer in GB  
1/3 is the percent of revenue that is server cost  
5$ = (0.09GB/$ * x * 10)/1.5  
x = 5$ * 1.5/(0.09GB/$ * 10 uses)  
x = (5$ *1/3 * 1/((0.09$/GB * 10)+0.023$/GB)  
x = 3.6 GB  

If we want a simple payment system, we could offer 4 gb and 10 downloads for 5$ per month. This analysis assumes we want to use S3 for storage, it could be cheaper to use another platform. GCP is much more expensive for our use case as it charges 0.11$/GB for network usage. Linode seems much cheaper as it doesn't seem to charge for network costs, more research is required.