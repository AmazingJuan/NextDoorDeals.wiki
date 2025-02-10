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
- **FR-1:** THE **NDD* system **SHALL PROVIDE** users **WITH THE ABILITY TO** view **ALL THE** properties that are for sale **FROM** the database (validation criteria: every property registered in database could be visualized by the user).

- **FR-2:** THE **NDD** system **SHALL PROVIDE** users **WITH THE ABILITY TO** send and receive messages FROM the built-in chat system.

- **FR-3:** The **NDD** system **SHALL PROVIDE THE USERS WITH THE ABILITY TO** choose **BETWEEN** buyer or seller profile during registration.

- **FR-4:** The **NDD** system **SHALL PROVIDE the users WITH THE ABILITY TO** publish properties with detailed information

- **FR-5:** THE **NDD** system **SHOULD PROVIDE** the users **WITH THE ABILITY TO** log in to the site

- **FR-6:** The **NDD** system **SHOULD PROVIDE** the users **WITH THE ABILITY** to filter **THE** properties by socioeconomic status.

- **FR-7:** The system **SHOULD PROVIDE the users WITH THE ABILITY to filter THE properties by district.

- **FR-8:** The system SHOULD PROVIDE the users WITH THE ABILITY to filter THE properties by price.

- **FR-9:** THE **NDD** system SHOULD PROVIDE the users
WITH THE ABILITY TO register into the site

- **FR-10:** The **NDD** system SHOULD PROVIDE the users
WITH THE ABILITY TO edit their profile information

- **FR-11:** The **NDD** system SHOULD PROVIDE the sellers
WITH THE ABILITY TO edit their published properties

- **FR-12:** The **NDD** system SHOULD PROVIDE the buyers
WITH THE ABILITY TO request an appointment
with sellers to visit properties

- **FR-13:** The **NDD** system SHOULD PROVIDE The sellers
WITH THE ABILITY TO respond AN appointment
requested by a buyer

- **FR-14:** The **NDD** system COULD PROVIDE the sellers
WITH THE ABILITY TO highlight their properties
trough a premium subscription

- **FR-15:** The **NDD** system COULD PROVIDE the users 
WITH THE ABILITY TO purchase a subscription online

- **FR-16:** The **NDD** system  COULD PROVIDE the buyers 
WITH THE ABILITY TO rate ALL THE properties
using a review system

- **FR-17:** The **NDD** system COULD PROVIDE the users
WITH THE ABILITY TO visualize ALL THE properties
locations on an interactive map

- **FR-18:** The system COULD PROVIDE the users 
WITH THE ABILITY TO mark properties as favourites

- **FR-19:** The system COULD PROVIDE the users WITH THE ABILITY TO rate one another.

- **FR-20:** The system SHOULD PROVIDE the users WITH THE ABILITY TO visit ALL THE other users profile.


### 3.3 Usability requirements 

- **1.** Efficiency in property search 
- **2.** Ease of navegation 
- **3.** Clear interaction for property viewing 
- **4.** Ease of scheduling property visits 
- **5.** Efficient communication between buyer and Seller   

### 3.4 Performance requirements

- **1.** Pages must load under **3 seconds**
- **2.** Searching and filtering process must be done and displayed in less than **2 seconds** 
- **3.** The system must confirm a property listing in less than **5 seconds** 
- **4.** concurrency requirement
- **5.** scalability requirement

### 3.6 Design constraints
- Since this is a new solution being developed from scratch, there are currently no limitations.


