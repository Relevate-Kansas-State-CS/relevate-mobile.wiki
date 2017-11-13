## **Overview**

"Relevate" primarily utilizes AngularJS/Material, JavaScript, HTML5, and CSS code. It is intended to function on both Android and iOS, and the application is wrapped by the Apache Cordova framework for deployment to these platforms. It relies on Node.js for back-end communication and functionalities, and draws data from a MySQL database.

Additionally, "Jasmine" and "Karma" are used to assist with continuous integration testing, and "Dgeni" to aid with documentation.

### **High-Level Discussion** 

In general, Relevate is intended to eventually offer users a persistently-updating "Facebook-like" environment of various media, articles, and quizzes with the ultimate goal of enriching the user's relationships via the benefits of social science research.

Users will be able to create an account, like/favorite/bookmark/share media, follow specific contributors or tags, and possibly keep a personal journal, among other activities. There will also be a set of "Contributor" features (likely accessed either through the separate Relevate website, or via special Contributor log-in credentials) which enable social scientists to push fresh content for users to browse and consume. While the users reap the benefits of this content's knowledge, on behalf of the contributors' interests, the application will collect some user statistics and data which may be used to advance their ongoing research. In this way, the app hopes to cultivate a sort of symbiotic mutually beneficial feedback loop between its users and scientist contributors in order to foster public scholarship.

As the project develops, we will begin to use the back-end services via Node.js to communicate with a MySQL server from which we'll draw data to populate the mobile app with media. The media will likely reflect much or all of what's available on the Relevate webpage, and should swiftly update itself as contributors make new posts, quizzes, etc. for users to receive and browse.

We currently envision media to be organized through the use of categorized tab-like buttons near the top of the interface. Each tab, such as "Home," "Trending," or "Recent" (possibly more, or customizable tabs in the future) will rely on its own algorithms to determine which media to display for its specific context, with the aim of boosting user-customization in the ways media are presented to them. We also have plans for a search feature which will allow users to more easily locate specific content, sorted by attributes such as article tags or contributors.

## **Auto Documentation**

Auto-Docs can be accessed [here.](https://relevate-kansas-state-cs.github.io/relevate-mobile/index.html)