# Project Design

![Project Design](http://i.imgur.com/CoYOwda.png)

Note: I have slighted reduced the original scope of the project as featured in the project description. I have removed the `Actor` role and kept the `Buyer` and `Seller` roles. Only two human roles are required for the project for graduate students.

## Design Description

### Users

- One type of user will be an anonymous user. They will only be able to view information and have no associated fields or relationships with domain objects.
- All other users will have a username, password, and email address. There will be an admin user which will be capable of performing CRUD operations on all domain objects and other users.
- There will be a Standard User. A Standard User will have a first name, a last name, and a description for their profile page. Users will be capable of following other users which will put them into a follow list for easy access. A Standard User can follow many users and be followed by many users. Standard Users will be able to create reviews for movies (one user can have many reviews), like movies (one user can like many movies), and create orders for Products (one user can have many Orders). Because of this, a Standard User can also be known as a Buyer.
- A Seller has all properties of a Standard User / Buyer. A Seller can also list many Products to be sold. When someone creates an Order for a Product, the Seller is the seller of that order. Therefore, a Seller can have many Orders.

### Domain Objects

- Movie
   - A movie will have a unique ID and a title at a minimum. A movie can also have a tagline, status, runtime, revenue, release date, list of production company names, poster URL, overview, budget amount, backdrop URL, and list of movie trailer URLs. A Movie can have many Reviews. A Movie can be liked by many users. A movie can have multiple genres. A movie can have many products being sold for it by Sellers.
- Review
   - A Review will have a unique ID, a boolean isRecommended describing if the user recommends the movie, and the text of the review. A Review will have one User associated with it. A Review will have one Movie associated with it.
- Genre
   - A Genre will have a unique name and a name of the Genre (like "Horror"). Genres can have multiple movies associated with it.
- Product
   - A Product will have a unique ID, a description of the Product, and the price of the product. Additionally, there may be an image for the Product. A Product represents something related to a movie like a DVD or VHS being sold for a movie. A Product is associated with a single movie. A Product will have one seller associated with it. A Product can have multiple categories (VHS, DVD, etc.) associated with it. This is because a Product may contain multiple items. A Product will optionally have an Order associated with it if someone has purchased it.
- Category
   - A Category represents a type of a Product like DVD, clothing, electronics, etc. A Category will have a unique ID as well as a product type which is the name of the product category. Multiple Products may be sold for a single Category.
- Order
   - An Order will have a unique ID. It is mostly defined by its relationships to users and domain objects. An Order will be associated with one Product and one Seller. An Order will also be associated with exactly one User. Based on these relationships, a Seller can email to a Standard User to manage the sale of the Product.

Design created using Gliffy. Image hosted via Imgur.

# Update for Final Project

![Project Design](http://i.imgur.com/6DggRES.png)

Description is the same except categories and genres have been removed. Additionally, there are no Order domain objects. If a Product has a buyer, it has been bought. This concept has replaced the concept of the Order.