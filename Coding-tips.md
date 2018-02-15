On this page I would like to add some tips for writing better code - If you have other remarks or ideas, please just update the page.

- We need to start seperate the javascript code from the HTML and divide in different logical chunks (JS files) like game.js, menu.js ... (pull request #332 has loads of info on this, the menu section is a prime example on how to do it)
- Use the new pop ups created in the menu section
- Use standard HTML checks on input field (input type=number, type=password ...) instead of javascript (see pull request #359 for tips on this by Nico)
- Use stored procedures (check out pull request #359 for a lot of info on stored procedures by Nico) 
- The database tables themselves can be documented in mysql as well using techniques explained in pull request #381 - We should do this
- JavaScript tips by Nico #449 