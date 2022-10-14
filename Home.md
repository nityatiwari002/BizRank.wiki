# LLD
## Database Schema
### * Brand
> * **Personal info**
> > * State (required)
> > * City (required)
> > * Pincode  (required)

> * **Brand Info**

> > * Logo (required)
> > * Name (required, unique)
> > * Description (required)
> > * Website
> > * Payment Options available (required) (Array of strings)
> > * Expected Delivery Time (required)
> > * Product Categories (required) (Array of ID of products)
> > * Social Media Handles 
> > * Instagram (url)
> > * Facebook (url)
> > * Youtube (url)
> > * Business Contact Number (required)
> > * FAQs

### * Brand Ownership

> * UserID (required)
> * BrandID (required)

### * Products

> * Product ID (required)
> * Title (required)
