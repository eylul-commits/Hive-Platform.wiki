# **Software Requirements Specification (SRS)**  
**Project:** *The Hive: A Community-Oriented Service Offering Platform*  
**Version:** 1.0  
**Date:** 18 October 2025  
**Prepared By:** Eylül Erdinç  

---

## 1. Introduction

### 1.1 Purpose
The purpose of this SRS is to define the requirements for **The Hive**, a community-oriented, open-source service exchange platform. It specifies the system’s functionality, user roles, constraints, and interfaces to guide design, development, and validation. This document is intended for developers and community moderators.

### 1.2 Scope
The Hive provides a digital platform where community members can exchange non-commercial services and support one another. Users can post and browse offers and requests organized by location and category, discovering opportunities nearby through semantic tags. The system operates on a **TimeBank model**, where one hour of contribution equals one credit.  
The platform emphasizes equality, reciprocity, and accessibility — without involving monetary transactions, paid promotions, or commercial integrations.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|------|-------------|
| **Provider** | A user who creates and offers a service to others within the community. |
| **Seeker** | A user who searches for and requests available services offered by providers. |
| **Offer** | A service listing created by a provider, describing the type of activity they are willing to provide. |
| **Request** | A service post created by a seeker, describing the type of assistance or experience they would like to receive. |
| **TimeBank** | Virtual credit system where 1 hour of service equals 1 credit. |
| **Handshake** | The mutual acceptance process between provider and seeker. |
| **Admin Panel** | Moderation interface for community oversight. |
| **Semantic Tag** | Keyword describing a service. |
| **Service Map** | Interactive map interface visualizing available offers and requests by location. |
| **Badge** | Symbolic recognition displayed on user profiles to represent milestones or participation. |
| **The Commons** | A shared forum for open discussions, idea sharing, and activity organization. |

### 1.4 References
- IEEE 830-1998 / Recommended Practice for Software Requirements Specifications  
- [Wikidata API Documentation](https://www.wikidata.org)

### 1.5 Overview
This document proceeds with Section 2, which provides a general overview of the system and its environment. Section 3 specifies the functional, non-functional, and interface requirements. Section 4 includes the glossary and additional materials.

---

## 2. Overall Description

### 2.1 Product Perspective
**The Hive** is a web-based standalone application designed as an open community platform. It connects individuals through an interactive **Service Map** where users post their offers and requests. It integrates with **Wikidata** for semantic tagging and includes an **Admin Panel** for moderation. The system depends on internet connectivity and web browsers.

### 2.2 Product Functions
- Post, search, and filter offers and requests using semantic tags  
- Interactive map visualization of services  
- Handshake mechanism (mutual acceptance between Provider and Seeker)  
- Messaging (synchronous and asynchronous)  
- TimeBank credit management (earn, spend, and track hours)  
- User dashboard with offers, needs, and transaction history  
- User profiles with bios, history, and feedback  
- Admin Panel for community oversight and moderation  
- Rating and comment system for exchanges  
- Badge system recognizing engagement levels  

### 2.3 User Characteristics
- **Community Members:** General users, non-technical, can offer or request services.  
- **Moderators (Admins):** Manage reports, bans, and service validation.  
- **Developers:** Technically skilled contributors maintaining the open-source platform.

### 2.4 Constraints
- **Privacy:** Exact user locations hidden; only district/province visible until handshake.  
- **Technology:** Web-based, responsive across desktop and mobile browsers.  
- **Regulation:** Must comply with data protection laws (e.g., KVKK).  
- **Performance:** Core user interactions <3 seconds.  
- **Hardware:** Internet-connected device with a modern browser.  
- **Design:** Open-source, modular, and accessible architecture.

### 2.5 Assumptions and Dependencies

**Assumptions**
- Users have reliable internet and modern browsers.  
- Participants follow community guidelines.  
- Active administrators ensure safety and oversight.  
- Users have basic digital literacy.

**External Dependencies**
- **Wikidata API:** For semantic tag retrieval.  
- **TimeBank Module/API:** For managing credits and exchanges.  
- **Third-Party Hosting:** For uptime and performance.  
- **Map Data Provider:** For rendering the Service Map.

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### **User Management**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR1 | The system shall allow new users to register using a valid email and password. | High |
| FR2 | The system shall allow users to edit their profile (name, bio, district/province, visibility). | High |
| FR3 | Each new user shall receive 3 initial TimeBank hours. | High |
| FR4 | The system shall display a user’s accumulated TimeBank balance. | High |
| FR5 | The system shall allow users to deactivate their accounts. | Low |

#### **Offers and Requests**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR6 | Providers can create, edit, and delete Offers. | High |
| FR7 | Seekers can create, edit, and delete Requests. | High |
| FR8 | Offers and Requests shall include title, description, duration, date(s), and semantic tags. | High |
| FR9 | Users can search, filter, and sort by tag, location, and availability. | High |
| FR10 | The system shall archive expired Offers/Requests automatically. | Medium |

#### **Service Map**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR11 | The system shall display Offers and Requests on an interactive Service Map. | High |
| FR12 | The map shall support filtering/clustering by distance or tag. | Medium |
| FR13 | The map shall update dynamically when new entries are posted. | Medium |

#### **Handshake and Interaction**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR14 | Seekers can send requests to Providers for specific Offers. | High |
| FR15 | Providers can accept or decline incoming requests. | High |
| FR16 | Once both parties accept, the system creates a confirmed Handshake. | High |
| FR17 | Users can exchange messages before and after handshakes. | High |

#### **TimeBank System**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR18 | The system shall record completed exchanges in hours. | High |
| FR19 | Completed service hours shall transfer from Seeker to Provider. | High |
| FR20 | Users with zero balance cannot make new Requests. | Medium |
| FR21 | The dashboard shall display transaction history. | High |

#### **Reputation, Ratings, and Badges**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR22 | Both parties can rate and comment after each exchange. | High |
| FR23 | Ratings shall be stored and publicly displayed. | Medium |
| FR24 | Badges shall be awarded for milestones. | Medium |
| FR25 | Users can filter Offers/Requests by badge category. | Medium |

#### **Admin and Moderation**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR26 | Admins can access an Admin Panel for statistics and user management. | High |
| FR27 | Admins can issue warnings or deactivate users. | High |
| FR28 | Admins manage reported content and flagged incidents. | High |
| FR29 | Admin Panel shall include analytics by region. | Low |
| FR30 | Users can report inappropriate content or behavior. | High |
| FR31 | The system logs all reports and resolutions. | Medium |

#### **Communication System**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR32 | The system shall support asynchronous and synchronous messaging. | High |
| FR33 | Asynchronous messages shall appear as public threads under Offers/Requests. | High |
| FR34 | Synchronous messages shall be private after handshake. | High |
| FR35 | Users receive notifications for new messages/replies. | Medium |
| FR36 | Users can report or delete inappropriate messages. | High |

#### **Community Forums (The Commons)**

| ID | Requirement | Priority |
|----|--------------|----------|
| FR37 | The system shall include **The Commons** for open discussions. | High |
| FR38 | Users can create topics, post comments, and engage in threads. | Medium |
| FR39 | Admins oversee The Commons and can edit/remove posts. | High |

---

### 3.3 Non-Functional Requirements

| Category | Requirement |
|-----------|--------------|
| **Performance** | The system shall support 100 concurrent users. |
| **Security** | All communication must use HTTPS; sensitive data encrypted at rest. |
| **Usability** | Interface shall be intuitive and user-friendly. |
| **Reliability** | Maintain 99% uptime. |
| **Maintainability** | Codebase shall be modular and documented for open-source contribution. |
| **Portability** | Compatible with Windows, Linux, and macOS browsers. |

### 3.4 Database Requirements
*Add this later!*

### 3.5 Design Constraints
- **Backend:** Python (Django REST) or Java (Spring Boot)  
- **Database:** MySQL or PostgreSQL  
- **Deployment:** Must use Docker  
- **Architecture:** Modular separation of backend, frontend, and data layers  
- **Version Control:** Git-based repository for collaboration and version tracking  

---

## 4. Appendices

## 4.1 Glossary

| **Term** | **Definition** |
|-----------|----------------|
| **Admin** | A user with elevated privileges responsible for monitoring platform activity, reviewing reports, and enforcing community guidelines. |
| **Badge** | A visual marker displayed on a user’s profile that represents milestones, participation, or engagement level. |
| **The Commons** | A shared forum space within *The Hive* where members can hold open discussions, share ideas, organize activities, and strengthen community bonds. |
| **Handshake** | The mutual confirmation between a Provider and a Seeker that establishes an agreed-upon service exchange. |
| **Offer** | A post created by a Provider describing a service, activity, or support they are willing to provide to others. |
| **Provider** | A user who creates and offers services to others within the community. |
| **Request** | A post created by a Seeker describing the kind of service or collaboration they wish to receive. |
| **Seeker** | A user who searches for and requests available services offered by Providers. |
| **Semantic Tag** | A keyword (sourced from Wikidata) that classifies an Offer or Request, enabling search, filtering, and discovery of related services. |
| **Service Map** | The interactive map interface that displays Offers and Requests based on approximate user locations, allowing geographic filtering and exploration. |
| **TimeBank** | A virtual credit system where the value of exchanges is measured in time rather than money — one hour of service equals one TimeBank hour. |
| **User Dashboard** | A personalized interface that shows a member’s active Offers, Requests, TimeBank balance, and transaction history. |

### 4.2 Supporting Information
*Add this later!*

---