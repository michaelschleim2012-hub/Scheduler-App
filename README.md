Scheduler App

Developer: Michael D. Schleim
University: Saint Leo University
Module 8 Final Project

I. Project Description

Scheduler is an Android application designed to help users organize their daily activities, manage tasks, and improve their time management. The application provides a simple interface where users can create tasks, select due dates, set reminders, and track their progress.

II. Problem Addressed

The purpose of this application is to help individuals organize their daily responsibilities and remember important activities. Scheduler allows users to manage their tasks in one location without unnecessary complexity.

III. Platform

A. Operating System: Android

B. Development Environment: Android Studio

C. Programming Language: Java

D. User Interface: XML

E. Minimum Android SDK: API 24

F. Version Control: GitHub

IV. Front End and Back End Support

A. Front End

The front end of the application was developed using XML. The application contains two screens that allow users to create tasks and keep track of their activities.

The interface includes buttons, text fields, checkboxes, a date picker, a time picker, and a progress bar.

B. Back End

The application logic was developed using Java and is divided into four main classes.

1.MainActivity.java: Displays tasks and calculates progress.

2.AddTaskActivity.java: Allows users to create tasks and select reminders.

3.TaskStore.java: Saves and retrieves task information.

4.ReminderReceiver.java: Manages scheduled reminder notifications.

The application uses SharedPreferences and JSON to store information locally on the device. No external server or database is required.

V. Functionality

A. Create daily tasks.

B. Select task due dates.

C. Set optional reminders.

D. Receive audible reminder notifications.

E. Mark tasks as completed.

F. Track task completion through a progress bar.

G. Save tasks and their completion status.

H. Retrieve saved tasks when the application is reopened.

I. Cancel pending reminders when tasks are completed.

J. Navigate between the two application screens.

The reminder system uses Android's built in AlarmManager to schedule notifications. This allows the operating system to manage reminders without having the application continuously running in the background and consuming unnecessary resources.

Reminders require the appropriate Android permissions and notification settings.

VI. Application Design

A. Main Screen

The main screen displays the current date, the user's saved tasks, completion checkboxes, and a progress bar. It also provides a button that allows the user to add new tasks.

B. Add Task Screen

The Add Task screen allows users to enter a task name, select a due date, and set an optional reminder before saving the task.

C. Digital Wireframes

The digital wireframes used during the initial design of the application are available in the GitHub repository.

VII. Development Changelog

A. Initial Development

1.Established the application concept and objectives.

2.Created the initial project outline.

3.Designed the application wireframes.

4.Created the GitHub repository.

B. Module 5

1.Developed the main screen and Add Task screen.

2.Implemented navigation between screens.

3.Implemented task creation and due date selection.

4.Added completion checkboxes.

5.Implemented the progress bar.

6.Added basic input validation.

C. Module 8

1.Implemented permanent local task storage.

2.Added the ability to retrieve saved tasks.

3.Implemented reminder time selection.

4.Integrated Android's built in alarm and notification services.

5.Added the necessary Android permissions.

6.Generated the APK file.

7.Published the final application and source code on GitHub.

VIII. Project Reflection

I initially decided to develop this application with the intention of practicing Java and becoming more proficient with XML. Although I do not believe I improved my XML skills as much as I originally intended, the effort I invested and the struggles I encountered throughout the development process helped me become more comfortable recognizing, reading, and understanding Java code.
One of the main challenges I encountered was finding a way to retain the information entered by the user after the application was closed. Another challenge was implementing reminders without unnecessarily consuming the resources of the device. These challenges helped me better understand local data storage, application logic, and how applications interact with services provided by the operating system.
Although my professional goal is not to become a software developer, I believe that the ability to read and understand programming languages is an important skill in cybersecurity. The knowledge and experience I gained throughout this project will be beneficial as I continue developing my technical skills and advancing in my cybersecurity career.

IX. GitHub Repository
https://github.com/michaelschleim2012-hub/Scheduler-App
