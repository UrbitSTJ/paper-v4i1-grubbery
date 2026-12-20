# Grubbery: A Living Namespace

## Introduction

Grubbery is a novel file system and application model that runs natively as a
Gall agent on Urbit and serves as an effective computing substrate for the
development and gradual evolution of useful personal computing applications by
both humans and thinking machines.

Instead of diving straight into the technical details of this system, I will
attempt to explain what drove and motivated its emergence, introducing the
technical details piecemeal as they become relevant.

The primary motivation is not directly related to any ideas about computation
but is a simple and general motivation at the center of my own life:
self-mastery. The reconciliation of my own inner drives and wills and their
efficient discharge in the world. The ability to determine the course of my own
life independently of others. Sovereignty over myself, over my body and my
inner world. 

This motivation invites the development of a special capacity, amenable to
technological augmentation: the ability to organize and navigate the contents
of my own mind so as to enable an ease of thought which is delightful on its
own, but also fruitful and which serves me in my pursuits and ambitions. The
purpose of personal computing is the technological augmentation of this special
capacity.

Relating to others, networking and sound communication with those who are not
me, is also a fundamental concern. Central to that concern is that such an
interface to the animate not-me constitutes an external semi-permeable boundary
which remains as separate as possible from the internal world. That said, my
focus will be primarily on the structure of that internal world, leaving the
soundness of external communication as a problem to be solved elsewhere.

## Prelude

Before elaborating on how personal computing can best be structured to support
the ambition of effortless navigation of one's own mind I'd like to make a few
observations that will provide context for the discussion.

### The character of man's mind

Grubbery is informed by the ecological view of man and his mind. This view says
that man's experience and perception is organized to support his adaptation as
an organism in the physical environment which he inhabits. The world arrays
itself around him in his subjective experience to highlight the aims that he
has within that environment and to support the actions he takes in pursuit of
those aims. He moves through the world with a sense that there is an up and a
down and a horizon and that these are structural invariants of his world around
which he can orient himself. He looks around at the world and perceives his
relation to it. He sees where he is and what is around him and intuitively
gains a sense of his relative position and of its advantages and disadvantages.
When his vision narrows and he inspects the surfaces of his environment, he
sees things which can be touched and reconfigured by his own hands. The world
is partitioned into objects that fit his hand, that can be picked up, turned
over, broken apart, and carried or thrown. He is therefore a creature with a
tendency to organize the world spatially, but with peculiarities which
originate from his particular manner of interfacing with and acting in his
environment. The transformation of the physical geometry of his world over time
is among his deepest concerns and among his most fundamental means of
perceiving and understanding.

I don't claim that this view accounts for all modes of understanding or offers
some perfect distillation of the underlying structure of the universe. All I
claim is that it comes easily to me and apparently to others and that it is a
sufficient platform to support the representation of complex dynamic structures
and their evolution, transformation and manipulation.

### Computers among other technologies

Computers are not the first piece of technology employed in the enhancement of
our ability to navigate and structure our own minds. Language and writing serve
as precedents and should in many cases still be preferred. It is easy to write
software that makes your life more complicated than it was before and comes
with more unanticipated overhead than it is worth. Writing, markings on paper
or embedded in the surfaces of your physical environment, has many advantages
but it has shortcomings also. Writing and computing things by hand is slow and
prone to error as human attention and focus lapse and perception is distracted
by optimizations for more complex and contextually richer tasks. Beyond that,
once written on the page, reconfiguring a structure that is clear from the
writing and yet suboptimal in its current form is not possible without
rewriting it entirely from scratch. Imagine sorting and filtering a list by
hand, for example. Tracking references to disparately stored pieces of
information involves a tremendous amount of tedious paper shuffling.
Computers have these advantages over writing. They offer speed and correctness,
and also flexibility and nimbleness. A process should be offloaded to a
computer precisely when it is capable of taking advantage of these properties.

## The ideal of personal computing

The ideal of a personal computer is a kind of living and inhabited virtual
place that you can effortlessly teleport to and be in communication with. It is
a "mind palace" whose rooms and hallways can be easily reconfigured and which
is accessible and navigable from wherever you find yourself physically. It is a
structured space that can be navigated, often by memory, by tracing breadcrumbs
of context-triggered association and which orients you and provides context for
your various aims. It is something more than a palace though, since it is
agnostic to its surroundings and allows you to move and to navigate in an
environment far larger than you can comprehend. The ideal of personal computing
is a vessel or a spaceship; quick and nimble yet stable and predictable,
easy to maneuver but properly outfitted for long journeys.

Beyond giving you a navigable structure for the contents of your mind, a
personal computer needs to be something alive and animate. It needs to
perceive, think and act on your behalf, but in a manner which is inspectable
and legible to you should you choose to explore the gears and wires and
plumbing of your own ship.

At the highest level, the subjective experience of a palace or ship is
structured as a network of rooms, a flat graph of connected action and
behavior-oriented contexts where distinctness affords focus and connectedness
affords navigability along chains of association. There are two relevant
perspectives on spatial organization: the level of the body and the level of
the hand -- the environment as understood as you move through it and the
structure of an object that you can manipulate. The room as a whole and the
ordered contents of a shelf or a tabletop.

## Structuring space

### Why structure space

As an aid to the execution of your daily objectives a personal computer needs
to be able to accumulate and store large troves of information which you
collect as you move through the world and which you may employ your computer to
collect on your behalf. Because of the scale of the data you collect over the
course of your daily engagement with your environment and because of its
heterogeneity, you need a general solution to the storage of this data that
allows you to know and to name the place where each piece of information lives
unambiguously.

### Nested partitions

One way to do this is to allocate a single total space for all of these data,
to make a clean partition over this space and to sort your information into
each partition according to some criteria. While some information might
reasonably be located in any of several partitions, it can only live at one
point in space, although it can be referenced from many others. As the number
of partitions grows beyond your ability to manage them, you can zoom in on a
single partition and treat that as its own total space, partitioning it in the
same way. Each coherent datum can always be considered to occupy its own
partition.

### Naming the parts

With each partition it benefits us to engage our web of associative and
intuitive knowledge mediated by language to name the partitions as it will be
easier for us to grab them and to handle them by name than by some amorphous
and meaningless coordinate for geometric position. A good name creates a kind
of field by semantic association and implication. The referenced object appears
in that field in the mind's eye. A name both conjures up the referenced object
and generates a field which structures what to expect in the referenced object.
A good name creates a field which reinforces and makes legible what the
underlying object is; a bad one confuses and conflicts with it.

### A filesystem as a substrate

It is worth pausing to appreciate that what we have effectively devised here is
a standard file system and directory structure. The leaf partitions are files
and the containing partitions are directories.

This structure is less mentally inhabitable by you, but it is extremely legible
to and manipulable by you. Because understanding the world you live in amounts
to breaking it apart so that each piece can be inspected and turned over in
your hands, the habitable layer of your ship can be built out of the same
matrix which is built to store such hand-operated objects as you collect.

We have now defined a total recursive partition of space representing all
information that is presently material to us. We have a situation where every
corner of our world is written on and engraved and has some local structure.
The next step is for every corner of our world to come alive, to become
animate, to start *doing* things. 

## Life in the namespace

Grubbery is not recursively animate, but animate only in its smallest parts.
The leaf partitions as well-defined bundles of information can act. The
partitions which contain them are groupings which have implications for
relation and for governance, but only the smallest units in Grubbery can act.
All other global action is emergent.

In other words, direct action is local to files. Files are things which act.
Files are actors. Because every file is an actor, we call files by the special
name grubs. They are small, simple, living organisms of a low order.

### Grubs: files and processes

A grub is what lives at the leaf of the namespace tree; at its most granular
partition. It is both a file and a process. It is a small machine which manages
some state and can do things. Everything it does is in response to a message --
including a null message it receives at start time. When it receives a message,
a grub computes a synchronous function of the input message and its own state
which can transform its state and emit effects, usually resulting in
transformations of other parts of the namespace, in more messages and more
action.

### Sending messages

All messages a grub sends are directed to other parts of the namespace. When a
grub wants to request the current time, request entropy, make an HTTP request,
serve an HTTP response, talk to another ship, and interact with any other
service the Grubbery kernel provides, it sends messages to the reserved part of
the namespace under /sys. The entire world is conceived by a grub to exist in
and be accessible from within the namespace.

### Darts: outgoing messages

A grub can send three kinds of messages: a make, a peek, and a poke. These are
otherwise known as darts. A make message can create or delete a file or
directory at a point in the namespace. A peek can read a file or directory at
a point in the namespace. A poke can send a message to be handled directly by
another grub.

### The dart walk 

Every message a grub sends carries with it a destination. A message from a
source to a destination is considered to get to its destination by walking up
the tree from its source to the nearest shared ancestor and then back down to
its destination. As it walks up, a message is considered to pass through the
boundary defined by the directory which is considered a container of the
source. If the destination is an ancestor, the message is considered to pass
through that ancestor directory's boundary before reaching it. If the
destination is a grub or a directory which is not an ancestor, the message
passes through every boundary leading to the nearest shared ancestor and begins
its descent before passing through that ancestor's boundary.

### Weirs: filtering outgoing messages

Each boundary can apply a filter to messages travelling upward through them.
Directories can thereby act as sandboxes. They specify which message
destinations are allowed by specifying a set of allowed prefixes for each kind
of dart: make, peek and poke. These filters are called weirs. Messages
travelling downward cannot be filtered.

## Grubs as asynchronous processes

- grubs as processes; monads and message queues

- versioning and subscriptions

More Topics:

- the nexus as the locus of governance

- atomicity at the grub level and the nexus level (the +on-load)

- grubs and their types; marks

- code and where it lives

  [The purpose of code is the specification of a legible mechanical process of
  information transformation made sufficiently performant for practical
  applications.]

- the conventional structure of the namespace /apps /code /docs /sys

- the kernel vs the shell

