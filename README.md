# Bajtlik iOS Trading App

**About**
This is a stock trading simulation app made for iPhones. It was built as a group project by a team of three students for the Mobile Applications for iOS course. The app lets users track financial markets in real time, manage a virtual investment portfolio, and learn how trading works without risking real money. Full details about the project and my work can be found below.

**Explanation**

This was my very first mobile application, so I had the opportunity to learn a lot of new technologies and concepts from scratch. While working in our three-person team, I was responsible for implementing key parts of the application's core functionality, user interface, and testing framework. 

My main tasks included:

* **Interactive Charting:** I developed the dynamic stock line charts, which includes the complete logic for drawing the chart lines based on real-time data from financial APIs. I also handled the time-range switching feature, allowing users to toggle between intervals like days, weeks, months, or years.
* **Smart Watchlist Features:** I implemented a custom search functionality for the watchlist that uses a smart matching logic. Users do not need to type the exact stock symbol or company name; the app automatically evaluates the input and fetches the closest match based on any partial name or symbol. I also created the logic for adding and removing items from the watchlist and filtering the user's watched or purchased stocks.
* **UI and Media Integration:** I built various user interface components, ensured full support for both Light and Dark modes to deliver a clean native look, and integrated a video player in the About section of the app.
* **Unit Testing:** I wrote comprehensive unit tests covering critical parts of the app, focusing on asynchronous concurrency operations, property data model edge cases, and trading view models to ensure the stability of the application.

Other structures and features of the application were developed collaboratively by the team, allowing me to focus on creating an interactive, reliable market-tracking and simulation environment.

Through this project, I gained practical, hands-on experience with SwiftUI and the MVVM architecture. It helped me significantly improve my Swift skills, particularly in working with Swift Concurrency (async/await), integrating external APIs for real-time updates, and implementing robust automated tests for iOS applications.
