# Table of Contents

- [Introduction](#introduction) 
- [User Stories / User Characteristics](#user-stories--user-characteristics) 
- [Functional Requirements](#functional-requirements) 
  - [F1. User Profile Management](#f1-user-profile-management) 
  - [F2. Recipe Storage and Management](#f2-recipe-storage-and-management) 
  - [F3. Ingredient Substitution](#f3-ingredient-substitution) 
  - [F4. Guidance and Assistance](#f4-guidance-and-assistance) 
  - [F5 List available ingredients and shopping list](#f5-list-available-ingredients-and-shopping-list) 
  - [F7. Cross-Platform Accessibility](#f7-cross-platform-accessibility) 
  - [F8. Offline functionality](#f8-offline-functionality) 
- [Subsystems](#subsystems) 
  - [S1 User Profile Subsystem](#s1-user-profile-subsystem) 
  - [S2 User Pantry and Shopping list subsystem](#s2-user-pantry-and-shopping-list-subsystem) 
  - [S3 Recipe Search and Upload subsystem](#s3-recipe-search-and-upload-subsystem) 
  - [S4 View Recipe subsystem](#s4-view-recipe-subsystem) 
- [Use Case Diagrams](#use-case-diagrams) 
- [Class Diagram](#class-diagram) 
- [Architectural Requirements](#architectural-requirements) 
- [Quality Requirements](#quality-requirements) 
- [Design Patterns](#design-patterns) 
  - [Memento design pattern](#memento-design-pattern) 
- [Constraints](#constraints) 
- [Technology Requirements](#technology-requirements) 
- [Service Contracts](#service-contracts) 
  - [1. Introduction](#1-introduction) 
  - [2. Service Descriptions](#2-service-descriptions) 
  - [3. Responsibilities](#3-responsibilities) 
  - [4. Communication Protocols](#4-communication-protocols) 
  - [5. Legal and Compliance](#5-legal-and-compliance) 

## Introduction

Introducing Culinary Companion, a Progressive Web App (PWA) designed to elevate your cooking experience, whether you're a novice cook, a dietary-restricted user, or an adventurous cook. Culinary Companion offers personalised guidance to help you master the kitchen.

For novice cooks, the app provides detailed, step-by-step recipes, essential tool lists, and ingredient substitutions, ensuring a smooth and helpful cooking experience. Dietary-restricted users can easily manage their dietary constraints, with the app suggesting safe ingredient alternatives and filtering suitable recipes. Adventurous cooks will enjoy experimenting with creative ingredient substitutions and custom recipes, all while ensuring recipe integrity.

Culinary Companion addresses a key need for personalised, accessible cooking guidance and inspiration. It supports user accounts for saving preferences and favourite recipes, provides cross-platform accessibility, and includes features such as unit conversion, dietary filtering, and available ingredient management.

Whether you're starting out in the kitchen or looking to innovate with new recipes, Culinary Companion is your ideal cooking partner, making culinary exploration and everyday cooking easier and more enjoyable for all.

**Business Need:**
Culinary Companion addresses the need for personalised, accessible cooking guidance, catering to users of all skill levels and dietary preferences. By providing flexible recipe options and tailored cooking advice, the app aims to become the top choice for anyone looking to enhance their culinary skills and explore new, suitable recipes. This focus on inclusivity and personalization helps Culinary Companion capture a significant market share and establish itself as a trusted cooking partner.

**Project Scope:**
The scope of the Culinary Companion project encompasses the development of a Progressive Web App (PWA) with the following features:

1. Detailed, step-by-step recipes.
2. Essential tool lists and ingredient substitutions to facilitate a smooth cooking journey.
3. Cross-platform accessibility to ensure users can access the app from various devices.
4. User account functionality for saving preferences and favourite recipes.
5. Features such as unit conversion, dietary filtering, and available ingredient management to enhance user experience.
6. Encouragement of culinary innovation through creative ingredient substitutions and custom recipe creation while maintaining recipe integrity.

## User Stories / User Characteristics

**1. Novice Cooks:** Individuals learning to cook who need guidance on cooking techniques and ingredient substitutions.

**User Stories:**
- 1.1. As a novice cook, I want to follow detailed, step-by-step guides and explanations so that I can learn and understand cooking techniques.
- 1.2. As a novice cook, I want to see a list of required tools for each recipe so that I can prepare all necessary items before starting to cook.
- 1.3. As a novice cook, I want to store and update my dietary preferences and available ingredients so that the application can suggest suitable recipes for me.
- 1.4. As a novice cook, I want to save my favourite recipes in the app so that I can easily access them later. 
- 1.5. As a novice cook, I want the application to suggest ingredient substitutions based on my available ingredients so that I can cook with what I have. 
- 1.6. As a novice cook, I want to be able to convert measurement units within recipes so that I can follow recipes that use different units. 
- 1.7. As a novice cook, I want to upload new recipes I find so that I can keep all my recipes in one place. 

**2. Dietary-Restricted Users:** Users with dietary restrictions who need alternative ingredients for recipes.

**User Stories:**
- 2.1. As a dietary-restricted user, I want to store and update my dietary constraints so that the application can filter out recipes that contain ingredients I cannot have.
- 2.2. As a dietary-restricted user, I want the application to suggest ingredient substitutes based on my dietary constraints so that I can adapt recipes to fit my needs.
- 2.3. As a dietary-restricted user, I want to find and save recipes that meet my dietary restrictions so that I have a collection of safe recipes to choose from.

**3. Adventurous Cooks:** Users looking to experiment with recipes using available ingredients or using creative substitutions.

**User Stories:**
- 3.1. As an adventurous cook, I want to store and update my available ingredients so that the app can suggest recipes that utilise what I have on hand.
- 3.2. As an adventurous cook, I want the application to suggest creative ingredient substitutions so that I can experiment with recipes.
- 3.3. As an adventurous cook, I want to convert measurement units easily so that I can try recipes from different regions.
- 3.4. As an adventurous cook, I want the application to suggest creative ingredient substitutions based on my available ingredients so that I can experiment with recipes. 
- 3.5. As an adventurous cook, I want to upload new recipes I create so that I can share my culinary experiments with others. 
3.6. As an adventurous cook, I want the app to adjust other ingredients and cooking steps when substitutions are made so that my recipes still turn out - well. 

**General User Stories (Applicable to All Personas):**

- 4.1. As a user, I want to create an account and log in with my email and password so that I can save and access my preferences and recipes. 
- 4.2. As a user, I want to store and update my preferences so that the application can provide personalised recipe suggestions. 
- 4.3. As a user, I want the application to provide step-by-step guides and explanations for recipes so that I can follow along easily. 
- 4.4. As a user, I want the application to provide a list of required tools for each recipe so that I can prepare everything I need before cooking. 
- 4.5. As a user, I want the application to work on both desktop browsers and mobile devices so that I can use it wherever I am.
- 4.6. As a user, I want to be able to store what ingredients I have in my pantry.
- 4.7. As a user, I want to be able to create a shopping list to help me remember which ingredients I need to buy.

## Functional Requirements

### F1. User Profile Management

- 1.1 Users should be able to sign up or sign into their account
  - 1.1.1 Users should be able to sign up with their email and a password
  - 1.1.2 Users should be able to login to their account with their email

- 1.2 Users should be able to store and update their preferences
  - 1.2.1 Set preferred spice level
  - 1.2.2 Set preferred cuisine 

- 1.3 Users should be able to store and update their dietary constraints

### F2. Recipe Storage and Management

- 2.1 The application should store and display recipes

- 2.2 The recipes should be stored in a concise and consistent format

- 2.3 The user should be able to upload new recipes to the application
  - 2.3.1 User should be able to upload recipes using a form
  - 2.3.2 User should be able to upload recipes using a URL

- 2.4 The user should be able to store recipes in a favourite section
- 2.5 The application should allow users to filter recipes based on:
	- 2.5.1 Users preferred cuisines 
	- 2.5.2 Users dietary constraints
	- 2.5.3 Users available ingredients 
	- 2.5.4 The name of the recipe


### F3. Ingredient Substitution

- 3.1 The application should suggest ingredient substitutions based on available ingredients

- 3.2 The application should suggest ingredient substitutions based on dietary constraints

- 3.3 The application should suggest ingredient substitutions based on user preferences

### F4. Guidance and Assistance

- 4.1 The application should provide step-by-step instructions for each recipe

- 4.2 The application should provide a list of required tools for each recipe

- 4.3 The application should allow users to convert measurement units within recipes
    - 4.3.1 Users should be able to view other appliance options

### F5 List Available Ingredients and Shopping List

- 5.1 Users should be able to store and update their available ingredients
	- 5.1.1 Users should be able to add an item to their pantry
	- 5.1.2 Users should be able to remove an item from their pantry
- 5.2 Users should be able to create and manage a shopping list of ingredients
	- 5.2.1 Users should be able to add an item to their shopping list
	- 5.2.2 Users should be able to remove an item from their shopping list


### F6. Cross-Platform Accessibility

- 6.1 The application should work on both desktop and mobile devices

### F7. Offline Functionality

- 7.1 The application should have offline functionality


## Subsystems

### S1 User Profile Subsystem:
	- 1.1 Users can sign up and login using their email and password
	- 1.2 Users can set their preferences 
		- 1.2.1 Users can set their preferred spice level
		- 1.2.2 Users can set their preferred cuisines 
	- 1.3 Users can set their dietary restrictions

### S2 User Pantry and Shopping list subsystem: 
	- 2.1 Users can view and manage their pantry (available ingredients)
		- 2.1.1 Users can add an item to their pantry
		- 2.1.2 Users can remove an item from their pantry
	- 2.2 Users can view and manage their shopping list	
		- 2.1.1 Users can add an item to their shopping list
		- 2.1.2 Users can remove an item from their shopping list

### S3 Recipe Search and Upload subsystem: 
	- 3.1 Users can search for recipes
		- 3.1.1 Users can search recipes by their name
		- 3.1.2 Users can search by preference (spice level or preferred cuisine)
		- 3.1.3 Users can search by their dietary restrictions
		- 3.1.4 Users can search by their available ingredients 
		- 3.1.5 Users can view their favorited recipes 
	- 3.2 Users can upload recipes 
		- 3.2.1 Users can upload a recipe using a form
		- 3.2.2 Users can upload a recipe using text 

### S4 View Recipe subsystem
	- 4.1 Users can view recipes as well as:
		- 4.1.1 The original ingredients and their suggested substitutions
		- 4.1.2 The steps as well as detailed explanations of these steps
		- 4.1.3 The appliances needed as well as other appliance options
		- 4.1.4 Convert measurement units of ingredients

## Use Case Diagrams

### S1 User Profile Subsystem:
![Use Case Diagram 1](https://github.com/COS301-SE-2024/Culinary-Companion/blob/wiki/assets/User%20profile%20diagram.png)

### S2 User Pantry and Shopping list subsystem:
![Use Case Diagram 2](https://github.com/COS301-SE-2024/Culinary-Companion/blob/wiki/assets/User%20pantry%20diagram.png)

### S3 Recipe Search and Upload subsystem:
![Use Case Diagram 3](https://github.com/COS301-SE-2024/Culinary-Companion/blob/wiki/assets/User%20recipe%20diagram.png)

### S4 View Recipe subsystem:
![Use Case Diagram 4](https://github.com/COS301-SE-2024/Culinary-Companion/blob/wiki/assets/User%20view%20diagram.png)

## Class Diagram

![Class Diagram](https://github.com/COS301-SE-2024/Culinary-Companion/blob/wiki/assets/Class%20diagram.png)

## Architectural Requirements

### Quality Requirements

#### QR1. Usability:
- 1.1 The user interface should be intuitive and easy to navigate for both desktop and mobile users. Navigation menus should be logically structured and accessible within 3 clicks from the homepage.
- 1.2 Forms for creating accounts, updating preferences, and uploading recipes should be simple and user-friendly. Ensure text fields are clearly labelled to ensure the user understands what they need to input. 
- 1.3 Step-by-step guides and explanations should be clear and easy to follow, with visual aids where necessary.
- 1.4 Ensure buttons, links and icons are clearly labelled for easy identification. 

#### QR2. Performance:
- 2.1 The application should load user profiles and preferences promptly within 2 seconds.
- 2.2 Recipe retrieval and substitution suggestions should be generated promptly within 2 seconds. 
- 2.3 The upload and storage of new recipes should be completed efficiently.
- 2.4 Implement caching mechanisms to store frequently accessed data.
- 2.5 The application's database operations, implemented with Supabase, should have efficient query execution times to ensure quick retrieval and storage of user data (under 2 seconds).
- 2.6 The application must be optimised for a range of screen sizes and devices in order to offer a consistent user experience across browsers and platforms.

#### QR3. Scalability:
- 3.1 The system should be able to handle a growing number of users without degradation in performance.
- 3.2 The application should support the storage and retrieval of a large number of recipes and user-generated content efficiently (under 2 seconds).
- 3.3 The backend infrastructure, particularly the database layer hosted on Supabase, should be capable of handling increasing loads as the user base expands.
- 3.4 Codebase on GitHub should be structured and modular to facilitate easy scaling when adding new features.

#### QR4. Compatibility:
- 4.1 The application should be fully functional on web browsers (Chrome, Firefox, Safari, Edge) and Android mobile platforms.
- 4.2 The application should support different screen sizes and resolutions to ensure a seamless user experience across devices.

#### QR5. Maintainability:
- 5.1 The codebase should be modular and well-documented to facilitate easy updates and maintenance.
- 5.2 Version control using Git and GitHub shall be used effectively, with clear commit messages and branching strategies to track changes.
- 5.3 Automated testing suites shall be implemented to verify the correctness of code changes.

# Technology Requirements

1. **Frontend: Flutter for cross-platform compatibility.**
   - Flutter offers a single codebase for iOS and Android, ensuring consistent user experience and streamlining development efforts. Its widget-based architecture allows rapid prototyping and UI customization, ideal for visually appealing mobile apps. 

2. **Backend (Python and TypeScript):**
   - Python is an ideal choice for backend development due to its robust machine learning capabilities, offering a large range of libraries. Python's clean syntax and ease of use accelerate development and integrate seamlessly with various data storage solutions and web frameworks. For service and edge functions, TypeScript extends JavaScript with static types, enhancing code quality and maintainability. It provides type safety, scalability, enhanced tooling, and strong community support. Combining Python's strengths in data processing and machine learning with TypeScript's advantages in creating scalable and maintainable service and edge functions results in a powerful, efficient, and reliable backend infrastructure for modern applications.

3. **LLM/AI: ChatGPT for natural language processing and recommendations.**

4. **Data Storage (Supabase):**
   - Supabase is a powerful platform that offers a suite of tools built on top of PostgreSQL, a robust relational database management system known for its reliability, performance, and advanced features like JSONB data type. Supabase extends PostgreSQL's capabilities with additional features such as real-time subscriptions, authentication, and storage. Its support for complex queries and transactions ensures efficient data management and retrieval, crucial for a data-intensive application like Culinary Companion. Utilising Supabase allows Culinary Companion to leverage the scalability, security, and flexibility of PostgreSQL in a managed cloud environment, streamlining development and deployment processes.

5. **Version Control (GitHub):**
   - GitHub offers a robust version control system, enabling collaboration among team members and facilitating code review, issue tracking, and project management. Its branching and merging capabilities streamline development workflows and ensure code quality and consistency throughout the project lifecycle. 

6. **Deployment (Netlify):**
   - Netlify's combination of ease of use, performance, scalability, and advanced features makes it a compelling choice for deploying web applications, especially for us, because we prioritise productivity and user experience.

7. **Testing (Dart):**
   - For our testing framework, we are using Dart's robust features to efficiently handle data. Utilising data-driven testing, we create concise and scalable test suites by feeding various inputs and expected outcomes into our test cases. 

8. **CI/CD (GitLab):**
   - GitLab's CI/CD pipeline automates the build, test, and deployment processes, enabling Culinary Companion to deliver updates quickly and reliably. Continuous integration and deployment practices improve development efficiency, reduce manual errors, and ensure timely delivery of features and enhancements.

# Service Contracts

## 1. Introduction

This Service Agreement is made between TeckTonic ("Service Provider'') and EPI-USE Labs ("Client") for the development of the Culinary Companion application, as part of the COS 301 Capstone Project Proposal 2024. This document outlines the agreed-upon services, responsibilities, performance standards, deliverables, acceptance criteria, communication protocols, change management, support, and maintenance.

## 2. Service Descriptions

### 2.1. Ingredient Identification and Substitution Service
**Description:** Identify ingredients in stored recipes and suggest substitutions based on dietary constraints or available ingredients.  
**Functionality:** Adjust other ingredients and steps in the recipe accordingly, ensuring proper modifications (e.g., liquid adjustments for flour substitutions, cooking time changes for meat substitutions).

### 2.2. Recipe Scanning and Formatting Service
**Description:** Scan recipes from text or photos and convert them into a standardised format.  
**Functionality:** Use OCR to convert photos to text and standardise recipes for better processing and substitution suggestions.

### 2.3. User Profile Management Service
**Description:** Store user preferences, including dietary constraints and ingredient preferences.  
**Functionality:** Allow users to create and manage profiles, input dietary constraints, and update preferences.

### 2.4. Cross-Platform Functionality
**Description:** Ensure the application works on both desktop browsers and mobile devices.  
**Functionality:** Develop the application as a Progressive Web Application (PWA) for cross-platform compatibility.

## 3. Responsibilities

### 3.1. TeckTonic Responsibilities
- Develop and deliver the specified services within the agreed timeline.
- Conduct thorough testing to ensure functionality and performance.
- Provide regular progress updates and respond to client feedback promptly.

### 3.2. Client Responsibilities
- Provide necessary content and feedback in a timely manner.
- Review and approve deliverables according to the acceptance criteria.

## 4. Communication Protocols
- Bi-weekly progress meetings.
- A dedicated point of contact for both TeckTonic and EPI-USE Labs.

## 5. Legal and Compliance

- The application will comply with relevant data privacy regulations.
- Security measures will be implemented to protect user data.

## Contact Information:

**Product Owner:** Idrian van der Westhuizen (idrian@labs.epiuse.com)  
**Secondary Contact:** Karel Olwage (karel.olwage@labs.epiuse.com)  
**Third Contact:** Sarah King (sarah.king@labs.epiuse.com)

**Project Manager:** T (Tessa) Engelbrecht (u22633601@tuks.co.za)  
**J (Janicke) Jacobs** (u21674605@tuks.co.za)  
**L (Layla) Olivier** (u21433373@tuks.co.za)  
**JA (Julia) Ortner** (u21463230@tuks.co.za)  
**TM (Teresa) Park** (u22556908@tuks.co.za)
