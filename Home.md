# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Corey Doss    | 8 | cjdw94@mail.umkc.edu |
| Khalid Dhabbah| 6 | kmdk2t@mail.umkc.edu |

# Introduction
For this lab exercise 3, we will use API files again, and then we are going to search for a specific term, which is the **whole chicken**. To do so, we should sign up in Nutritionix's and IBM's sites, so that we could have our keys and use them in our project. The new goal is to create a login form, where no one should open the page of nutrition and IBM until the sign-in function is done. Besides, we are going to use bootstrap and jquery in our pages to get some great features like letting the site adjust in a variety of screens.

# Objectives
## 1- Installation
- Install bootstrap.
- Install jquery.
- Install popper.
## 2- Creation
- Create a header component.
- Create a home page.
- Create our page for nutrition and IBM.
- Create the login & register page.

# Design/Implementation
In order to install all the requirements, we are going to use NPM. After we create a new project using Angualrjs CLI in WebStorm, we use the Terminal section for writing NPM commands. To install bootstrap, jquery and popper, we are going to use the following commands.
```sh
# npm install bootstrap
# npm install jquery poppoer.js --save
```
Then we are going to open angular.json to add them there. we we find styles and scripts, we replace them by the following code.

```sh
   "styles": [
              "src/styles.css",
              "./node_modules/bootstrap/dist/css/bootstrap.min.css"
            ],
            "scripts": [
              "./node_modules/jquery/dist/jquery.slim.min.js",
              "./node_modules/popper.js/dist/umd/popper.min.js",
              "./node_modules/bootstrap/dist/js/bootstrap.min.js"
            ],
```
# Input/Output
# Conclusion