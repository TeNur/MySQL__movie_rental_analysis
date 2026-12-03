# MySQL__movie_rental_analysis
SQL &amp; Customer Analytics, retrieving pertinent information on movie rental business using CTEs, Window functions and various types of joins.

The objective:
Movie rental business with 2 stores and 5 month's worth of rental data. The goal in this analysis was to capture the essential information on various sides of the enterprise: business, operational and marketing with the following questions:

# Key questions:

Business:
Which store has brought the most revenue?
How revenue has fluctuated MoM?

Product:
What are the top 3 highest-grossing films per store? How many copies of these films there are?
Which film categories bring the most revenue?

Marketing:
Are there any "at-risk" customers whose rental frequency has dropped significantly?
Customer segmentation: classify customers as "High" "Medium" "Low" value based on total spend

# Key Findings

There is no significant difference between store revenue: both stores have processed rental payments of approximately equal amounts. 
The biggest monthly revenue increase was in July when MoM revenue grew by 194%. This was followed by 17% decrease in revenue in August, after which business revenue decreased in February 2006.
The most revenue generated categories are in Sport, Sci-Fi, Animation. Interestingly these categories are not solely represented in most revenue generated films list. It also appears that the most revenue generated films are different in stores 1 and 2, as such there is no clear one film that could be considered to drive rentals.

The most rented films are in the most expensive rental rate category of USD 4.99, as to be expected. There however seem to be films in the top 50 most rented list that are in lower rental rate bracket.
There are multiple customers who have not rented movies in a while or have rented less movies than before. This is good situation for targeted marketing efforts and further analysis from customer feedback on why this is.

# Recommendations:

Review pricing: It appears that lots of movies of cheaper rental rate of USD 2.99 and less are actively rented out. Increasing their price to USD 4.99 would have an instant positive impact on revenue.

Review inventory: some top movies have only 4 copies or less available. This database cannot answer the question of how often customer has wanted to rent out a movie, and it has not been available, but website traffic / other customer data should be assed to see if more copies of top movies are needed for circulation.

Customer segmentation: can be utilised in Marketing to understand customer base more, help push targeted marketing, offers and deals based on client base. Much further segmentation could be also done based on location, age, types of movies rented etc.

At-risk customers: recommended for marketing to advertising, maybe offering a cheaper rental deal to get customer to come back.

Average spend: Average spent is currently USD 4.20. This possibly could be increased by offering group rental deals or by selling ancillary products such as drinks, snacks etc with rental. 
