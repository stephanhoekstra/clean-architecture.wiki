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

A couple of years later I came across an inspiring talk by Robert Martin about seperation of concerns. It hit home with me because I had always had some intuition that I had been going about things entirely the wrong way. 
But nobody had ever showed me how to do it _right_, untill then.

`https://www.youtube.com/watch?v=WpkDN78P884`

In this talk Uncle Bob describes a different approach, a clean architecture in which the behaviour of the application is central, and decoupled from and "the web" and "the database". Those things still play a role, but they do not drive the design. They do not bleed into the business logic.  
  
But there was a problem! Uncle Bob _didn't show me any source code_. 
I didn't grasp the ideas well enough to implement them without an example.

So I bought and read his books and video courses, and learned a lot in the process.
But I was still struggling trying to apply these principles in real world projects. 

After a while I figured out an approach that adheres to some of these principles and also works really well for me in practice. 
This blogpost is about sharing the code example that I wish my younger self would have had access to years ago. 

Maybe it can save some of you some time. 

#Clean architecture in a nutshell
If you are unfamiliar with the 'clean architecture', I am not going to explain it in detail here.
I suggest watching the video above by Uncle Bob, who does a much better job.
Alternatively you can have a look at his blog
- https://blog.8thlight.com/assets/posts/2012-08-13-the-clean-architecture/CleanArchitecture-81565aba46f035911a5018e77a0f2d4e.jpg
https://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html
- Or this recent talk aat OOP conference (2015) https://www.youtube.com/watch?v=0oGpWmS0aYQ

I will just summarise some key elements of the architecture here to get you start, and then I will focus on the implementation.

![Clean Architecture (simplified)](https://raw.githubusercontent.com/stephanhoekstra/clean-architecture/master/Content/Clean-Architecture.png)

One of the goals of this architecture is to give center stage to the business of the application / enterprise.
This is visualised above by placing the domain and use cases in the center of the 'onion'. 

Notice that the dependencies in this diagram always point **inwards** when crossing architectural boundaries. This ensures, that your business rules are not mixed with your choices in frameworks. This has some benefits
- separation of concerns
- business rules _just describe_ how your business domain actually works, nothing else
- easy to change data storage, or web framework architecture, without having to change the business rule code
- unit testability and safe refactoring of business rules as you learn more about your domain. (agile)

The 'inwards dependency' rule is not limited to the business rules, but applies everywhere. However, for me, isolation of the business rules is one of the most valuable things this design has to offer.

In practice, these concepts map to my solution in the following ways (in-side -> out):
1. Entities - Plain C# objects which model the domain
2. Use cases - I use 'Interactor objects' which map 1:1 onto use cases 
3. Interface Adapters - ASP.NET MVC Controllers go here. Also database.
4. Frameworks and drivers - The lower level details of the web (Http) which is mostly handled by Asp.Net itself if you're building a web application. The database. 

I will walk you through my implementation of these components in detail.


# Implementing the clean architecture with .Net and MVC
##Starting with the use cases
We use scrum and user stories which capture the intention of the end-user and the business value of the functionality that we're going to build. 
We use backlog refinement session to get to the details of what it actually means to get this user story done.

This can be expressed in a formal use-case. For Example 

> Use case: Create Order
> 
> Data:
> - Customer Id
> - Product Id
> - Product Quantity
> - Shipping Address
> 
> Primary Course
> - The customer issues a "Create Order" command with above data
> - System validates all data
> - System creates order and reserves the requested product quantity in the inventory
> - System delivers order Id to the customer for future reference
>
> Exception Course: Validation Error
> - System delivers the error to customer

We do not necessarilly write these down the use cases in such a formal way, but it is useful to illustrate some aspects of the architecture. 
Notice that this use case describes what needs to happen before we can let the user create an order through the system. 
It does not specify anything about saving the order, or exposing it through a web site. 

The Use case maps nicely onto an Interactor Object:

[code snippet here]
https://gist.github.com/stephanhoekstra/f8e32f65c0f8bb021a7d
 
The interactor takes in a plain request object, and returns a plain response object. Both are passed in or out through the IRequestHandler<TRequest,TResponse> interface, which serves as the boundary Uncle Bob mentions in his talk.

He states that these request-/response-models should ideally be used as structs, meaning to say immutable datastructures. I am using classes which implement the IRequest/IResponse interface (more on this later). I'm breaking the _letter_ of the talk while still trying to follow it's 'spirit'.

For all intents and purposes however, these messages are plain data structures without any behaviour. They should map directly to the in- and ouput as specified by the use case. 

##entities 
The entities are where the shared business logic lives. They...
- Are plain old objects (POCO)
- _Encapsulate business logic_
- do not use or know about any libraries 
- do not use or know about persistence or 'databases'

Notice the emphasis on business logic encapsulation. This means that the domain entities are objects that have methods and model interesting behaviour. They should not just be datastructures.

The focus of this article is to describe technical implementation details of the clean architecture. For that reason I will not discuss the details of domain here.

If you want to learn more about domain modeling, I recommend the book [Implementing Domain-Driven Design](https://vaughnvernon.co/?page_id=168) by Vaugn Vernon. 

For now, mine is absurdly simple and looks like this:
[snippet goes here] 

##gateways 
In the clean architecture Gateways are modeled as interface adapters. 
This means that they are in between the application and the mechanism that is used for data persistance.

In practice, this means we can use a design pattern that might seem familiar: Good old 'Repository pattern'.

    public interface IRepository<T>
    {
        T Save(T t);
        T Get(long id);
        void Update(T t);
        void Delete(long id);
        T Get(string naam);
    }

[code snippet goes here]


##web 
##db
##putting it all together
# Useful frameworks that make life easy
- todo

# When to use this approach
todo

# Feedback
todo

##presenters 
todo