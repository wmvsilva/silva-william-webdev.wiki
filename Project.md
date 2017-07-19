# project1

I am interested in the following API “The Movie Database (TMDb) API” which is described here https://www.programmableweb.com/api/movie-database-tmdb and accessible from the following URL: https://api.themoviedb.org/3/

**Note: The project as I have listed it below is not my final project. I have added extra users and domain objects so that I could comply with all the requirements in project1. Project1 requires more users and domain objects than the final project.**

## Problem Statement

For my project, I plan on making a movie database. My problem statement is that a user may want to go onto a website and view information about movies while also being able to review or like a movie. Additionally, if a user is interested watching a movie, they may want to buy copies of the movie on VHS, DVD, or Blu-ray or they may want to sell their own copies of the movie. Also, actors will be able to make accounts and promote movies on the website. Actors can also sell special movie paraphernalia to users.

## High Level Description

To solve this problem, I will create a website called the Movie Index (working title). On the Movie Index (MI) system, an anonymous user can search for movies and view movie information such as the movie poster, cast, release date, and trailers. An anonymous user can also create an account and login. After logging in, a user will be capable of writing reviews for movies as well as adding movies to their favorites list or “liking” movies. Users will also have profiles which will list their liked movies and their reviews. Users can comment on other users’ profiles. A regular user is also a buyer. When viewing a movie, buyers can view the DVDs being sold for that movie that have been listed by other users. When they click on one of these links, they will be able to buy the DVD from the other user. Additionally, there will be another type of user called a seller. Sellers will be able to list their DVDs as for-sale and see if anyone has bought their DVDs. On a seller’s profile, you will see what items they are selling as well as their favorited movies and reviews. Actors can make accounts to promote their movies as well as have an extended profile listing the movies they have been in as well as linking it to their twitter feed. Actors can sell products as well – specifically special movie paraphernalia they may have acquired on the set.

### Potential Domain Objects
1.	Movie – represents a movie. Users can view a movie to see its actors, trailers, runtime, and general description.
2.	Product – represents a DVD, VHS, Blu-ray, etc. being sold by a seller.
3.	Review – represents a review of a movie made by a user
4.	Genre – a category for a movie
5.	Category – categories of products being sold

### Potential Human Users
1.	Buyer – Can view movie information, like movies, and review movies. Capable of buying DVDs that other users have listed
2.	Seller – Can list DVDs for sale and see orders people have made
3.	Actor – An actor/actress for a movie

### Goals each User could accomplish using my website
1.	Buyer
	* View movie information
	* Like a movie
	* Review a movie
	* Buy movies that others have listed
	* Comment on other user’s profiles
	* Follow other users and actors
2.	Seller
	* List DVDs for sale
	* View orders that have been made
	* Contact user that has bought a DVD using a form that sends an email
	* Everything that a buyer can do
3.	Actor
	* Comment on movies they are in to promote them
	* Display on their profile a list of all the movies they are in
	* Link their Twitter to their profile so their followers can stay up to date
	* Sell paraphernalia for a movie

### Relations that each user has with other users
1.	Buyer
	* Can favorite/follow other users
	* Can comment on other user’s profiles
	* Can buy products from sellers
2.	Seller
	* Can message users who bought their item
	* Can sell their item to users
3.	Actor
	* Can comment on user’s profiles
	* Can block users from commenting on their profile

### Relations each human user has with domain objects
1.	Buyer
	* Can like/favorite a movie
	* Can create a review
2.	Seller
	* Can like a movie
	* Can review a movie
	* Can sell a movie
3.	Actor
	* Can comment on a movie in a special actor section
	* Can sell movie paraphernalia for a given movie

### Relations that each domain objects have with other domain objects
1.	Movie
	* A movie can have multiple products being sold for it
	* A movie will have one genre for it
2.	Product
	* Many products can be sold for a single DVD
	* Products will be part of one category
3.	Review
	* A movie will have several reviews
	* Reviews can link to product category the reviewer used (DVD, Blu-ray, etc.)
4.	Genre
	* Every movie will have one genre
	* Users will be able to look at reviews for a given genre so a genre will be associated with many reviews.
5.	Category

	* Products will be part of one category

	* Reviews can list the product category that the reviewer used to watch the film

