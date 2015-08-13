**PAGE STATUS**: this page is still under construction.  Entire sections are not finished and I make no promises to have completed my sentences so far.  Get in touch if you need help.

# MVC (Model, View, Controller)

### This guide

When apps get complex, you want to be able to focus on one thing at a time. You want to know that changing the button size won't break the database, and visa-versa.  MVC is one common pattern used in websites and apps to make sure you have "separation of concerns".

**But wait, I already know all about MVC** ... Great! Probably just skim over this guide and look at the code samples to get a hint at how ufront- flavoured MVC works.

**Hold on, I don't even know what MVC is** ... No problem, but if you're going top be developing apps it's probably worth spending time understanding these concepts, and maybe this guide can help.

**What we'll cover** ... The basic concepts of Model, View, and Controller. What these look like in ufront, where "Api" fits in, and what it looks like when it all fits together in a sample app.

**So... Sample app hey?** Sure, why not. I might even include some source code. We'll stick with something simple rather than something clever.... so that the concepts are easy to understand. Let's start with a blog. Not terribly original but at least you'll get the idea.

## Why bother with MVC anyway?

Sold already? Feel free to skip this paragraph. Otherwise, let's talk.

Most websites and apps have a tendency to get complex.  In an effort to keep things easy for the user, our code has to become increasingly involved. And the cloud environment most sites and apps live in has two key realities: updates happen all the time, and you're taking care of users data. Exciting, and scary.

This means you have the chance to make regular incremental improvements, and also the chance to screw things up. So you need to be careful.  People smarter than me have come up with patterns of designing software where you minimise the chance of breaking things, and one of those patterns is the Model, View, Controller pattern. I'll talk about what each means in a minute, but for now, let's just point out a few advantages:

1. by keeping the logic, the data and the view separate, changing one is less likely to have unforseen consequences on the others. You can focus on whatever you're working on and not stress about the other parts.
2. If you or someone in your team is only qualified to work on say, the display & styling, they can just touch the "View", not the other sections.
3. Writing your code this way makes it easier to create automatic tests (unit testing) so that you'll be notified if (or more realistically, when) you accidentally break something.

Now, MVC isn't the only thing out there, and other design patterns have their own advantages. But MVC has proved itself for many types of projects, and is used in Rails, Django, MVC.net and many other web frameworks.  Even if you don't end up learning ufront, it will be worth it to you to learn the MVC concepts - because at some point in your web development career, you're going to end up using it.

## Model

A model describes the shape of your data, and how to access it.  I'm not sure how they got the word "model" for this. I guess car companies have different models where a car of one model is guaranteed to be structurally the same as another car from the same model. But then again I hate car analogies, because I always take them too far  *(so ufront is like a Toyota, but with 15 doors and no windscreen...).*

Back to MVC and models.  Most of the time, your model is connected to a database table. Theoretically it could also wrap a flat file, a git repo, an API service or any number of things. But most of the time when you're talking about a model, you're talking about something that saves and reads from a database table.  In ufront, this is done by extending `ufront.db.Object`:

    import sys.db.Types;
    import ufront.easyauth.User;
    class Post extends ufront.db.Object
    {
        var title:SString<255>;
        var post:SText;
        var date:SDateTime;
        var public:SBool;
        var author:BelongsTo<User>;
        var comments:HasMany<Comment>;
        var tags:ManyToMany<Post,Tag>;
    }

Okay, so what are we doing here? Let's break it down:

1.   We are defining a model called `Post` which describes our blog posts.
2. It extends `ufront.db.Object` so it will have insert(), update(), save(), validate() and some other helpful functions. A bunch of macros will also run, adding pieces of functionality, including the `manager` static variable so you can fetch records / objects from the database.
3. The first four variables are details of the post. Their types come from sys.db.Types, and translate to regular Haxe variables (String, String, Date and Bool respectively).
4. On top of the variables you define, ufront.db.Object also defines id (a unique integer id), created and modified. These values are automatically updated when you save.
5. The last 3 variables define how this object relates to other models. A macro will come through and add an authorID field, a getter property that fetches all the comments that belong to this post, as well as a join table for Post and Tag.

After this, we'll also need a Tag model:

Before we can use our models, we need to add them as tables on our database. You can do this through the ufadmin area of your app. (LINK)

To use this model in your code is now super easy:

    var post = new Post();
    post.title = "My first post";
    post.post = "Is this the world's shortest post?"
    post.date = Date.now();
    post.public = true;
    post.save();
    trace (post.id);

And then for retrieving objects:

    Post.manager.get( 34 );
    Post.manager.all();

More link

## Controller

Description
Ufront basics
Sample code
More link

## View

Description.
Ufront - pluggable
Razor? Hxtemplate? Detox?
Sample code.
More link.

## API

Description / why
How it works
Sample code
Where it fits in MVC
More Link

## Conclusions
Thoughts
Read more
Full sample code link
