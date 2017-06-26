# Welcome to the chiang-megan-webdev wiki!

## Overview

This project aims to create a web application that tracks the colony status of over 50 transgenic mouse lines across 2 different facilities. As the manager of a laboratory that uses murine models to study the neurocircuitry behind various senses and behaviors I provide the specimens that all the postdoctoral researchers and graduate students seek, and this web app will make the process digital and easy to work with. There are two main functions this web app will serve: 1. to allow the admin (me) to better view and record the statuses of my mouse lines, and 2. to allow users to see what I have and make their requests. 

For the admin the web app will track the available litters each line has, list all the available mice on standby per line (and their birthdates if they exist), state the number of breeder cages per line, when the breeder cages were started, and show the backcross generation of each line. The domain objects are mouse line info and user requests. When the users see my list of mouse lines and all its supporting info they can better plan out their experiments and enable me to coordinate with them their cohort size and the time frame of when their experiments can begin. This web app will streamline the process of requesting mouse lines from me, since instead of sending me random emails or catching me in the hallway for a chat, users can now go to a centralized web page that will allow them to see if their desired mouse line is ready for the taking. 

The domain objects that concern the users are the request(s) that users can make to the admin, and their own profiles. Users can register themselves and edit their own profiles. On top of their own profiles they can make multiple requests and see other users' requests, but they cannot delete these requests. The admin and _only_ the admin can perform all CRUD operations on the list of mouse lines, requests, AND users. This is to allow members from other laboratories make requests that can be approved, but because these people are not within my laboratory they will be removed after the special request is done. In the requests that users post they can specify the number of mice they require, if they only want mice of a particular sex, age, or number, and if they have a particular room to deliver the mice to. 

_____________________________
For each human user, list at least 2 relations with other users

______________________________
For each human user, list at least 2 relations with domain objects

______________________________
For each domain object, list at least 2 relations with other domain objects

