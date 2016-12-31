# Why XML?

I've been asked a couple of times why it is using XML for the configuration. Well, the only
reason is that I have to be compatible with an existing system. Given a choice, I wouldn't have chosen
XML myself, though mainly for aesthetic reasons.

Consider, however, that this is _only_ a format. The input file _format_ is not the most important 
decision when I'd pick one over the other. What you can actually do with it and how matters more.

With, what I call, "dependency graph based" build systems my concerns are around "what do I have to
configure to compile hello world?" or "how to express dependencies for tools like moc from Qt?".
Regardless of configuration file formats I tried to make the simple things easy, i.e. building a
bunch of C/C++ files, and the complicated ones possible, i.e. have configurable extensions like
the one calling [moc from Qt](Extensions).

Note that ferret sacrifices flexibility for easy of use. You have to follow strict rules
(it is sometimes called the "convention over configuration" approach, AFAIK) how to organize the tree.
Plus it runs under Linux only.
