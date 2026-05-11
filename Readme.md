Project Title:FOODIE REVIEWS
Overview:
A local food review website for food lovers in Baguio City. Browse honest reviews, discover hidden gem spots, submit your own star ratings and comments, and find restaurants directly on Google Maps.

Features:
*Food cards category - Hearty, Spicy, Dessert, Street Food
*Ratings and comment system from users
*Goolge maps
*Search bar
*Fully Responsive

Project Structure:
├── index.html          # Homepage with featured cards
├── reviews.html        # All reviews with filter, search, sort
├── top-picks.html      # Hidden Gems page
├── contact.html        # Contact page
├── css/
│   └── style.css       # All styles
└── images/             # Food images

Getting started
*Download the project and open the index.html.
*Open VScode, open project folder then run it on Live server.

Adding Food Card:
Go to reviews.html, add new object to reviews array inside the script
example:
{
    id: 16,                              
    title: "Your Food Name",
    location: "Street or Area",     
    price: 150,                        
    category: "hearty",                 
    image: "images/your-image.jpg",
    text: "Short description.",
    date: "Just now",
    mapQuery: "Restaurant Name, Baguio City" 
}

Techstack:
*HTML
*CSS
*JavaScript
