# Ligo - Wiki

In this wiki I keep track of all the problems I encountered and what I did to solve them. 


### MongoDB Many-to-Many & Lazy loading
One of the critea for this assignment is to avoid Lazy Loading (N + 1). I am pretty much new to MongoDB and I'm aware that joins aren't available in MongoDB. To retrieve all referenced data with sothe Sails/Waterline query language you can use .populate(). I'm still not sure what happens and I can't really find it but looking at the results from the blueprint API I'm almost sure populate is a form of lazy loading I'll have to ask but I shouldn't break my head over it right now.

This question hints that .populate() uses a lazy loading technique.
https://stackoverflow.com/questions/31490663/effectively-using-association-population-in-sailsjs

This more recent talk shows that using .populate() is fine and avoids the (N + 1) problem
https://www.youtube.com/watch?v=F7DibDrqrjw&feature=youtu.be&t=8m57s
(The talk is not too optimistic about the waterline ORM though) 

"The most common performance bottleneck in production Sails applications is the database. Over the lifetime of an application with a growing user base, it becomes increasingly important to set up good indexes on your tables/collections, and to use queries which return paginated results. Eventually as your production database grows to contain tens of millions of records, you will start to locate and optimize slow queries by hand (either by calling .query() or .native(), or by using the underlying database driver from NPM)."
- the sails docs (http://sailsjs.com/documentation/concepts/deployment/faq)