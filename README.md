This is my project below are references and resources I used and then an explaination about my 
project.

https://neat-food.com/   (food index page)

https://www.cosmopolitan.com/lifestyle/advice/a61780/easy-ways-to-freshen-room/ 		Room (index page)

https://www.istockphoto.com/photos/cartoon-of-a-location (location Index page)

https://www.stickpng.com/img/icons-logos-emojis/tech-companies/bookingcom-logo-thumbnail  (logo)

https://images.app.goo.gl/J57N4QPQK3Nv3GQp8 (about page room)

https://images.app.goo.gl/rFvMrKaL3byRek737 (about page hotel)

https://images.app.goo.gl/4nUQhjX6PKP7pjSs9 (about page food)

https://images.app.goo.gl/cLRM4hr6ktmmVxaK7 ( hotel for Search.html page)

https://images.app.goo.gl/z7iuwure8hdXHmae7 (hotel for hoteset_deals page)

https://images.app.goo.gl/fRJShFEmAJ57sf4F6 ( Map for hotel.html page)


HTML & Design:
https://developer.mozilla.org/en-US/docs/Web/HTML
https://css-tricks.com
https://www.w3schools.com/
https://getbootstrap.com - Provides responsive design
https://fontawesome.com/ for Icons £

My project structure is similar to the example we were provided.
We use the Jinja templating engine and render the templates with the provided script, which generates web pages in the site directory.
There are some constant pages located in the partials directory, such as the footer, navbar, and base templates.
I keep my CSS files in the /static/css/ directory and link them to my project through base.jinja like this:
<link rel="stylesheet" href="/static/css/styles.css">.
To store data in a structured format, I use JSON and YAML files.
All images used in the project can be found in the /static/images/ directory.

There is no backend server for this project. It is about hotel mobile application (web view).
In order to implement one of the wire frames as modal, I did fake it and made new page for that.

Also I used same picture for some images. for hotel or deals.

