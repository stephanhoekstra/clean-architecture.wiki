# Discovering the clean architecture
Skip this paragraph to get to the good stuff.

As a junior web developer I have for a long time been brought up to go about engineering web-applications like this:

> Project manager: "the client wants this online shop where you can order products." 

> Me: "Hmm, ok but we have to save the orders somewhere. I guess we need a database with columns. And I will create a webpage to show them".

> Project manager: "Oh, and if the product is not available, you should not be able to order it, obviously."

> Me: "Right, you could have told me earlier. Ok, I'll add a column to the database and filter on that."

Three months later: 
> Project Manager: "Why do we have so many bugs? Why does the page load so slowly? Why does it take you so long to make changes to the system?"

I had some hunches... Because the database had become the bottleneck. Because presentation logic was mixed up with business logic and data access. Because testing was so painful that we never really properly tested anything. 
But I could never articulate a solution.

A couple of years later I came across an inspiring talk by Robert Martin about seperation of concerns. It hit home with me because I had always had some intuition that I had been going about things entirely the wrong way but nobody had ever showed me how to do it _right_, untill then.

`https://www.youtube.com/watch?v=WpkDN78P884`

In this talk Uncle Bob describes a different approach, a clean architecture in which the behaviour of the application is central, and decoupled from and "the web" and "the database". Those things are still important, but they do not drive the design. They do not bleed into the business logic.  
  
But there was a problem! Uncle Bob _didn't show me any source code_. I didn't grasp the ideas well enough to implement them without an example.

So I bought and read his books and video courses, and learned a lot in the process.
But I was still struggling trying to apply these principles in real world projects. 

After a while I figured out an approach that adheres to some of these principles and also works really well for me in practice. 
This blogpost is about sharing the code example that I wish my younger self would have had access to years ago. 

Maybe it can save some of you some time. 

#Clean architecture in a nutshell
If you are unfamiliar with the 'clean architecture' I suggest watching the videos (or this new one from OOP 2015 that was recently posted on youtube: https://www.youtube.com/watch?v=0oGpWmS0aYQ
https://blog.8thlight.com/assets/posts/2012-08-13-the-clean-architecture/CleanArchitecture-81565aba46f035911a5018e77a0f2d4e.jpg
https://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html

I just 

# Implementing the clean architecture with .Net and MVC
##use cases 
##entities 
##gateways 
##presenters 
##web 
##db

# Useful frameworks that make life easy
- todo

# When to use this approach
todo

# Feedback
todo
