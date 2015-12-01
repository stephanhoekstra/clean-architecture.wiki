# Discovering the clean architecture
A few years ago I stumbled upon on inspiring talk by Robert Martin about seperation of concerns. It hit home with me because it addressed a nagging feeling that I've had for a long time working as a web developer. 

As a web developer and aspiring software engineer I have always had this intuition that I was doing something fundamentally wrong. As a junior I was getting stuff done but always ended up painting myself into a corner. 
I knew I was missing something. But I could not put my finger on it. Where to start?   

In his talk Uncle Bob clearly outlined an alternative: building applications (for the web) within a 'clean architecture'.

This post is about how I've tried to put some of his ideas into practice.

## Once upon a time

> Project manager: "the client wants this online shop where you can order products." 

> Me: "Hmm, ok but we have to save the orders somewhere. I guess we need a database with columns. And I will create a webpage to show them".

> Project manager: "Oh, and if the product is not available, you should not be able to order it, obviously."

> Me: "Right, you could have told me earlier. Ok, I'll add a column to the database and filter on that."

Three months later: 
> Project Manager: "Why do we have so many bugs? Why does the page load so slowly? Why does it take you so long to make changes to the system?"

I had some hunches... I recognised that the database had become the bottleneck. that presentation logic was mixed up with business logic and data access. That testing was so painful that we never really properly tested anything. 
But I could never articulate a solution.

##Another way

`https://www.youtube.com/watch?v=0oGpWmS0aYQ`

In this talk Uncle Bob describes a different approach, a clean architecture in which the behaviour of the application is central, and decoupled from and "the web" and "the database". Those things still play a role, but they do not drive the design. They do not bleed into the business logic.  
  
This spoke directly to the concerns I had before and it even offered a solution. But there was a problem! Uncle Bob _didn't show me any source code_. 
I didn't grasp the ideas well enough to implement them without an example.

So I dug in and read his books and studied video courses, and learned a lot in the process.
But I was still struggling trying to apply these principles in real world projects. 

After a while I figured out an approach that adheres to some of these principles and also works really well for me in practice. 

In this blogpost I will clarify some of the implementation details - I hope to explain how these work _for me_ and maybe share some code examples that I wish my younger self would have had access to years ago. 
  
#Clean architecture in a nutshell

If you are completely unfamiliar with the 'clean architecture', do not expect me to explain it in detail here.
Instead start by watching the video above and reading [the original blog post](https://blog.8thlight.com/uncle-bob/2012/08/13/the-clean-architecture.html) by Uncle Bob.

This article is not an attempt to explain the clean architecture, instead I will follow his architectural advice  and prop it up with examples of my real world implementations.
 
I will just summarise some key elements of the architecture here to get you start, and then I will focus on the implementation.


## The Dependency Rule
![Clean Architecture diagram](https://raw.githubusercontent.com/stephanhoekstra/clean-architecture/master/Content/Clean-Architecture.png)

One of the goals of the clean architecture is to give center stage to the business logic of the application / enterprise.
This is visualised above where the domain and use cases are positioned in the center of the 'onion'. 

Uncle Bob:
> The concentric circles represent different areas of software. In general, the further in you go, the higher level the software becomes. The outer circles are mechanisms. The inner circles are policies.

Notice that the dependencies in this diagram always point **inwards** when crossing architectural boundaries. This ensures that your business rules are independent of your choices in framework. The more general 'policies' and business rules do not depend on the more concrete implementations and frameworks.

This has has some benefits:
- separation of concerns
- business rules _just describe_ how your business domain actually works, nothing else
- easy to change data storage, or web framework architecture, without having to change the business rule code
- set up to allow unit testability and safe refactoring of business rules as you learn more about your domain.

The 'inwards dependency' rule is not limited to the business rules, but applies everywhere. However, for me, isolation of the business rules is one of the most valuable things this design has to offer.

## Peeling the onion - let's start with Use Cases
Let's have a look at an implementation and see some code. 
We'll start with 'use cases' because this is a natural place to start. Usually we begin a project with a purpose. The software should slve some real world problem that the user has.

What should the software do and how does the user interact with it? 

At Funda we use scrum and, within scrum, user stories which try to capture the intention of the end-user and the business value of the functionality that we're going to build. This can be expressed in a formal use-case. For Example: 

> Use case: Contact real estate agent
> 
> Data:
> - Customer email address (required, must be valid)
> - Customer phone number (required)
> - House Address
> 
> Primary Course
> - The customer issues a "Contact Real Estate Agent" command with above data
> - System validates all data
> - System saves the contact information for reporting purposes 
> - System sends an email with customer data to real estate agent 
>
> Exception Course: Validation Error
> - System delivers the error to customer

We do not necessarilly write down the use cases in such a formal way, but I have included the formal usecase because it is useful to illustrate some aspects of the architecture. 

Notice that this use case just describes what is needed in the interaction between the user and the system.
It does not specify any details about how the contact information is saved (to a data store?), or even that the functionality is exposed through form on the funda website.

This use case might apply to console application, or a phone-in call centre. You couldn't tell just by looking at the formal use-case. (The business rules are agnostic of the delivery mechanism.) 

In the clean architecture, the 'primary case' of a Use Case like this one maps nicely onto an Interactor Object. Interactor objects are objects which model the interactions of the user with the system (the use case) in terms of manipulating the domain entities.

`public class ContactAgentInteractor
    {
        private readonly IRepository<HouseViewing> _repository = new InMemoryHouseViewingRepository();
        private readonly EmailService _emailService = new EmailService();

        public ContactAgentResponseMessage Handle(ContactAgentRequestMessage requestMessage)
        {
            if (Validate(requestMessage) == false)
                return new ContactAgentResponseMessage
                {
                    Status = ResponseStatus.ValidationFailed
                };

            var viewing = new HouseViewing
            {
                CustomerEmailAddress = requestMessage.CustomerEmailAddress,
                CustomerPhoneNumber = requestMessage.CustomerPhoneNumber,
                DateTime = null //determined later
            };

            _repository.Save(viewing);//specify that the entity should be saved, but we don't care how.

            _emailService.SendEmail(viewing);

            return new ContactAgentResponseMessage();
        }

        private bool Validate(ContactAgentRequestMessage requestMessage)
        {
            //validation logic
        }
    }

    public class ContactAgentRequestMessage
    {
        public string CustomerEmailAddress { get; set; }
        public int CustomerPhoneNumber { get; set; }
        public string HouseAddress { get; set; } //the house in which the customer is potentially interested
    }

    public class ContactAgentResponseMessage
    {
        public ResponseStatus Status { get; set; }

    }`
 
The interactor accepts a plain request message, and returns a plain message object. 
This is how we de-couple the business rules from the Interface adapters (usually MVC controllers in my case, because I work at Funda where we make build applications for the web, and we use Asp.Net MVC).   

#Entities
Uncle Bob: 
> Entities encapsulate Enterprise wide business rules. An entity can be an object with methods, or it can be a set of data structures and functions. It doesn’t matter so long as the entities could be used by many different applications in the enterprise.

> If you don’t have an enterprise, and are just writing a single application, then these entities are the business objects of the application. They encapsulate the most general and high-level rules. They are the least likely to change when something external changes. For example, you would not expect these objects to be affected by a change to page navigation, or security. No operational change to any particular application should affect the entity layer.

There is a lot that can be said about how to model a business domain that I will not go into here, but the low level implementation is pretty straightforward: I use 'plain old c# objects' that model how the most general objects and policies in the application. 

Examples in Funda might be:
- House
- User (consumer or realtor)
- Advertising campaign
- Invoicing policies 
- etcetera...
  
These are at the center of the architecture and have no outbond dependencies (on frameworks, databases or the web.)  

#Done!
![Nala Cat looks confused!?](https://github.com/stephanhoekstra/clean-architecture/blob/master/Content/8453164.png?raw=true)
Yes, really. Kinda...

With these parts: 
* The interactor classes, 
* request-response messages, and 
* the 'business domain' objects

You have everything you need to model the problems that are unique (and interesting) to your project. 

Below I will go into how to tie these parts together in a web application, and of course that has it's place in a real world scenario.

But the key insight for me was that with these parts you already have every tool you need to model your project or company's unique and interesting business rules and problems. And you can add all of the other stuff later. The website and the ORM, the database queries. All of these things have their place, but that place should not at the center of your design.

Still, let's have a look at them.

#Interface Adapters



At Funda, I mostly work on complex (web) applications using the Microsoft .Net stack. 
I use the following structure in most of the projects that I work on.

- Frameworks and Drivers: Asp.Net Framework, SQL Server, Ado.Net, etcetera.
- Interface Adapters: MVC Controllers, Gateways (Repository pattern)
- Business Rules: Messages, Validators, Use cases, Entities

Uncle Bob: 
> The software in this layer is a set of adapters that convert data from the format most convenient for the use cases and entities, to the format most convenient for some external agency such as the Database or the Web. It is this layer, for example, that will wholly contain the MVC architecture of a GUI. The Presenters, Views, and Controllers all belong in here. The models are likely just data structures that are passed from the controllers to the use cases, and then back from the use cases to the presenters and views.

Indeed this is where most of the web application 'stuff' is found. 

Let's have a look at a common example in a .Net MVC application:

1. A user, in this case a potential buyer wants to contact the real estate agent.
2. They go to the site and submit a form on the website
3. The form-data is converted into a message, then validated,
4. the message is processed by the system 
5. and the user receives a confirmation (in the shape of a Html page with Http status 200 OK)

When the user submits the form, it is posted to the server and then converted by a MVC modelbinder into an MVC viewmodel.
This all happens in the 'Interface Adapter'.

Now we must cross the boundary into the inner layers of the application where the business logic happens. 


Uncle Bob: 
> Typically the data that crosses the boundaries is simple data structures. You can use basic structs or simple Data Transfer objects if you like. Or the data can simply be arguments in function calls. Or you can pack it into a hashmap, or construct it into an object. The important thing is that isolated, simple, data structures are passed across the boundaries. We don’t want to cheat and pass Entities or Database rows. We don’t want the data structures to have any kind of dependency that violates The Dependency Rule.

> [...] when we pass data across a boundary, it is always in the form that is most convenient for the inner circle.

This is an essential insight. Repeat:
"When we pass data across a boundary, it is always in the form that is most convenient for the inner circle"

It is very tempting to just pass the MVC viewmodel into the interactor object, but we must resist this temptation. It would introduce an outward dependency and tight coupling. In time, it will acummulate more tight coupling and 'web stuff' and the inner parts of the system will become fragile and difficult to refactor.  

Instead, the inner circle should dictate the shape of the input. 

[TRequest code snippet]

The data is passed into the innner circle in the form of a request message which is defined by the innner circle (dependency pointing inwards). Similarly the result of the interaction is returned in the form of a response message, also defined by the inner circle.

Both are passed in or out through the IRequestHandler<TRequest,TResponse> interface, which serves as the boundary between the application and delivery mechanism ('the web') that Uncle Bob mentions in his talk.


Notice how this RequestMessage matches the use case we saw before. It's a clean object which knows nothing about the MVC framework and describes the use case.
  
We map the view model to a RequestMessage to keep the details of how the system is _delivered_ (viewmodel) from the way it works (use case / Request message).  

_Note of warning_
In many cases, the viewmodel is identical (1:1 in structure) to that of the request-model.
In this case I usually use the _RequestMessage as the viewmodel_.
This does not defy the 'Dependency rule' because it is a dependency which points inwards. However, this is risky business. If you get into this habit, you might start neglecting the careful examination of your use cases and start treating the viewmodel as the domain model. I recommend explicitly mapping for this reason.  


Finally, the interactor does it's stuff. After evaluating some business logic, maybe it saves the data somewhere (invokes a persistence gateway in the outer layer) or sends an email to the real estate agent (invokes an email service in the outer layer). 


Uncle Bob: 
> Similarly, data is converted, in this layer, from the form most convenient for entities and use cases, into the form most convenient for whatever persistence framework is being used. i.e. The Database. 
> Also in this layer is any other adapter necessary to convert data from some external form, such as an external service, to the internal form used by the use cases and entities.

The interactor returns a TResponse message to the controller and the use case has been completed.The controller might still do whatever it needs to do to present a confirmation message to the user. But the interactor does not care about this because it's work is done. 
 

## Frameworks and Drivers.
Uncle Bob: 
> The outermost layer is generally composed of frameworks and tools such as the Database, the Web Framework, etc. Generally you don’t write much code in this layer other than glue code that communicates to the next circle inwards.

That's right and there is not much to be said about it here. Let the view-engines parse html and let the ADO drivers do their SQL stuff. But keep it away from the inner business logic circles. 


#The Whole Enchilada

#Conclusion
The 'inwards dependency rule' is a way to keep your business rule unaffected by externalities like web frameworks and databases.
This keeps the business rules clean, easily changable and easily testable. 

You can find a full code example here:
[code snippet]





