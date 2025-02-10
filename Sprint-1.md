# Product Vision Board
![NEXTDOORDEALS - VISION BOARD (1)_page-0001](https://github.com/user-attachments/assets/91275e58-cfb5-4eb9-a0ed-dfa9079dd7d2)
# **Functional Requirements**
Below are the functionals requirements identified to date, categorized by their priority using the MoSCoW framework.

## Must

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

## Should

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

## **Could**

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

## Won't

- **FR-22:** The **NDD** system COULD PROVIDE users WITH THE ABILITY TO place bids on properties through an auction system

# Domain Model
![Domain Model](https://github.com/user-attachments/assets/8abd3dd1-0182-4a93-9977-4c8046502170)

