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

### Methodology
An idea on this analysis is that the app should be a business. If it cannot generate revenue, then it cannot survive. To make a very rough analysis, I assume that 30% of revenue is operating expenses, 30% should be labor and 30% should be profit. This is an ideal situation, but helps to analyze what the business/app needs to be successful. 30% profit may be idealistic, but it's important to have a strong margin so money is not accidentally lost on this app.  These numbers should be more carefully analyzed in the future depending on the situation. 
### server costs
#### AWS
Assuming we charge 5$ per month to use our app. We could provide roughly 50 GB of S3 storage. Base storage cost in s3 is 0.023$/GB. For 50 GB the cost would be around 1.15$. So 1.15$ per user. Each upload and download costs 0.005 $. Bandwidth costs are free for upload but download is 0.09/GB. If a user uses the full 50 GB and downloads 50 times, then the cost would be 0.09 * 50 * 50 GB = 225$. This case is very extreme but shows the need for a bandwidth cap on our project. A more realistic use case is where all 50 GB is downloaded 3 times. 

0.09 * 50 * 3 = 13.5
13.5 * 1.5 = 20.25

So we would need to charge a subscription of about 20$ for 50 gb to be profitable.  

x is storage we offer in GB  
3 is the revenue factor. Hosting costs should be roughly 1/3 revenue

5$ = (0.09GB/$ * x * 10 + 0.023 * x)*3    
x = (5$ *1/3 * 1/((0.09$/GB * 10)+0.023$/GB)  
x = 3.6 GB  

If we want a simple payment system, we could offer 4 gb and 10 downloads for 5$ per month. This analysis assumes we want to use S3 for storage, it could be cheaper to use another platform. GCP is much more expensive for our use case as it charges 0.11$/GB for network usage. Linode seems much cheaper as it doesn't seem to charge for network costs, more research is required.

#### Self Hosted
Self hosted could be much cheaper, especially while developing the project. Jack owns a raspberry pi and can set up a server on his home network, then get a 20$ 2 tb hdd. The 2 risks are 1. scalability in the future. By managing our own infrastructure the app will not scale  if demand spikes. 2. Jack's upload speeds will be gone. The raspberry pi will need to monitor itself.

Just like in the cloud option, bandwidth is the most expensive thing. If it's on Jack's home network, it will consume most or all of his bandwidth on downloading a large file. Upload speed on network is 10 mb/s, hdd read speed is around 50 mb/s. 

10 mbps *0.125 (mb/s)/mbps 1 gb/1000 mb  = 0.00125 GB/S 
0.00125 GB /S upload from server or 800s/GB 13 mins/GB using all of home network bandwidth.

On a home network, we would need to cap the file size to less than 100 mb. 100 mb should send in about 10 seconds. 

However most files should be much less than a gb. Our main target is the 8-100 mb range of large pdfs or documents. Text could be significantly less.


upfront cost = 40$ 2 2tb HDD + 140$ raspberry pi = 180$  
internet = 70$/month internet  
pi cost per month with expected failure date at 7 years = -140/(7*12)  
2 tb hard drive monthly cost with expected failure date at 3 years = 40$ /(3*12)  
Time cost to repair hard drive on failure = 8 hrs * 40$/hour /(3*12) = 8$  
monthly net revenue = -140/(7*12) -(70) + (5  * x) + -(8 * 40 /(3 * 12))  
17 clients to break even, 51 to have small healthy revenue.   

### Labor Costs

Over 8 months, there will be 5  people working on the app for 12 hours per week. The labor costs of the project are easily the largest part of the cost. 

12 person-hours/week * 3 weeks/month * 8 months * 5 people = 1440 hours
1440 hours * 40$ per hour = 58000.



