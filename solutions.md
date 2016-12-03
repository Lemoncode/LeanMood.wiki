# Solutions breakdown

We wil make a main division in our project:

* Backend: this will contain rest api, data access, server side business logic...
* Frontend: pure front end project (no server side scripting), HTML / JS based.

## Backend

_TODO: Define backend solutions structure, taking into account that we will base it on Express + Mongoose + MongoDB._

## Frontend

We will break the development into three main areas:

* Application: main application, contains the page, specific application components and api interaction (rest layer etc...), business logic....

* Reusable widgets library: we will create a library that will hold the implementation of generic components (e.g. thumbnail components, file upload component). This library could be resued in other projects.

* Markdown library: we are now in the process of evaluating markdown libraries, probably we will need to customize / extend them, this library would be the entry point for this.

We have the following solution structure proposal(*):

![modules](blob/tdModules.png)

 ( * )__**lm** prefix stands for **"LeanMood"**, we will use this to avoid namespace collisions with other libraries.___

An overview of what can hold each of the modules:

![breakdown](blob/tdSampleBreakdown.png)

### Page folder structure

#### First level

* **src**
  * **common**
    * **actions**
    * **components**
  * **model**
  * **pages**
  * **reducers**
  * **rest-api**
  * **validations**

#### Second level

Only for the admin module.

* **pages**
  * **admin**
    * **home**
    * **training**
      * **list**
      * **detail**
    * **student**
      * **list**
      * **detail**
    * **permission**

### Third level

* **pages**
  * **admin**
    * **training**
      * **list**
        * **actions**
        * **components**
          * _listPage.tsx_
        * **containers**
          * _listPageContainer.ts_
        * _index.ts_
      * **detail**
        * **actions**
        * **components**
        * **containers**
        * _index.ts_
    * **student**
      * **list**
        * **actions**
        * **components**
        * **containers**
        * _index.ts_
      * **detail**
        * **actions**
        * **components**
        * **containers**
        * _index.ts_
    * ...
