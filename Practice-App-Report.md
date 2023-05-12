# Practice App Report (Group 5)
### Contributors

- [Ali Başaran](https://github.com/bounswe/bounswe2023group5/wiki/Ali-Başaran)

- [Alperen Bırçak](https://github.com/bounswe/bounswe2023group5/wiki/Alperen-B%C4%B1r%C3%A7ak)

- [Arda Kabadayı](https://github.com/bounswe/bounswe2023group5/wiki/Arda-Kabaday%C4%B1)

- [Bilal Atım](https://github.com/bounswe/bounswe2023group5/wiki/Bilal-At%C4%B1m)

- [Can Uzduran](https://github.com/bounswe/bounswe2023group5/wiki/Can-Uzduran)

- [Çisel Zümbül](https://github.com/bounswe/bounswe2023group5/wiki/%C3%87isel-Z%C3%BCmb%C3%BCl)

- [Deniz Ünal](https://github.com/bounswe/bounswe2023group5/wiki/Deniz-%C3%9Cnal)

- [Ege Ekşi](https://github.com/bounswe/bounswe2023group5/wiki/Ege-Ek%C5%9Fi)

- [Halis Bal](https://github.com/bounswe/bounswe2023group5/wiki/Halis-Bal)

- [Harun Sami Çelik](https://github.com/bounswe/bounswe2023group5/wiki/Harun-Sami-%C3%87elik)

- [Mehmet Said Yolcu](https://github.com/bounswe/bounswe2023group5/wiki/Mehmet-Said-Yolcu)

- [Zeynep Baydemir](https://github.com/bounswe/bounswe2023group5/wiki/Zeynep-Baydemir)


# 1. Executive Summary
## 1.1 Summary Of Project

Our practice app is a game application that uses a combination of 12 POST and 12 GET methods to gather information from users and make requests to an external API. The response that is received from the external API is then stored in a database and can be accessed using the GET methods. The application requires users to enter their email addresses to access the APIs and corresponding collections from the database.

The POST methods are used to make requests to an external API and insert the response to database. Each method corresponds to a different functionality. For example, users may want to search for games based on the category. In this case user email, category and the response that is returned from [FreeToGame Api](https://www.freetogame.com/api-doc) will be inserted to database. Or user may want to get some game suggestions from ChatGpt based on the given enjoyed games and preferred game type inputs. In this case user email, category and the response that is returned from [ChatGpt Api](https://platform.openai.com/docs/guides/chat) will be inserted to database.

The GET methods are used to retrieve data from the database based on the user's email address. Each functionality(endpoint) has its own collection within the database. For instance, if the user wants to see previous game suggestions, they can send a GET request to our /suggestion endpoint to display the history of responses they got.

The frontend of the application serves as the interface allow users to enter their email addresses and make requests to our APIs. Our frontend is basic and user-friendly. You can easily navigate between functionalities by using the navigation that is located above the pages. Users can also enter data for the different functionalities using input fields. Once the data is submitted, the POST request is sent to process the data and store it in the database. After pressing the refresh the GET request is sent to retrieve the response that is returned from external API.

Our database is the storage unit of our application, serving as the repository for all the responses that is collected from external APIs. As a database we decided to use MongoDb because it is faster and flexible. Each collection within the database contains user_email field, allowing the application to retrieve data based on the user's unique identifier.

In conclusion, our practice app is a web-based platform that offers a different functionalities about games to the users. The combination of POST and GET methods, external APIs, intuitive frontend, and optimized database makes the application fast, efficient, and reliable.