In this tutorial we will add a user to your application and use this user to show protected data.

**Note:** All data used via our data API is protected by default. While using our data API there is no way to show data public for now. We will start implementing authorization as soon as possible.

## Steps

To authenticate your data, we'll follow these steps:

1. Create a user model
2. Add properties
3. Add user
4. Show protected data in your app

## Create a user model

Create a data model and name it: `Application user`.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/authentication_tut_1.png)

## Add properties

1. Create a property of type `Email address` and name it `email`. Make sure to check: `Validate presence` and ` Validate uniqueness`.
2. Create a property of type `Password` and name it `password`.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/authentication_tut_2.png)

## Add user

Create a grid of the `Application user` model in the backoffice. Then add a record.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/authentication_tut_3.png)

**Note:** Make sure to fill in an `email` and `password`.

## Show protected data in your app

Create a page in the Page Builder and use a component which uses our data API. In this example we use the Data Table.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/authentication_tut_4.png)

When you click the play button, your application compiles and your page loads. However, instead of seeining our page, we now see a login screen. Fill in the credentials of the user you just created in the `Application user` model and click `Login`.

Our data now shows in the Data Table.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/authentication_tut_5.png)
