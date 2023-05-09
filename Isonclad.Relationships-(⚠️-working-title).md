**Idea:** Create a library to manage relationships between objects. If a relationship is referenced by both sides (e.g. parent references children and child references parent), the naive approach is to manage them manually - e.g. I add a reference to the parent *and* I add a reference to the child. These two operations are coupled together, yet can (by accident) be performed separately from each other. This is prone to errors and inconsistent state.

The simplest way of preventing inconsistent state is to have only a single source of truth. To grant both sides access, the SSOT is external to both types: a relationship registry (kinda like a relation table in a database).

### Brainstorming

using a relationship manager under the hood;

* ✔️  usage needs to be easy (as easy as using lists)
* ✔️  usage needs to be safe
* ✔️  usage needs to be performant (enough)

types of relationships:

* 1-1 (directed, undirected)
* many-many (directed, undirected)
* 1-many (always directed)
* *undirected requires same type on both sides*

actions to perform:
* get relationship(s)
* has relationship?
* add relationship
* remove relationship
* remove all of entity

other qualities:
* relationship needs to be easily accessible from both types
* 


### Notes:
* could I use a simplified version of my graph library? probably not...
* 🤯 interface of a manager should be exactly one Get and one Set method, since this is what it will be used for: Properties