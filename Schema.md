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
 - **created**: Date of creation, may be auto generated
 - **created_by**: Reference the user collection, person creating the product
 - **last_updated**: date of last update to product information, auto generated
 - **last_updated_by**: references the user table, person that updated the product
 - **manufacturer**: The name of the manufacturer

# Product_Retailer [product_retailer]
_Defines which product a retailer carries._
 - **id**: Unique system generated id
 - **retailer**: reference to retailer collection
 - **product**: reference to product collection
 - **current_price**: the current in force price
 - **special**: Boolean if this product is on special.
 - **quantity**: The current quantity in stock
 - **quantity_history**: sub collection that tracks the history of quantities of this product for this retailer.
   - **date**: The date of the event
   - **amount**: The amount of change in the quantity. Use negative numbers to remove items from stock.
   - **event**: What caused the change: purchase, restock, adjustment
 - **price_history**: array of price changes over time
   - **date_inforce**: date this price comes into force 
   - **price**: the price at this date
   - **changed_by**: reference to the user collection, the person making the price change



