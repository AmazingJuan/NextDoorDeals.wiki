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
- **NDD**: Abbreviation for NextDoorDeals, the name of the platform
- **Socioeconomic Status**: A Colombian classification system (1–6) that categorizes residential areas based on income and infrastructure 
- **NIT**: Tax Identification Number, mandatory for users of type **BusinessUser** 
- **SMTP**: Simple Mail Transfer Protocol, used for sending emails (e.g., via SendGrid)
- **SQLite**: A lightweight, embedded relational database management system  
- **DNI**: National Identification Document (for **PersonUser**)  
## 2. References

### 2.1 Interfaces Supporting Data
**Google Maps API**:  
- Pricing: [$200/month post-trial](https://cloud.google.com/maps-platform/pricing) (50k map loads) 
- Integration: See *Interfaces with Services (Section 1.3.1.4)*

**Wompi Payment Gateway**:  
- Compliance: Adheres to Colombian financial regulations (refer to *Payment and Subscription Management, Section 1.3.2.5*) 

**SendGrid SMTP**:  
- Email Service: [$15/month for 10k emails](https://sendgrid.com/pricing/) (used for account verification, Section 1.3.2.5)  

**Formal References**:  
- [Colombian Law 1581 (2012)](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981)  
- [Django Documentation](https://docs.djangoproject.com/en/5.1/)
- Google Maps Documentation](https://developers.google.com/maps/documentation) 
- [SendGrid Documentation](https://www.twilio.com/docs/sendgrid)

## 3. Specific requirements
### 3.1 External interfaces
  <table>
    <tr>
      <th>Attribute</th>
      <th>Details</th>
    </tr>
    <tr>
      <td><strong>Name of item</strong></td>
      <td>Google Maps API</td>
    </tr>
    <tr>
      <td><strong>Description of purpose</strong></td>
      <td>Display property locations on an interactive map within the platform.</td>
    </tr>
    <tr>
      <td><strong>Source of input/destination of output</strong></td>
      <td>
        <strong>Input:</strong> Address and coordinates from our property model.<br>
        <strong>Output:</strong> An embedded map widget on the property detail page.
      </td>
    </tr>
    <tr>
      <td><strong>Valid range, accuracy, and/or tolerance</strong></td>
      <td>Coordinates must be within Colombia, with an approximate accuracy of ±10 meters.</td>
    </tr>
    <tr>
      <td><strong>Units of measure</strong></td>
      <td>Coordinates in decimal degrees; distances in meters.</td>
    </tr>
    <tr>
      <td><strong>Timing</strong></td>
      <td>The map is loaded when the property page is requested.</td>
    </tr>
    <tr>
      <td><strong>Relationships to other inputs/outputs</strong></td>
      <td>Uses data from the <em>Property</em> model.</td>
    </tr>
    <tr>
      <td><strong>Screen formats/organization</strong></td>
      <td>Displayed as a widget on the property detail page.</td>
    </tr>
    <tr>
      <td><strong>Window formats/organization</strong></td>
      <td>Adapts to mobile view, either in a modal or a responsive section.</td>
    </tr>
    <tr>
      <td><strong>Data formats</strong></td>
      <td>Data exchanged in JSON (handled by Django views).</td>
    </tr>
    <tr>
      <td><strong>Command formats</strong></td>
      <td>Basic HTTP requests made by Django to retrieve data.</td>
    </tr>
    <tr>
      <td><strong>End messages</strong></td>
      <td>HTTP status codes (e.g., 200 OK for success).</td>
    </tr>
  </table>

  <table>
    <tr>
      <th>Attribute</th>
      <th>Details</th>
    </tr>
    <tr>
      <td><strong>Name of item</strong></td>
      <td>Wompi Payment Gateway</td>
    </tr>
    <tr>
      <td><strong>Description of purpose</strong></td>
      <td>Process payments for seller subscriptions.</td>
    </tr>
    <tr>
      <td><strong>Source of input/destination of output</strong></td>
      <td>
        <strong>Input:</strong> Payment form data entered by the seller.<br>
        <strong>Output:</strong> Payment confirmation and update of subscription status.
      </td>
    </tr>
    <tr>
      <td><strong>Valid range, accuracy, and/or tolerance</strong></td>
      <td>Transaction amounts must be greater than zero.</td>
    </tr>
    <tr>
      <td><strong>Units of measure</strong></td>
      <td>Currency in Colombian Pesos (COP).</td>
    </tr>
    <tr>
      <td><strong>Timing</strong></td>
      <td>The payment process occurs during the seller's subscription flow.</td>
    </tr>
    <tr>
      <td><strong>Relationships to other inputs/outputs</strong></td>
      <td>Linked to the <em>Subscription</em> model in our Django app.</td>
    </tr>
    <tr>
      <td><strong>Screen formats/organization</strong></td>
      <td>Payment form embedded in the website, or via a redirection to a secure page.</td>
    </tr>
    <tr>
      <td><strong>Window formats/organization</strong></td>
      <td>Can be shown in a modal window or as a dedicated page.</td>
    </tr>
    <tr>
      <td><strong>Data formats</strong></td>
      <td>Data exchanged in JSON format using Django views and forms.</td>
    </tr>
    <tr>
      <td><strong>Command formats</strong></td>
      <td>Simple HTTP POST requests from a Django form submission.</td>
    </tr>
    <tr>
      <td><strong>End messages</strong></td>
      <td>HTTP status codes and messages returned to the Django view (e.g., success message on payment confirmation).</td>
    </tr>
  </table>
  <table>
    <tr>
      <th>Attribute</th>
      <th>Details</th>
    </tr>
    <tr>
      <td><strong>Name of item</strong></td>
      <td>SendGrid SMTP Service</td>
    </tr>
    <tr>
      <td><strong>Description of purpose</strong></td>
      <td>Send emails for account verification, password resets, and notifications.</td>
    </tr>
    <tr>
      <td><strong>Source of input/destination of output</strong></td>
      <td>
        <strong>Input:</strong> User details and email content from our Django application.<br>
        <strong>Output:</strong> Emails sent to end users.
      </td>
    </tr>
    <tr>
      <td><strong>Valid range, accuracy, and/or tolerance</strong></td>
      <td>Emails must be formatted correctly (HTML or plain text).</td>
    </tr>
    <tr>
      <td><strong>Units of measure</strong></td>
      <td>N/A (measured by the number of emails sent and response time).</td>
    </tr>
    <tr>
      <td><strong>Timing</strong></td>
      <td>The email is sent as soon as the user action triggers it (e.g., registration or password reset request).</td>
    </tr>
    <tr>
      <td><strong>Relationships to other inputs/outputs</strong></td>
      <td>Works with the <em>User</em> model to retrieve email addresses and other relevant data.</td>
    </tr>
    <tr>
      <td><strong>Screen formats/organization</strong></td>
      <td>Email content is designed to be clear, but it is not directly displayed on a web page.</td>
    </tr>
    <tr>
      <td><strong>Window formats/organization</strong></td>
      <td>Not applicable, as the email sending process happens in the background.</td>
    </tr>
    <tr>
      <td><strong>Data formats</strong></td>
      <td>Emails are formatted as MIME messages (HTML or plain text).</td>
    </tr>
    <tr>
      <td><strong>Command formats</strong></td>
      <td>Uses simple SMTP commands triggered by Django’s email functions.</td>
    </tr>
    <tr>
      <td><strong>End messages</strong></td>
      <td>Confirmation via SMTP response codes (e.g., 250 OK).</td>
    </tr>
  </table>

### 3.2 Functions

**FR-1:** The **NDD** system SHALL BE ABLE TO retrieve FROM the database and display ALL THE properties that are listed for sale
- **Validation Criteria:** The system must successfully query the database and return all active (it means not sold yet) property listings

**FR-2:** The **NDD** system SHALL PROVIDE sellers and buyers WITH THE ABILITY TO chat with one another
- **Validation Criteria:** Users must be able to send and receive messages in a real-time chat interface, with message delivery confirmation

**FR-3:** IF a user registers a new account, THEN the NDD system SHALL PROVIDE the user WITH THE ABILITY TO choose BETWEEN a buyer or seller profile.
- **Validation Criteria:** Users must successfully select a role (buyer/seller) during account creation and be assigned corresponding permissions

**FR-4:** The **NDD** system SHALL PROVIDE sellers WITH THE ABILITY TO publish property listings with detailed information
- **Validation Criteria:** Upon submission, the system must store the property's details as a database entry, ensuring it is retrievable via queries

**FR-5:** The **NDD** system SHALL PROVIDE sellers WITH THE ABILITY TO access analytics on web application visits categorized by DAILY, WEEKLY, and MONTHLY metrics
- **Validation Criteria:** Sellers must be able to view a dashboard displaying the number of visits the web application had with filtering options for different timeframes

**FR-6:** IF a registered user wants to access the system, THEN the NDD system SHOULD PROVIDE the user WITH THE ABILITY TO log in.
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

**FR-16:** IF a seller subscribes to a premium plan, THEN the NDD system COULD PROVIDE the seller WITH THE ABILITY TO highlight their properties.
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

**FR-22:** The **NDD** system SHOULD BE ABLE TO send FROM SendGrid SMPT THE user email confirmation
- **Validation Criteria:** The user should receive an email to confirm their email in their email inbox.

**FR-23:** The **NDD** system SHOULD BE ABLE TO send FROM SendGrid SMPT THE user password change email
- **Validation Criteria:** The user should receive an email to change their password in their email inbox.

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
In this domain model you'll find all relations with their corresponding multiplicity

![Domain Model](https://github.com/user-attachments/assets/7a67fefe-f466-4ed7-8107-8cd861513aca)

#### 3.5.1 Data entities and their relationships
Here, you will find the database entities and their relationships. It is important to note that the relationships are presented in a unidirectional manner. This means that if there is a relationship from Property to Address, the corresponding relationship from Address to Property will not be listed in the following table

We consider this table as a complete set of requirements. If an attribute is marked as text, it explicitly means that it is required to be a string and so on


<table border="1">
<tr>
<th>Entity</th>
<th>Attributes</th>
<th>Type</th>
<th>Related with</th>
</tr>

<tr>
<td>User</td>
<td>username, password, profilePicture, rating, email, phone, userType, registrationTime, emailConfirmed</td>
<td>string, string, image ,float, string, string, string, timestamp, boolean</td>
<td>Property (manages, buys, sells), Appointment (asks for, decides over, interacts), PersonUser (could be a), BusinessUser (could be a), Subscription (acquires), User (chats with, rates), UserType (possesses a)</td>
</tr>

<tr>
<td>PersonUser</td>
<td>firstName, lastName, dni, dniType, DoB, age, role</td>
<td>string, string, string, string, timestamp, int, int</td>
<td>Role (possesses a)</td>
</tr>

<tr>
<td>BusinessUser</td>
<td>businessName, nit, role</td>
<td>string, string, int</td>
<td>Role (possesses a)</td>
</tr>

<tr>
<td>Subscription</td>
<td>belongsTo, startDate, endDate, isActive</td>
<td>int, timestamp, timestamp, boolean</td>
<td></td>
</tr>

<tr>
<td>Role</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>Property</td>
<td>id, name, rooms, photos, propertyType, price, socioeconomicStatus, status, antiquity</td>
<td>int, string, int, images, int, float, int, int, int</td>
<td>PropertyType (possesses), Address (located at), Review (gets), PStatusType (possesses)</td>
</tr>

<tr>
<td>PropertyType</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>PStatusType</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>UserType</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>Appointment</td>
<td>pID, rID, date, status</td>
<td>int, int, datetime, int</td>
<td>AStatusType (possesses)</td>
</tr>

<tr>
<td>AStatusType</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>Review</td>
<td>reviewid, pID, uid, rating, message</td>
<td>int, int, int, float, string</td>
<td></td>
</tr>

<tr>
<td>Address</td>
<td>id, roadType, road, roadPrefix, crossingPrefix, roadCardinality, crossingCardinality, plateNumber, neighID</td>
<td>int, int, string, string, string, int, int, string, int</td>
<td>Neighborhood (belongs to)</td>
</tr>

<tr>
<td>Neighborhood</td>
<td>id, name, dID</td>
<td>int, string, int</td>
<td>District(belongs to)</td>
</tr>

<tr>
<td>District</td>
<td>id, name, cityID</td>
<td>int, string, int</td>
<td>City (belongs to)</td>
</tr>

<tr>
<td>City</td>
<td>id, name, provinID</td>
<td>int, string, int</td>
<td>Province (belongs to)</td>
</tr>

<tr>
<td>Province</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>RoadType</td>
<td>id, road</td>
<td>int, string</td>
<td></td>
</tr>

<tr>
<td>Cardinality</td>
<td>id, name</td>
<td>int, string</td>
<td></td>
</tr>

</table>


- **User**: Represents who interacts with properties, appointments, and other users
- **PersonUser**: A regular user with personal identity information
- **BusinessUser**: A company-associated user with business-related details
- **Subscription**: Tracks a user's active membership in the platform
- **Role**: Defines the permissions and accessibility of a user, either buyer or seller
- **UserType**: Categorizes users based on their function in the system, either person user or bussiness user
- **Property**: Represents real estate available for sale or rent
- **PropertyType**: Specifies the classification of properties
- **PStatusType**: Defines the availability or condition of a property
- **Appointment**: A scheduled visit to a property between a buyer and seller
- **AStatusType**: Indicates the actual information of an appointment
- **Review**: A user's feedback and rating about a property
- **Address**: Specifies the location of a property
- **Neighborhood**: Groups zones within a specific local area
- **District**: Represents a city localities
- **City**: Defines where in the globe the property is in
- **Province**: Defines where in the globe the property is in
- **RoadType**: Defines different classifications of streets and avenues
- **Cardinality**: Provides additional details related to addresses

#### 3.5.2 Frequency of use requirements

- **LDR:** The User entity data shall be accessed and updated whenever a user logs in or registers 
- **LDR:** The PersonUser or BusinessUser entity data shall be updated upon user registration, depending on the user type  
- **LDR:** The Appointments entity data shall be updated whenever a user requests, accepts, or declines an appointment 
- **LDR:** The PropertyType entity data shall be accessed once when a user starts creating a new property
- **LDR:** The UserType and Role entity data shall be accessed once when a user registers to determine their account type
- **LDR:** The Property entity data shall be updated whenever a user posts a new property listing

#### 3.5.3 Accessing capabilities requirements

- **LDR:** The User entity data shall only be accessed by the authenticated user associated with the record. No other user, including buyers and sellers, shall have permission to update another user's personal data, except for administrators
- **LDR:** The Property entity data shall only be modified or deleted by the property owner. Unauthorized users, including other sellers, shall be restricted from making any changes
- **LDR:** The Appointments entity data shall be restricted to the users involved in the appointment. No external users shall be able to view, modify, or cancel an appointment in which they are not a participant
- **LDR:** The UserType and Role entity data shall only be accessed by the authentication system during register. Manual modifications by any person shall not be allowed
- **LDR:** The Subscription entity data shall only be accessible by the seller who owns the subscription and administrators. Sellers shall be able to alter subscription status manually (cancelling it)

#### 3.5.4 Integrity requirements

- **LDR:** The system shall ensure that each property has a unique identifier and cannot be duplicated
- **LDR:** The system shall ensure that property prices shall be greater than zero before being stored
- **LDR:** The system should verify that an appointment cannot be scheduled if the selected time slot is already booked by another user
- **LDR:** The system shall ensure that the socioeconomic status of a property is a value between 1 and 6 when creating a new listing
- **LDR:** The system shall forbid users with the buyer role to list, edit, or delete properties
- **LDR:** The system shall forbid users with the buyer role to decide over appointments
- **LDR:** The system shall forbid users with the buyer role to review properties
- **LDR:** The system shall forbid users with the buyer role to access web application visits analytics
- **LDR:** The system shall forbid users with the seller role to review properties

#### 3.5.5 Data retention requirements

- **LDR:** The database shall store users account data indefinitely
- **LDR:** The database shall store user ratings and property reviews permanently

### 3.6 Design constraints
- **DC:** The system shall comply with **Colombian Law 1581 of 2012 (Habeas Data Law)** regarding personal data protection, ensuring users can request data deletion or modification

## 4. Video
[Click here to see our video](https://youtu.be/p5h5r31wX7g)
