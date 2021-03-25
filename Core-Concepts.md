# Contents

1. [Rendering Pages](#rendering-pages)

This page covers a couple of core concepts that are referenced throughout the wiki. Each section contains both basic and detailed levels of information about a topic.

# Rendering Pages

Rendering pages is a crucial concept to understand because it's how the server creates the HTML pages it sends back. The system allows the server to "pre-fill" pages with the data required, then send that page to the user. This makes sure that pages contain the minimum amount of data, and that there are no data links between the server and the client that can be reversed.

#### Basic
When a user requests a page from a website, the website must send back HTML code that can be displayed by the browser. Basic web servers store the HTML code as `.html` files, and simply send the same file whenever somebody requests that page.

However, this web server is more complicated because its pages have data that can change. Therefore, the pages have to get data from the web server. This problem could be solved by adding code to the HTML file that gets data from the server once it's been displayed. However, this allows hackers to request data from the server using the same code the page uses. Ideally, the user should not have access to any code that can be used to get data from the server. So simply adding code to the HTML file is not ideal.

However, there's another solution, page rendering. Basically, the server uses a template and fills out all the data the page needs. Then, it renders the filled-out template into HTML code. Finally, it sends that HTML code to the user.

Using this method, the page already has the data filled in. The user doesn't have access to any code that could be used to get data from the server, and only the data needed for displaying the page was sent. If the data on the page needs to change, the server can simply instruct the page to reload, which will repeat the process.

This method is what the server uses to display pages.

#### Detailed
All HTML pages that the server responds with are rendered using express's Pug middleware, specifically using the `res.render()` method. The pug files are written to take certain data, and required data is passed in the options argument of the `res.render()` method.

In this app, all pages must take at least two arguments, `title` and `user`. Other data is optional and depends on the page being rendered. Page templates can be found in the `views` folder of the repository.