Welcome to the 1batch wiki!

**[1batch.co](https://1batch.co)** is an open source photo-sharing app where you publish up to 8 photos together in one "batch". It has less than 100 lines of client-side JavaScript (plus jQuery) and less than 1,000 lines of server-side code, written in NodeJS.

## Origins

1batch started as my idea for a mobile app on Christmas 2015. I couldn't imagine it "becoming profitable" or "going viral"; it was definitely not a quit-your-day-job moment. But as I wrote it, I was finally making reusable, practical code for pain points like setting up a login, OAuth with PassportJS, uploading photos with S3 and Cloudinary... features which are essential to most apps, but woefully unexplained or poorly exemplified in current documentation.  There were times that it was hard for me to continue on 1batch because PassportJS plugins were confusing, or the guides for file uploads in Express were outdated. Meanwhile, I was seeing a crop of new apps warning that "the state of web development in 2016" was a minefield of complicated, competing frameworks. I've used some Angular and React code in my own apps, but knew that a simple social app could exist without any of that. 1batch was a chance for me to resolve the technical issues and explain how to make a simple web app.

## Layout

### Getting started in JavaScript and NodeJS

If you haven't written JavaScript and jQuery code before, you ought to do that before diving into this guide. Some resources include Codecademy, CodeSchool, and books.

If you haven't written code for NodeJS before, first check out my guide to publishing a module on NPM, [Scraping by in NodeJS](https://github.com/mapmeld/scraping-by-in-nodejs).

### Install Prerequisites

Install git, NodeJS (4 or 5), and MongoDB.

Developers need to install a lot of different software, and some software requires other software to be installed before it. On a Mac, I use [Homebrew](http://brew.sh/) to install everything. On Linux, the computer comes with a package manager, but install instructions depend on if your machine is Ubuntu, Fedora, or another type of Linux.

### [[1. Setting up your app]]

### [[2. Setting up the basic Express server]]

### [[3. Storing data in MongoDB]]

### [[4. Logging in with PassportJS]]

### [[5. Logging in with a Google Account]]

### [[6. Uploading to Cloudinary]]

### [[7. User profiles and publishes]]

### [[8. Following and blocking other users]]

### [[9. Show Posts in a News Feed]]

### [[10. Testing with Mocha and Supertest]]