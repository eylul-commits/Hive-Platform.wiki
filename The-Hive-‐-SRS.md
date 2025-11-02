# Software Requirements Specification (SRS)

**Project:** The Hive: A Community-Oriented Service Offering Platform  
**Version:** 1.0  
**Date:** 18 October 2025  
**Prepared By:** Eylül Erdinç  

---

## 1. Introduction

### 1.1 Purpose
The purpose of this SRS is to define the requirements for The Hive, a community-oriented, open-source service exchange platform. It specifies the system’s functionality, user roles, constraints, and interfaces to guide design, development, and validation. This document is intended for developers and community moderators.

### 1.2 Scope
The Hive provides a digital platform where community members can exchange non-commercial services and support one another. Users can post and browse offers and requests organized by location and category, discovering opportunities nearby through semantic tags. The system operates on a TimeBank model, where one hour of contribution equals one credit. The platform emphasizes equality, reciprocity, and accessibility, without involving monetary transactions, paid promotions or commercial integrations.

### 1.3 Definitions, Acronyms and Abbreviations

| Term | Definition |
|------|-------------|
| Provider | A user who creates and offers a service to others within the community. |
| Seeker | A user who searches for and requests available services offered by providers. |
| Offer | A service listing created by a provider, describing the type of activity they are willing to provide. |
| Request | A service post created by a seeker, describing the type of assistance or experience they would like to receive. |
| TimeBank | Virtual credit system where 1 hour of service equals 1 credit. |
| Handshake | The mutual acceptance process between provider and seeker. |
| Admin Panel | Moderation interface for community oversight. |
| Semantic Tag | Keyword describing a service. |
| Service Map | The interactive map interface within The Hive that visualizes available offers and requests based on users’ approximate locations. |
| Badge | A symbolic recognition displayed on user profiles to represent milestones or participation. |
| The Commons | A shared community forum within The Hive where members can engage in open discussions, share ideas, organize activities, and build connections beyond individual Offers and Requests. |

### 1.4 References
- IEEE 830-1998 / Recommended Practice for Software Requirements Specifications  
- Wikidata API Documentation (https://www.wikidata.org)

### 1.5 Overview
This document proceeds with Section 2, which provides a general overview of the system and its environment. Section 3 specifies the functional, non-functional, and interface requirements. Section 4 includes the glossary and additional materials.

---

## 2. Overall Description

### 2.1 Product Perspective
The Hive is a web-based standalone application designed as an open community platform. It connects individuals through an interactive Service Map where users post their offers and requests. It integrates with Wikidata for semantic tagging and includes an Admin Panel for moderation. The system depends on internet connectivity and web browsers.

### 2.2 Product Functions
- Post, search, and filter offers and requests using semantic tags  
- Interactive map visualization of services  
- Handshake mechanism (mutual acceptance between Provider and Seeker)  
- Messaging (synchronous and asynchronous)  
- TimeBank credit management (earn, spend, and track hours)  
- User dashboard with active offers, needs, and transaction history  
- User profiles with bios, transaction history, and feedback  
- Admin Panel for community oversight, incident reporting, and user moderation  
- Rating and comment system for completed exchanges  
- Badge system recognizing engagement levels  
- Community forum (The Commons) for open discussions, idea sharing, and collaboration beyond individual Offers and Requests.

### 2.3 User Characteristics
- **Community Members:** General users, non-technical people. They can offer or request services.  
- **Moderators (Admins):** Responsible for managing reports, user bans, and service validation.  
- **Developers:** Technically skilled contributors maintaining the open-source platform.  

### 2.4 Constraints
- **Privacy:** Users’ exact locations are not shared publicly. Only province and district information are visible until the handshake occurs.  
- **Technology:** The system is a web-based platform with a responsive user interface, designed to function seamlessly across desktop and mobile browsers.  
- **Regulation:** The platform must comply with data protection and digital community standards including KVKK.  
- **Timing:** Core user interactions should respond within 3 seconds.  
- **Hardware:** Access requires an internet-connected device equipped with a modern web browser. No specialized hardware is needed.  
- **Design:** The system architecture must remain open-source, modular, and accessible to support transparency and maintainability.  

### 2.5 Assumptions and Dependencies

**Assumptions**
- Users have reliable internet access and use compatible web browsers.  
- Participants are expected to behave responsibly and respectfully in alignment with community guidelines.  
- Administrators and moderators remain active in ensuring community safety and platform oversight.  
- Users possess basic digital literacy to navigate and use the system.  

**External Dependencies**
- **Wikidata API:** Required for retrieving and managing semantic tags that classify offers and requests.  
- **TimeBank Module/API:** Required for handling credit transactions, balances, and exchange records.  
- **Third-Party Hosting Services:** Dependence on web hosting providers for uptime and performance.  
- **Map Data Provider:** Required for rendering the Service Map and geolocating offers and requests.  

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### User Management

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR1 | The system shall allow new users to register using a valid email address and password. | High |
| FR2 | The system shall allow users to edit their profile, including name, bio, district/province, and visibility preferences. | High |
| FR3 | The system shall assign every new user 3 initial TimeBank hours upon registration. | High |
| FR4 | The system shall display a user’s accumulated TimeBank balance. | High |
| FR5 | The system shall allow users to deactivate their accounts. | Low |

#### Offers and Requests

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR6 | Providers shall be able to create, edit, and delete Offers describing the service they wish to provide. | High |
| FR7 | Seekers shall be able to create, edit, and delete Requests describing the service they wish to receive. | High |
| FR8 | Both Offers and Requests shall include fields such as title, description, duration, date(s), and semantic tags. | High |
| FR9 | Users shall be able to search, filter, and sort Offers and Requests by tag, district/province and availability. | High |
| FR10 | The system shall automatically remove or archive expired Offers and Requests. | Medium |

#### Service Map

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR11 | The system shall display Offers and Requests on the interactive Service Map based on users’ approximate locations. | High |
| FR12 | The map shall support filtering and clustering of services by distance or tag. | Medium |
| FR13 | The map shall update dynamically when new Offers or Requests are posted. | Medium |

#### Handshake and Interaction

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR14 | Seekers shall be able to send a request to a Provider expressing interest in a specific Offer. | High |
| FR15 | The Provider shall be able to accept or decline incoming requests. | High |
| FR16 | Once both parties accept, the system shall create a confirmed Handshake linking the Offer and the Seeker. | High |
| FR17 | Users shall be able to exchange messages before and after the handshake, using synchronous or asynchronous messaging. | High |

#### TimeBank System

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR18 | The system shall record the duration of completed exchanges in hours. | High |
| FR19 | For every completed service, an agreed amount of TimeBanks hour shall be deducted from the Seeker and added to the Provider. | High |
| FR20 | The system shall prevent users with zero balance from making new Requests unless they earn additional TimeBank hours. | Medium |
| FR21 | The system shall display transaction history on each user’s dashboard. | High |

#### Reputation, Ratings and Badges

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR22 | After each completed exchange, both parties shall be able to rate the experience and leave comments. | High |
| FR23 | Ratings shall be stored and displayed publicly on user profiles. | Medium |
| FR24 | The system shall award badges for milestones (newcomer, 10 completed exchanges, community helper, etc.). | Medium |
| FR25 | Users shall be able to filter Offers and Requests by badge category. | Medium |

#### Admin and Moderation

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR26 | Admins shall access an Admin Panel to view user statistics, active Offers and Requests, and all related communications. | High |
| FR27 | Admins shall be able to issue warnings or deactivate user accounts based on community violations. | High |
| FR28 | Admins shall manage reported content and monitor flagged incidents. | High |
| FR29 | The Admin Panel shall provide analytics such as number of active users and exchanges per district. | Low |
| FR30 | Users shall be able to report inappropriate content or behavior. | High |
| FR31 | The system shall log all reports and their resolution status for audit purposes. | Medium |

#### Communication System

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR32 | The system shall support two types of messaging: asynchronous (public) discussions under Offers and Requests, and synchronous (private) messages between users. | High |
| FR33 | Asynchronous messages shall appear as public threads under each Offer or Request, allowing Seekers to ask questions or express interest before the handshake. | High |
| FR34 | Synchronous messages shall function as private direct messages between Providers and Seekers after a handshake has been established. | High |
| FR35 | Users shall receive notifications for new messages or replies. | Medium |
| FR36 | Users shall be able to report or delete messages that violate community guidelines. | High |

#### Community Forums

| ID | Requirement | Priority |
|----|--------------|-----------|
| FR37 | The system shall include a dedicated community forum called The Commons for open discussions and idea sharing beyond specific Offers and Requests. | High |
| FR38 | Users shall be able to create topics, post comments, and engage in threaded discussions within The Commons. | Medium |
| FR39 | Admins shall oversee The Commons and have the ability to edit or remove posts to maintain respectful and relevant communication. | High |

---

### 3.3 Non-Functional Requirements

| Category | Requirement |
|-----------|--------------|
| Performance | The system shall support 100 concurrent users. |
| Security | All communication must use HTTPS. Sensitive data encrypted at rest. |
| Usability | The interface shall be intuitive and support users with minimal guidance. |
| Reliability | The system shall maintain a minimum uptime of 99%. |
| Maintainability | Codebase shall be modular and documented for open-source contribution. |
| Portability | The platform shall run on Windows, Linux, and macOS browsers. |

### 3.4 Database Requirements
Database Schema -> https://github.com/eylul-commits/swe-573/wiki/The-Hive-‐-Database-Schema

### 3.5 Design Constraints
- **Backend:** The backend implementation must use either Python (Django REST Framework) or Java (Spring Boot).  
- **Database:** The system must use a relational database, specifically MySQL or PostgreSQL.  
- **Deployment:** The application must be containerized using Docker to enable consistent deployment environments.  
- **Architecture:** The system shall follow a modular architecture, separating backend, frontend, and data layers for ease of maintenance.  
- **Version Control:** Source code must be maintained in a Git-based repository to support collaborative development and version tracking.  

---

## 4. Appendices

### 4.1 Glossary

| Term | Definition |
|------|-------------|
| Admin | A user with elevated privileges responsible for monitoring platform activity, reviewing reports and enforcing community guidelines. |
| Badge | A visual marker displayed on a user’s profile that represents milestones, participation, or engagement level. |
| The Commons | A shared forum space within The Hive where members can hold open discussions, share ideas, organize activities and strengthen community bonds. |
| Handshake | The mutual confirmation between a Provider and a Seeker that establishes an agreed-upon service exchange. |
| Offer | A post created by a Provider describing a service, activity, or support they are willing to provide to others. |
| Provider | A user who creates and offers services to others within the community. |
| Request | A post created by a Seeker describing the kind of service or collaboration they wish to receive. |
| Seeker | A user who searches for and requests available services offered by Providers. |
| Semantic Tag | A keyword (sourced from Wikidata) that classifies an Offer or Request, enabling search, filtering and discovery of related services. |
| Service Map | The interactive map interface that displays Offers and Requests based on approximate user locations, allowing geographic filtering and exploration. |
| TimeBank | A virtual credit system where the value of exchanges is measured in time rather than money. One hour of service equals one TimeBank hour. |
| User Dashboard | A personalized interface that shows a member’s active Offers, Requests, TimeBank balance, and transaction history. |

### 4.2 Supporting Information
User Stories -> https://github.com/eylul-commits/swe-573/wiki/User-Stories