Document the data schema here. The following is a list of collection [collection name] with the document fields.

# Category [categories]
 - **id**: Unique string - since category has no other properties we can use the id as the name of the category.

# Retailer [retailer]
 - **id**: The short name of the retailer can be used as the id e.g Focus-Tec
 - **name**: The full company name for the retailer, e.g. Focus-Tec Limited
 - **retailer_type**: Reference to the retailer_type collection. Describe the main type of retailer such as "computers" or "automobile"
 - **contact_person**: Name of the contact in the retailer company
 - **phone1**: A phone contact for the retailer
 - **phone2**: An optional second phone number
 - **website**: The URL of the retailer's website
 - **address_street**: The street address of the retailer
 - **address_city**: The city address of the retailer
 - **address_zip**: The postal code. This is optional but as TTPost is implementing postal codes we will need this eventually.

# Retailer Type [retailer_type]
 - **id**: Unique id, same as name, e.g. computers
 - **description**: Longer description of the type e.g. Computers and Accessories

# Product [products]
_Even though multiple retailers will carry the same product we will need to duplicate the product entry per retailer. It gets too complicated consolidating the products for multiple retailers with multiple prices etc._

 - **id**: Unique system generated ID
 - **name**: Short name of product
 - **description**: Full description of the product
 - **summary**: A shorter description (50 chars) to be used on summary pages. If missing will truncate the description at 50 chars.
 - **image**: The URL of the product image. Or we may need to make this into an array of images so that a product may have multiple images.
 - **UPC**: The UPC number for the product.
 - **item_type**: Inventory vs service etc. For now default to Inventory.
 - **main_category**: references the category collection
 - **sub_category**: references the category collection
 - **size**: Dimensions of the product
 - **weight**: Shipping weight of the product
 - **special**: Boolean if this product is on special.
 - **retailer**: reference the retailers collection

