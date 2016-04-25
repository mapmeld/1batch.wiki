Welcome to the 1batch wiki!

**[1batch.co](https://1batch.co)** is an open source photo-sharing app where you publish up to 8 photos together in one "batch". It has less than 100 lines of client-side JavaScript (plus jQuery) and less than 1,000 lines of server-side code, written in NodeJS.

## Origins

1batch started out as a mobile web app concept. I couldn't see it becoming profitable, but it involved making reusable, practical code for common pain points: setting up logins, uploading photos, managing user relationships... These core features of any app, are left unexplained or with partial examples in documentation around the web.  There were times that it was hard to continue writing 1batch because PassportJS plugins were confusing, guides for file uploads were outdated, and moving code to the new Koa framework isn't well-documented. Meanwhile, I was seeing a crop of new posts warning that "the state of web development in 2016" was full of overcomplicated front-end frameworks. A simple social app can still exist without Angular or React. 1batch was a chance for me to resolve the technical issues and explain how to make a simple web app.

## Layout

### Getting started in JavaScript and NodeJS

If you haven't written JavaScript and jQuery code before, you ought to do that before diving into this guide. Some resources include Codecademy, CodeSchool, and books.

If you haven't written code for NodeJS before, first check out my guide to publishing a module on NPM, [Scraping by in NodeJS](https://github.com/mapmeld/scraping-by-in-nodejs).

### Install Prerequisites

Install git, the latest version of NodeJS, and MongoDB.

On a Mac, I use [Homebrew](http://brew.sh/) to install everything. On Linux, the computer comes with a package manager, but install instructions depend on if your machine is Ubuntu, Fedora, or another type of Linux.

### [[01. Setting up your app]]

### [[02. Setting up a basic KoaJS server]]

### [[03. Storing data in MongoDB]]

### [[04. Logging in with PassportJS]]

### [[05. Logging in with a Google Account]]

### [[06. Uploading to Cloudinary]]

### [[07. User profiles and publishes]]

### [[08. Individual Images and Commenting]]

### [[09. Following and blocking other users]]

### [[10. Show Posts in a News Feed]]

### [[11. Testing with Mocha and Supertest]]

### [[12. DigitalOcean and LetsEncrypt HTTPS]]