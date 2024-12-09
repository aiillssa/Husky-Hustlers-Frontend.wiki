## For Frontend contributions:
### How to obtain source code: 
Navigate to the [Husky Hustlers Frontend Repository](https://github.com/aiillssa/Husky-Hustlers-Frontend) and clone it. Then, open the README.txt file. From there, open the terminal and navigate to the project’s directory (you should be in ../Husky-Hustlers-Frontend/frontend/ ) and run all the download commands listed in the README file.

### Directory layout:
The code to run the client code is found in the /frontend directory. Within this directory is the src directory, which contains all of our code. Within /src, we have multiple files and directories.

**/components:**

* This directory contains all of our components.

* /addBusinessPageC: contains all the components for our “Add Business” Page. This includes custom button components, input fields.

* /BusinessPageC: contains all the components for our “My Business” Page. This includes an editing button and a delete store button.

* /HomePageC: contains all the components for our “Homepage”. This includes our custom components for display of category buttons and search bar.

* Navbar.tsx & Navbar.css: Navbar.tsx contains the components of our navigation bar and Navbar.css contains the styling linked to it.

* /UploadC contains the components of our image uploading. This includes the users store banner image, the users store icon image, and the users product photos in their store.

* /UploadBannerFormC contains the component & styling to upload banner image

* /UploadeHomepageIconC contains the component & styling to upload homepage store icon image

* /UploadProductImagesC contains the component & styling to upload all the seller’s product images along with captions and prices

* /ProductsGridC contains the component & styling to display all the seller’s product images, captions, and prices


**/pages:**

This directory includes all our pages for our web app:
Add Business Page: displays a form that will allow users to add their business
Homepage: displays a matrix of all the businesses and allows users to search by filter
Login page: a login page that forces users to login before having access to any other pages
Profile page: displays all the user’s information
My Business page: shows the user’s business. If the user does not have a business set up, then it has a button component that directs the user to the Add Business Page

**/utils:**

This directory contains all our api routes with the server.

**App.tsx**

This file maintains the rendering of all our pages.

**Index.tsx**

This file is the root display page that will use App.tsx to render the display.

### How to Build the Software:
Make sure you have cloned the repository and downloaded all the dependencies listed within the README file. Then run:

`npm run build` to build the application, and/or 
`npm start` to run the application

### How to test Software:
Run `npm run test`.

### How to add new tests:
Go into the testing file (will be added with what directory it’s in once we set it up) to write the tests. When naming the tests, we will use camelCasing, mentioning the specific route or method it’s testing. 

Eg. retrieveListOfBizzesTest

If there are multiple versions of the same “test” (ie. they test the same route/method), including the specific case it’s testing. 

Eg. retrieveEmptyListOfBizzesTest, retrieveNonEmptyListOfBizzesTest

If it’s testing the same route/method and the same input/output case, then make a note at the very end of the test name with the number of iterations that test is testing on.

Eg. retrieveNonEmptyListOfBizzesTest1, retrieveNonEmptyListOfBizzesTest2

Additionally, on top of all test headers, make sure to add a comment of what the test handles (route/method, case/special cases, and iteration) , any inputs it requires, and any additional information that could be important to understand what the specific case the test is testing.

### How to Build release of the software:
Make sure to call the build code to run all tests (because we are moving our code from React.js to Next.js, this is not set up within our new Repo. This will be updated with the build code once we’ve finished setting everything up)

## For backend contributions:
[Backend Developer Documentation](https://github.com/aiillssa/Husky-Hustler-Backend/wiki/Developer-Documentation) Visit this link for back-end contributions!
