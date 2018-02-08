Manatee.Trello is a .Net wrapper for [Trello’s RESTful API](https://developers.trello.com/advanced-reference) written C#.  The goal of this library is to expose the functionality of Trello as an intuitive, fully object-oriented design which implements a _Lazy Initialization_ design pattern; that is, no object is loaded until its details have been requested.

Every object possesses the properties one would expect to find by simply using the [Trello web UI](http://trello.com).  For example, a Board has a collection of Lists, each of which has a collection of Cards.  A Card also references back to the List and Board in which it is contained.  All objects are also cached so that memory is not wasted on multiple references to a single object.

Furthermore, each object is self-updating with a globally configurable expiration, which defaults to 60 seconds.  To minimize calls to the RESTful API, each object only pulls updates if it has expired, and then only when it is accessed.  For example, if a Member object is created, and its Boards collection is never accessed, no details for those boards are ever downloaded.  Also, writes to object properties are collected until no changes have been made for a configurable idle time, which defaults to 100ms, and then the changes are published in a single call.

Finally, all collections returned by the API update automatically and are fully LINQ-compatible, enabling some of the API functionality not directly exposed by the wrapper.

# How it all started

When I started this project, I was a software support developer, which meant that when other people’s code did something it wasn't supposed to, I was on the team that determined where the bug was and fixed it.  As such we had a plethora of systems dedicated to managing our list of found problems.

The business users (my bosses) wanted a simple report to show the statuses of all of the problems we were working on as well as what was in our backlog and what we were planning on tackling next.  Enter Trello.  Following the example of Trello's own [Dev Board](https://trello.com/dev), I created an organization for the company and a board for my team so that my internal customers could simply load up our board and see the information in an easy-to-read manner.

After about a month of manually updating cards in both our problem management systems and on Trello, I decided it was time to investigate options for pulling data from our systems and uploading automatically to our board.  I found that while Trello exposed a rich API to manipulate the site programmatically, the existing .Net wrappers were insufficient for my need.  The existing wrappers only exposed a service-based architecture, which didn’t seem very object-oriented, and it was very obvious that they were mere wrappers around function calls provided by Trello’s development team.  I wanted objects with properties which I could manipulate, and I didn’t want to see any hint of the RESTful API.

Thus, Manatee.Trello was conceived.

Since its conception, I have moved on to a full-time development position, learning about design patterns, practices and architecture.  I have endeavored to apply that knowledge and experience to this library.
