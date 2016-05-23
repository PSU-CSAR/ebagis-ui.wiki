# Developing for this project

This project makes use of many technologies to make development easier. However, this also means the project has many dependencies. Namely, the project makes use of the following (this is not a comprehensive list):

- typescript
- angular.js & angular packages
- bootstrap/sass


Development requires many dev tools to manage these dependencies and run the build process. Therefore, the development dependencies include:

- node.js
- gulp
- bower
- typings


## Notes on the project initialization and structure

Yeoman was used to create the base project, specifically the [angular-typescript-gulp] (https://github.com/danwild/generator-angular-typescript) generator. I do not have any background with angular so I am trusting the project structure this generator laid out.

All the source files for the project are in `public/src`. Here, each directory represents an angular module. For example, the main app module is in `app/`, and the auth module is in `auth/`. Each module directory contains a `.ts` file of the same name with the module definition, and can have `services/`, `controllers/`, and `/views` directories for each of those pertaining to the module.

If the last sentence was confusing, then you don't know angular. Start here: https://docs.angularjs.org/guide/concepts. Also checkout http://campus.codeschool.com/courses/shaping-up-with-angular-js/.

All of this project's installed dependencies are included in the git repo. The decision to include these files is a fairly controversial topic, but I made the decision to include them. [This article](https://addyosmani.com/blog/checking-in-front-end-dependencies/) makes a good case for when and when not to include dependencies with a project, and I happen to share the author's opinions on the subject. While advances in tools like bower, etc. has made some of these points less relevant, I believe including the dependencies makes deployment and development easier for those that don't have specific knowledge of these tools. I believe this is a reasonable trade-off for the larger space requirements.

Note that these dependencies do not include development dependencies. Please see below for the steps to setup a development environment.

### gulp vs grunt

Based on a quick overview of these two competing technologies, I determined gulp was the best choice for a new project that was not already dependent on grunt. I, personally, do not have much experience with either, so the basis of this choice was primarily my perception of which appeared to have the best balance of user-friendliness and power. gulp won. If you're a grunt diehard I'm sorry.


## Setting up a development environment

As the dependencies are included in the repository, setting up a development environment only requires installing the development dependencies and cloning the repository.

1. Install the LTS node.js release for your platform using your preferred method ([download the package](https://nodejs.org/en/), or on mac use [`brew`](http://brew.sh/).)

2. 

<--this is in progress-->