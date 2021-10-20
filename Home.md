# Objective
Build a web page so that the data collected at the Station can be visualised and downloaded by all, and uploaded by registered users. 

# Components 
1. Database to store the data and the user registration details 
2. User login and registration sub-system
3. Data upload sub-system using forms and automatic daily uploads via FTP or something like that 
4. API to render forms and to serve data in JSON format
5. Dashboard sub-system to visualise the data

# Database engine
I used the information in the following web page for my decision  
[SQLite](https://www.sqlite.org/whentouse.html)
 

I decided to use SQLite for the following reasons:  
1. Database is likely to be less than one terrabyte so SQLite can manage this easily
2. There is an advantage in having the database as a single file that can be copied to other users 
3. The data are uploaded daily so very few concurrent writers to the database 
4. Less setup for the application since you do not need to install the client/server application (postgreSQL) on the host machine  

# Client-side vs server-side rendering
I used this discussion paper [Client vs server side rendering comparison](https://www.diva-portal.org/smash/get/diva2:1106836/FULLTEXT01.pdf  )  
and this article [Client side rendering and how it works](https://www.freecodecamp.org/news/what-exactly-is-client-side-rendering-and-hows-it-different-from-server-side-rendering-bd5c786b340d/)  

I decided 
1. To manage all security and user registration on the server using Flask and extensions because this cannot be done on the client side
2. To have end-points that serve JSON format data to the client side web pages because this gives me a better chance to make interactive figures for the Dashboard and at the same time allows others to build applications that also accesss the data 

 

  

 




