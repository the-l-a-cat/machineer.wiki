
Abstract.
=========

There are following kinds of entities in Machineer:

* Instances.

> The abstract entities that may be created by Machineer in arbitrarily vast quantities at the
> operator's whim. You may think of it as mass production. An instance is constructed according to
> a *schema* and identified by id.project literal.
> > An instance has a *state* of either being:
> > * Non-existent. That is deduced when no record for the particular id.project could be found in
> >   the registry.
> > * Active. That's when the record says so. There may be various particular wordings for that.
> > * Locked. That's set in the record when the instance is being acted upon by a *schema method*.

* Projects.

> These are simply administrative groups or namespaces for instances.

* Registry.

> The registry is currently a Redis-based system that caches all information there is ever to know
> about anything in a machineer installation, and also serves as an authoritative source on what
> the state should be, say, what instances are to exist at the moment.

* Schemata.

> A schema is a pack of "blueprints" that describes an instance in terms of a composition of
> *resources*. It explains exactly how one creates and manipulates instances of a particular type.
> You may think of schema as an essence of the type of an instance. On the more concrete side, a
> schema is a *collection of methods*.

* Schema methods.

> A method is analogous to an assembly line that either creates a new unit or manipulates an
> existing one. First, it defines the *resources* it would need, then calls *their methods*,
> sequentially. 
> > There are some limitations imposed on methods.
> > * A method may not run code immediately affecting state. There's resources for that.
> > * A method is allowed to use the status of the previous resource in calling the methods of the
> >   next one. This is the only legitimate method of making dependencies between resources.
> > * A schema method is responsible for providing resource methods with Salt LocalClient and
> >   Redis *registry* connection.
> > * Schema method should lock the instance it operates on, and unlock when done, no matter
> >   successfully or not.
> > * If a schema method is called for an instance that is found to be of another schema, it
> >   should immediately error without touching anything.

* Schema opt.

> Schema could be invoked with arbitrary keyword parameters. In particular these surely are
> id.project of the instance in subject, but there may be anything else therein.

* Resources.

> A resource describes a specific separate technical element. It is again a collection of methods,
> much like a schema, but contains very specific instructions, generalizing the particular
> commands needed to perform a low-level operation to an easier and more general interface, so
> that a schema needs not think of these details at all. A resource needs to have numerous
> settings (called *opt* in code) specified before it could be accessible and manipulable, in
> particular these would be:
> > * An identifier, or a name.
> > * A hostname which the resource may be found on.
> There's also a few limitations bounding what's allowed to a resource.
> > * A resource should have a status method that immediately determines the state of the
> >   resource. No resource may have a method that, having run successfully, changes not the
> >   status.
> > * A resource should reside on a single host completely. No knowledge of other hosts should be
> >   assumed.

* Resource opt.

> A resource inherently has a lot of low-level controls. All of these should be either defaulted
> or implicitly derived from id.project passed down. So, the only options required are the id and
> the project of an instance.

* Resource methods.

> A resource method contains code that may be run immediately on a given host. The code should be
> surrounded by various decoration that includes, in particular:
> > * State checks that should make sure something in fact changed after the application of the
> >   method.
> > * Log wrapper that at least explains what functions were run and what arguments passed, and if
> >   the method succeeded.
> > * A return wrapper that makes sure the method returns the renewed status. The status also gets
> >   automagically recorded in the *registry*.
> > * In reward for being conformant with the bounds a method gets a Salt LocalClient.

