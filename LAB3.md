# Mean Stack Application
__________________________________________________________________________________________________________________________
# Submitted By:
* ### Team Member - 1 
* ### Name: Sirisha Rella
* ### Class-ID: 43
* ### Team Member - 2 
* ###  Name: Rajeshwari Cholleti
* ###  Class-ID: 08
__________________________________________________________________________________________________________________________
# Objective:
The objective is to develop a application with the following features:
* To create a mongoDB Collection for Registration and Login.
* To implement node module related to the project
* To apply CRUD operations for one of the use cases of the project.
* To deploy application in heroku cloud.
__________________________________________________________________________________________________________________________
# Step:1 Registration and Login page:

This is the registration page of a application. Whenever we click on register button the user details gets stored in mongodb and asks the user to login into the application.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/login.PNG)

User can login here by providing the credentials that he registered.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/login1.PNG)
__________________________________________________________________________________________________________________________
# Step-2: Home page:

This is the **Clarifai** node module we have used to predict the probability of the objects in the image. We can specify any url in the input box. After clicking on Predict Image it **inserts** all the objects and their probabilities in mongodb.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/predict.PNG)
__________________________________________________________________________________________________________________________
# Step-3: CRUD Operations:

User can specify any object name from the predicted objects to **retrieve** data from mongodb
User can click on delete button to **delete** any object from mongodb
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/keyword.PNG)
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/updated_retrieve.PNG)

User can **update** any objects name in mongodb database by clicking on update button.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/update.PNG)
__________________________________________________________________________________________________________________________
### MongoDb Code

This is the registration custom API that uses **insertOne** function to insert user details in database.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/mongoregapi.PNG)

This is the login custom API that uses **find** function to insert user details in database.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/mongologinapi.PNG)

This is the prediction custom API that uses **insertOne** function to insert predicted objects in database.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/mongopredictapi.PNG)

This is the retrieve custom API that uses **find** function to retrieve objects from database.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/mongoretrieveapi.PNG)

This is the delete custom API that uses **deleteOne** to delete objects from database.
Update custom API uses **updateOne** to update objects in database.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/mongodeleteupdateapi.PNG)
__________________________________________________________________________________________________________________________
# Heroku GUI
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/heroku.PNG)
__________________________________________________________________________________________________________________________
# MLab

Mongodb that stores User details and Predicted Objects.
![](https://github.com/RajeshwariCh/CS5551-LAB3/blob/master/mlab.PNG)
__________________________________________________________________________________________________________________________
# Step-4:
**Heroku Link:**

https://gentle-bayou-58310.herokuapp.com/
_________________________________________________________________________________________________________________________
# Video Link:
https://youtu.be/4qrlb43oLzU
_________________________________________________________________________________________________________________________
# Contribution
*  **Sirisha Rella**: Node Module(Clarifai), MongoDB CRUD Operations, Wiki,Video
*  **Rajeshwari Cholleti:** Login-Register using MongoDB, Heroku, Wiki
__________________________________________________________________________________________________________________________
# References:
* https://docs.mongodb.com/manual/tutorial/
* https://www.tutorialspoint.com/expressjs/expressjs_restful_apis.htm



