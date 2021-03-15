Express+NodeJS+EJS App creation

Step 1: Create a project with express and nodejs

![1](https://user-images.githubusercontent.com/79540472/111097046-fe1f7980-84fd-11eb-8a0b-b8cfaeb603b2.png)

Step 2: Install all the required dependencies using npm i express mongodb mongoose ejs

![2](https://user-images.githubusercontent.com/79540472/111097049-024b9700-84fe-11eb-8c3a-d1f1dde46672.png)

Step 3: Create database for this app using mongodb atlas and also create collection and insert data into the collection by following the steps in the given URL 

https://github.com/AbinayaSwaminathan/ExerciseN1/wiki/MongoDb-Database-Creation

Step 4: Retrieve data created from the database and it can be verified by using the localhost/db url


![3](https://user-images.githubusercontent.com/79540472/111097050-02e42d80-84fe-11eb-9b67-8bb4e53c1c4a.png)

![4](https://user-images.githubusercontent.com/79540472/111097052-02e42d80-84fe-11eb-8cc1-9fc61de0bd11.png)

![5](https://user-images.githubusercontent.com/79540472/111097053-037cc400-84fe-11eb-9f1c-f37f0936cac4.png)

Step 5: Push your code to the github repository and make it public

Step 6: Create heroku app in the ide terminal with the following commands

a) heroku login

![1](https://user-images.githubusercontent.com/79540472/111098483-ca921e80-8500-11eb-91ad-0caa6c9a4e05.png)

b) heroku create <appname>

![create](https://user-images.githubusercontent.com/79540472/111098488-cb2ab500-8500-11eb-9696-e7bb9826b4c5.png)

c) git push heroku master

![push1](https://user-images.githubusercontent.com/79540472/111098479-c960f180-8500-11eb-9e84-f4ddc99330fd.png)

![push2](https://user-images.githubusercontent.com/79540472/111098480-c960f180-8500-11eb-9ff5-41336e6ec66e.png)

d) heroku ps:scale web=1

![scale](https://user-images.githubusercontent.com/79540472/111098482-c9f98800-8500-11eb-8334-b43a5a89adfa.png)


e)heroku open

![oepn](https://user-images.githubusercontent.com/79540472/111098478-c8c85b00-8500-11eb-85e5-55536bc2e0db.png)

Step 3: Now you can view the app running successfully using the URL link

https://exnone.herokuapp.com/
https://exnone.herokuapp.com/db

![appdbrunning](https://user-images.githubusercontent.com/79540472/111098485-ca921e80-8500-11eb-93a9-916e4b6a01dd.png)

![apprunning](https://user-images.githubusercontent.com/79540472/111098486-cb2ab500-8500-11eb-9fa7-6b146be4b117.png)

Step 4: Screenshot of exnone running successfully on heroku cloud running on free dynos and web npm start being the main page

![herokuaccount](https://user-images.githubusercontent.com/79540472/111098711-4c824780-8501-11eb-80cc-76585082d61a.png)


