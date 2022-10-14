# LLD

     * We are using a monolithic architecture as it is good for 


## Database Schema
### * Brand
    * **Personal info**
         * State (required)
         * City (required)
         * Pincode  (required)

    * **Brand Info**

         * Logo (required)
         * Name (required, unique)
         * Description (required)
         * Website
         * Payment Options available (required) (Array of strings)
         * Expected Delivery Time (required)
         * Product Categories (required) (Array of ID of products)
         * Social Media Handles 
         * Instagram (url)
         * Facebook (url)
         * Youtube (url)
         * Business Contact Number (required)
         * FAQs

### * Brand Ownership

    * UserID (required)
    * BrandID (required)

### * Products

    * Product ID (required)
    * Title (required)


## Tech Stack
Monolithic Architecture for rapid development.
A monolithic architecture helps us achieve Easier and Faster Development and we have organised our project using the following technologies:
    * **Frontend** - Reactjs and Material UI
    * **Backend** - Nodejs
    * **Database** - NoSQL database (MongoDB)
