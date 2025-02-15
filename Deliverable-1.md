# Deliverable 1

## 1. Introduction
### 1.1 Purpose
The purpose of this document is to define the functional and non-functional requirements for NextDoorDeals, a web-based platform for buying and selling properties in Colombia
### 1.2 Scope
This document describes NextDoorDeals. The product aims to provide users—including individual buyers, sellers, and real estate agencies—with an intuitive and efficient way to list, search, and connect for property transactions

The system will include key features such as property listing management, advanced search and filtering options, user authentication, messaging between buyers and sellers, and an intuitive user interface accessible via desktop and mobile devices

NextDoorDeals does not handle property financial transactions, legal contract management, or property appraisals directly. Instead, it serves as a digital marketplace that facilitates connections between parties interested in real estate transactions

The main objective of this platform is to establish a strong presence in the Colombian market by offering a modern and accessible alternative that aligns with current technological and user experience standards

The platform will also feature a subscription-based model for sellers, offering premium benefits such as enhanced property visibility, featured listings, and advanced analytics to optimize their sales performance
### 1.3 Product overview
#### 1.3.1.1 System Interfaces
- The system will be developed using Django, which will serve as the foundation for the backend/frontend
- The platform is accessible through the latest versions of major web browsers, including Google Chrome, Mozilla Firefox, and Microsoft Edge
#### 1.3.1.2 User Interfaces
NextDoorDeals provides an intuitive and interactive user interface, incorporating:

- Menus and navigation bars for easy access to different sections
- Buttons and action panels to simplify user interactions
- Grids and lists to display property listings in an organized manner
#### 1.3.1.3 Software Interfaces
The system integrates with a relational database (e.g., SQLite)

#### 1.3.1.4 Interfaces with Services
NextDoorDeals connects with various third-party services to extend its functionality, including:

- Mapping and location services (e.g., Google Maps)
- Payment processing services (e.g., Wompi)
- SMTP provider (e.g., SendGrid)

### 1.3.2 Product Functions
NextDoorDeals provides a range of functionalities designed to facilitate the buying and selling of properties in Colombia. The key functions include:

#### 1.3.2.1 User Management
- User registration and authentication (buyers, sellers, and agencies)
- Profile management (update personal information, change password, etc.)
#### 1.3.2.2 Property Listings
- Sellers can create, edit, and delete property listings
- Upload images, videos, and detailed descriptions for each property
- Property listing may include an interactive map to visualize property location
#### 1.3.2.3 Search and Filtering
- Advanced search based on location, price range, property type, and features
- Sorting options (e.g., newest listings, price high to low, etc.)
#### 1.3.2.4 Buyer-Seller Interaction
- Internal chat system for communication between buyers and sellers
#### 1.3.2.5 Payment and Subscription Management
- Integration with payment gateways (e.g., Wompi) for seller subscriptions
- Subscription renewal and cancellation options
#### 1.3.2.5 Email Services
- Account verification emails to confirm user registration
- Password reset emails for account recovery
### 1.3.3 User characteristics
Our product is intended for the following user groups:
- **Property Owners and Sellers:** Users who want to list their properties for sale
- **Homebuyers:** Individuals or families searching for a new home, or investment opportunity
- **Real Estate Agents and Agencies:** Professionals managing multiple property listings
### 1.3.4 Limitations 
The only limitation is that the application programming interface (API) of the selected map requires a purchase after a one-month free trial; therefore, it may incur additional costs.
## 1.4 Definitions 
There is no unknown acronyms or abbreviations shown in the SRS.
## 2. References
## 3. Specific requirements
### 3.1 External interfaces
### 3.2 Functions

**FR-1:** The **NDD** system SHALL BE ABLE TO retrieve FROM the database and display ALL THE properties that are listed for sale
- **Validation Criteria:** The system must successfully query the database and return all active (it means not sold yet) property listings

**FR-2:** The **NDD** system SHALL PROVIDE sellers and buyers WITH THE ABILITY TO chat with one another
- **Validation Criteria:** Users must be able to send and receive messages in a real-time chat interface, with message delivery confirmation

**FR-3:** The **NDD** system SHALL PROVIDE users WITH THE ABILITY TO choose BETWEEN a buyer or seller profile at registration
- **Validation Criteria:** Users must successfully select a role (buyer/seller) during account creation and be assigned corresponding permissions

**FR-4:** The **NDD** system SHALL PROVIDE sellers WITH THE ABILITY TO publish property listings with detailed information
- **Validation Criteria:** Upon submission, the system must store the property's details as a database entry, ensuring it is retrievable via queries

**FR-5:** The **NDD** system SHALL PROVIDE sellers WITH THE ABILITY TO access analytics on property visits categorized by DAILY, WEEKLY, and MONTHLY metrics
- **Validation Criteria:** Sellers must be able to view a dashboard displaying the number of visits to their property listings with filtering options for different timeframes

**FR-6:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO log in to the site
- **Validation Criteria:** Users should be able to authenticate using valid credentials, and invalid credentials should prevent access

**FR-7:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO filter properties by socioeconomic status
- **Validation Criteria:** Users should see filtered results based on predefined socioeconomic categories when selecting this filter

**FR-8:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO filter properties by district
- **Validation Criteria:** Users should only see properties in the selected district when using this filter

**FR-9:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO filter properties by price range
- **Validation Criteria:** Users should be able to set a minimum and maximum price, and only properties within that range should be displayed

**FR-10:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO register an account
- **Validation Criteria:** A new user account must create a corresponding entry in the sellers or buyers table in the database

**FR-11:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO edit their profile information
- **Validation Criteria:** Any profile updates must be stored in the database and immediately reflected in the user's profile, ensuring other users see the updated information

**FR-12:** The **NDD** system SHOULD PROVIDE sellers WITH THE ABILITY TO edit their published property listings
- **Validation Criteria:** Any property updates must be stored in the database and immediately reflected in the property publication, ensuring other users see the updated information

**FR-13:** The **NDD** system SHOULD PROVIDE buyers WITH THE ABILITY TO request an appointment with sellers to visit properties
- **Validation Criteria:** Buyers should be able to send appointment requests, and sellers should receive notifications, appointment must be registered in the database aswell

**FR-14:** The **NDD** system SHOULD PROVIDE sellers WITH THE ABILITY TO respond to appointment requests from buyers
- **Validation Criteria:** Appointment approval or disapproval must be notified

**FR-15:** The **NDD** system SHOULD PROVIDE users WITH THE ABILITY TO visit the profiles of other users
- **Validation Criteria:** Users should be able to access and view public profile details of other users

**FR-16:** The **NDD** system COULD PROVIDE sellers WITH THE ABILITY TO highlight their properties through a premium subscription
- **Validation Criteria:** Premium listings should be visually distinct and appear higher in search results when the seller opts for a subscription

**FR-17:** The **NDD** system COULD PROVIDE sellers WITH THE ABILITY TO purchase a subscription online
- **Validation Criteria:** The system must securely process payments, update subscription status in the database, and grant premium access upon success

**FR-18:** The **NDD** system COULD PROVIDE buyers WITH THE ABILITY TO rate properties using a review system
- **Validation Criteria:** Buyers must be able to submit ratings and reviews, which are stored in the database and visible on the property listing

**FR-19:** The **NDD** system COULD PROVIDE users WITH THE ABILITY TO visualize property locations on an interactive map
- **Validation Criteria:** Users should see property markers on an interactive map and be able to click on them for more details

**FR-20:** The **NDD** system COULD PROVIDE users WITH THE ABILITY TO mark properties as favorites
- **Validation Criteria:** Users should be able to save favorite properties and access a list of saved listings

**FR-21:** The **NDD** system COULD PROVIDE users WITH THE ABILITY TO rate and review other users
- **Validation Criteria:** Users should be able to leave ratings and feedback on other users' profiles, and these should be publicly visible

### 3.3 Usability requirements 

- **UR-1:** Users must be able to access any main section of the site (search, profile, messages, subscriptions) in no more than 3 clicks from the homepage.
- **UR-2** Property preview must display essential details (price, images, and description).
- **UR-3** Clear interaction for property viewing, must show complete information under 3 seconds. 
- **UR-4** The visit scheduling process must be designed in five steps or fewer, with clear labels and guidance at each step.
- **UR-5** Efficient communication between buyer and seller, chat must be available under 2 seconds. 

### 3.4 Performance requirements

- **1.** Pages must load under **3 seconds**
- **2.** Searching and filtering process must be done and displayed in less than **2 seconds** 
- **3.** The system must confirm a property listing in less than **5 seconds** 
- **4.** The system must maintain an availability of at least 80%.
- **5.** The system must be able to handle a 50% increase in traffic

### 3.5 Logical database requirements
#### 3.5.1 Data entities and their relationships

<table>
<tr>
<th>Entity</th>
<th colspan = "20">Attributes</th>
<th colspan = "7">Related with</th>
</tr>
<tr><td>User</td><td>username</td><td>password</td><td>profilePicture</td><td>rating</td><td>email</td><td>phone</td><td>userType</td><td colspan = "13">registrationTime</td><td>Property (manages, buys, sells)<td>Appointment(asks for, decides over)(interacts)</td><td>PersonUser (could be a)</td><td>BussinessUser (could be a)</td><td>Subscription (adquires)</td><td>User (chats with)</td><td>UserType (posses a)</tr>

<tr><td>PersonUser</td><td>firstName</td><td>lastName</td><td>dni</td><td>dniType</td><td>DoB</td><td>age</td><td>role</td><td colspan = "11">password</td ><td>Property (buys)<td>Seller (interacts)</td></tr>


</table>
The system will handle the following entities

- Buyer(firstName, lastName, dateOfBirth, profilePicture, rating, id, boughtProperties, age, attribute)  
- Seller(firstName, lastName, dateOfBirth, sellerType, profilePicture, rating, id, listedProperties, soldProperties, age)  
- Property(name, rooms, photos, propertyType, price, socioeconomicStatus, status)  
- Appointment(date, status)  
- Review(buyerID, rating, message)  
- Subscription(belongsTo, startDate, endDate, isActive)  
- Address(id, name)  
- Neighborhood(id, name)
- City(id, name)  
- Province(id, name)  
- Visitor()  

### 3.6 Design constraints
- Since this is a new solution being developed from scratch, there are currently no limitations.


