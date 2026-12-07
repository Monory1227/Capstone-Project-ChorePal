
# ChorePal – Smart Chore Management Android App

## 📌 Project Overview

ChorePal is an Android application designed to help families manage household chores and encourage children to build responsibility through a structured chore and reward system.

Parents can create and assign chores to children, monitor their progress, review completed chores, and approve or reject submitted tasks. Children can view their assigned chores, mark them as completed, submit photo proof, and track their earned rewards.

The application also includes AI-based features that provide household statistics, performance comparisons, and insights based on chore activity.

## 🎯 Project Objectives

- Simplify household chore management for families.
- Encourage children to develop responsibility through assigned tasks.
- Provide a structured reward system to motivate children.
- Create separate interfaces for parents and children.
- Provide an easy-to-use and organized mobile application.
- Apply software engineering practices throughout the development process.

## 🚀 Key Features

### 👨‍👩‍👧 Parent Features

- Create and assign chores to children.
- View and manage assigned household chores.
- Monitor children's chore progress.
- Review completed chores submitted by children.
- Approve or reject completed chores.
- Track children's earned rewards.
- Manage household members and children.

### 👦 Child Features

- View assigned chores and their details.
- Mark chores as completed.
- Submit photo proof of completed chores.
- Submit completed tasks for parent review.
- Track chore approval status.
- View earned rewards and progress.

### 🔐 Authentication and User Roles

- User registration and login.
- Separate parent and child accounts.
- Role-based access to application features.
- Household-based user organization.

### 🏆 Reward System

- Parents can assign rewards to chores.
- Children earn rewards after completing assigned tasks.
- Parents review and approve completed chores.
- Approved chores contribute to the child's reward total.
- Children can view their accumulated rewards.

### 🤖 AI Features

ChorePal includes AI-based functionality to help families better understand household chore activity.

- **Household Statistics and Insights:** Provides insights based on household chore data.
- **Performance Comparison:** Helps compare chore completion and activity across household members.
- **Child Insights:** Provides insights into individual children's chore activity and progress.

AI image verification was considered as a possible future enhancement.

## 🏗️ System Architecture

ChorePal is developed as a native Android application using Kotlin. Firebase services support the application's authentication and data-management functionality.

- **Frontend:** Android application developed with Kotlin.
- **Backend and Database:** Firebase and Cloud Firestore.
- **Authentication:** Firebase Authentication.
- **Data Storage:** Cloud Firestore for user, household, chore, and reward information.
- **Version Control:** Git and GitHub.

## 📱 Platform

- Android mobile application.
- Developed and tested using Android Studio.
- Tested using Android devices and emulators.
- Requires an internet connection for Firebase-dependent functionality.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Application development |
| Android Studio | Development environment |
| Firebase Authentication | User authentication |
| Cloud Firestore | Database and data storage |
| Git | Version control |
| GitHub | Source code repository |
| Android Emulator | Application testing |

## 📥 Installation and Setup

### Prerequisites

Before running the project, make sure you have:

- Android Studio Ladybug (2024.2.1) or newer.
- JDK 21.
- Android SDK and an Android emulator or physical Android device.
- Internet connection.
- Access to the project's Firebase configuration.

### 1. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/Monory1227/Capstone-Project-ChorePal.git
```

### 2. Open the Project

1. Open Android Studio.
2. Select **Open**.
3. Navigate to the cloned ChorePal project folder.
4. Select the project and open it.

### 3. Configure Firebase

Make sure the project's Firebase configuration file is available in the appropriate application directory:

```text
app/google-services.json
```

The project requires its Firebase configuration for Firebase-dependent functionality.

### 4. Sync the Project

- Allow Android Studio to complete the Gradle sync.
- Wait for the required dependencies to download.
- Resolve any SDK or JDK configuration prompts if they appear.

### 5. Run the Application

1. Connect an Android device or start an emulator.
2. Select the desired device in Android Studio.
3. Click the **Run** button.
4. Wait for the application to build and install.

The ChorePal application should now launch on your selected Android device or emulator.

## 🧪 Testing

The application was tested throughout development to verify its functionality and identify defects.

Testing included:

- User registration and login.
- Parent and child account functionality.
- Household management.
- Chore creation and assignment.
- Chore completion and photo submission.
- Parent review and approval or rejection of chores.
- Reward tracking.
- AI household statistics and insights.
- Performance comparisons and child insights.

Testing was performed using Android devices, emulators, Android Studio, and Firebase services. User Acceptance Testing (UAT) and in-class peer evaluations were also conducted.

## 👥 Team Cowboys

| Team Member | Responsibilities |
|---|---|
| Parth Chalise | Team Lead, Documentation, Database, Frontend and AI Integration |
| Prashan Adhikari | Backend, Frontend, UI/UX, Quality Assurance |
| Sujit Sah | Frontend, Documentation |
| Sanghyeok Han | Backend, Deployment |
| Kevin Diaz | Leadership, Frontend, Documentation |

## 📅 Project Timeline

### Capstone I – Spring

- Requirements gathering.
- Project planning and task distribution.
- System design and documentation.
- Software requirements development.
- Initial application development.

### Capstone II – Fall

- Continued application development.
- Implementation of additional features.
- AI feature integration.
- Frontend and backend integration.
- Testing and defect identification.
- User Acceptance Testing.
- Documentation updates.
- Final project presentation and demonstration.

## 🔮 Future Enhancements

Although the core application functionality has been implemented, several enhancements could be considered for future development:

- AI-powered image verification for completed chores.
- Improved application notifications.
- SMS and email notifications.
- Additional badges, levels, and achievements.
- Expanded household management functionality.
- Administrative dashboard.
- Google Play Store deployment.
- Potential iOS application support.

## 📂 Repository Purpose

This repository contains the source code and supporting documentation for ChorePal, developed as part of the Capstone I and Capstone II projects.

It serves as the central location for the application's development work, documentation, testing, and final source code submission.

**GitHub Repository:**  
https://github.com/Monory1227/Capstone-Project-ChorePal

## ✅ Project Status

**Completed – Capstone II**

The ChorePal application has completed its Capstone II development, testing, and final presentation. The core functionality has been implemented and tested, and the project source code and documentation are maintained in this repository.
