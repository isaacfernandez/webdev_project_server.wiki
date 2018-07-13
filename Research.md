# Possible project plans

## Idea 1: Yelp, but for Liquor

### Problem Statement: 
Millenials expanding their tastes beyond mass-market products and are very adventureous in their tastes. However, there are few ways for newcomers to help become an experienced, 'sophisticated' consumer. 
### Target Audience:
Millenials, newly-legal drinkers, and others who have a wide range of tastes and are looking for suggestions on what kind of bottles to acquire. These crowd is experienced with using technology, but places a high value on ease of use and aesthetic presentation
### Solution Proposal:
A website to serve as a jumping off point for users to explore what their next drink will contain. The website would provide two main features: An inventory / experience repository so that users can keep track of what they have tried and store their notes, and an exploratory feature to allow users to see what they haven't tried and what other people thought of them.
### Data source(s): 
SWILL, Drizzly have experimental APIs. Alternately, can scrape searches through various market websites (e.g, ABC stores) to estimate liquour prices. In the case of Swill or Drizly, this would also allow us to integrate buying capabilities through their APIs. Wikipedia can be used for background information to be displayed alongside major categories (vodka v. whiskey v. rum) to provide a non-commercial source for background information.

## Idea 2: 
### Problem Statement:
News consumption has become complicated, with the social aspects of sites like facebook or reddit hampering the effectiveness of news spreading. The comments and discussions are not necessarily a good use of time or resources.
### Target Audience:
The target audience is anyone interested in staying in touch with news as well as what information others are consuming, without the extra comments.
### Solution Proposal:
A website that allows users to subscribe to news feeds, allowing them to stay up to date on trends and recent news. Users can create their own feeds (and be creators), subscribe to others' activity (and be followers), and subscribe to feeds (and be consumers).
### Data source(s):
The main source of data to provide this service and related information will be the NewsBlur API. There are other competitive feeds, and APIs for the NY Times, Reddit, and others, which could also be used to add more variety to the site.


## Idea 3: Productivity Tool Connector
### Problem Statement:
Managing productivity systems is difficult. Standard productivity tools include email, a calendar, and a task management system. While someone may use many more, these three are often considered a baseline requirement in corporate environments. Use of these systems together often means manually moving information between them. For example, scheduling tasks and a subsequent follow-up meeting on the calendar after receiving a request in an email.
### Target Audience:
The intended user is individuals who struggle to effectively manage productivity systems. This may look like using unnecessary time on this management, making mistakes, or failing to follow through on plans. The user is familiar with the use of software tools, likely is a working professional, and relies on communication and collaboration with others to complete their job. This person, or the company who employs a group of these people, would also be the customer.
### Solution Proposal:
A web-based application to retrieve information from these three productivity tools, display it all in one dashboard, and provide intuitive functionality to connect the services. The utility of the three tools individually will be preserved and effectively presented, while enhancing the experience through additional features. For example, adding functionality to automatically create a calendar event with the content, recipients, and subject of an email.
### Data source(s):
Google Gmail API, Google Calendar API, Google Tasks API. These three pieces of software all provide API access to retrieve and store information. Implementing the project using these three pieces of software will be a valuable test in the utility and workflow of the solution. Should this prove successful, compatibility with different pieces of software can be explored.