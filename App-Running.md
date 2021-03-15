Express+NodeJS+EJS App creation

Step 1: Create a project with express and nodejs

![1](https://user-images.githubusercontent.com/79540472/111097046-fe1f7980-84fd-11eb-8a0b-b8cfaeb603b2.png)

Step 2: Install all the required dependencies using npm i express mongodb mongoose ejs

![2](https://user-images.githubusercontent.com/79540472/111097049-024b9700-84fe-11eb-8c3a-d1f1dde46672.png)

Step 3: Create database for this app using mongodb atlas and also create collection and insert data into the collection by following the steps in the given URL 

Step 4: Copy the connection string and add it to the created app and retrieve data created from the database and it can be verified by using the localhost/db url

Step 5: Push your code to the github repository and make it public

![3](https://user-images.githubusercontent.com/79540472/111097050-02e42d80-84fe-11eb-9b67-8bb4e53c1c4a.png)



![4](https://user-images.githubusercontent.com/79540472/111097052-02e42d80-84fe-11eb-8cc1-9fc61de0bd11.png)

![5](https://user-images.githubusercontent.com/79540472/111097053-037cc400-84fe-11eb-9f1c-f37f0936cac4.png)


Step 6: Create heroku app in the ide terminal with the following commands

a) heroku login

b) heroku create <appname>

c) git push heroku master

d) heroku ps:scale web=1

e)heroku open