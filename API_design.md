
Security considerations.
========================

An API is in its essence visible from anywhere and everywhere. Naturally we would not allow that.
I am thinking of two-way TLS, given that there's already a provision for OpenVPN certificates at
place. This is to be tried out.

In the future, we should provide a way for client to authorize itself to operate on each
particular instance or a project.

Abstract.
=========

We are to provide a kind of a category that would an entity wishful to learn the specifics of the
machineer installation at hand, with all its particulars. We do that by addressing the registry
and imagine a tree-like construction therein, in which the root may be the list of projects,
boughs and twigs projects and instances associated with them, and leaves the information on each
partucular instance's schema, opt et cetera.

There's also information on schemata, what methods are available in a particular schema and how
they should be called, including a listing of all available opt.

We also provide an interface to pull schema methods.

Data exchange format.
=====================

The data is exchanged between machineer API server and a client via an HTTP(s) connection. The
data comes POST'ed from the client in JSON form and the server returns JSON string as well. The
data interchanged this way should never contain more information than is present in the registry,
that is, no arbitrary information could be present. The API is merely a speaker for the registry.

Paths.
======

All paths are nested under /api. No other part of Machineer will ever be found there, the branch
is dedicated. 

We provide the following paths:

System information:
-------------------

* /api/info/version

> A meaningful information about the machineer installation.

* /api/info/echo

> An echo of whatever JSON was delivered in the POST, parsed on the server and JSON packed back.

* /api/info/schemata

> A list of available schemata names.

* /api/info/schemata/\<*schema*\>

> Schema methods.

* /api/info/schemata/\<*schema*\>/\<*method*\>

> A method's description, in particular: 
> > * opt for the method itself.
> > * opt for every resource it would peruse, with default values specified where present, or a
> >   "derivable" mark set when the opt is derived by the method dynamically from id.project string.
> > * A documentation string.

Read-only registry queries:
---------------------------

* /api/registry/projects

> A list of available projects.

* /api/registry/projects/\<*project*\>

> A list of instances in a particular project.

* /api/registry/projects/\<*project*\>/new

> An example unique blueprint for a given project, all required values filled.

* /api/registry/projects/\<*project*\>/instance/\<*instance*\>

> List of available registry entries for the instance.

* /api/registry/projects/\<*project*\>/instance/\<*instance*\>/opt

> Initial configuration for a particular instance.

* /api/registry/projects/\<*project*\>/instance/\<*instance*\>/status

> Complete status for a particular instance.

* /api/registry/projects/\<*project*\>/instance/\<*instance*\>/brief

> Last known status for a particular instance.

* /api/registry/projects/\<*project*\>/instance\<*instance*\>/state

> The state of an instance: either non-existent, locked or something else.

Method calls:
-------------

* /api/call/\<*schema*\>/\<*method*\>

> If a method is called for an instance of another schema, it should fail right out. It is
> up to schema method wrapper to check that.
