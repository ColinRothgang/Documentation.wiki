# MathHub Architecture

[MathHub.info](.) is an instance of the [Planetary
System](https://planetary.mathweb.org) specialized for handling
flexiformal documents and active mathematical documents. It consists of
the following parts:

  - [Drupal](http://drupal.org) for user management, discussion forums,
    community features, etc,
  - [JOBAD](https://github.com/KWARC/jobad) for active documents
    features,
  - [The MMT API](http://uniformal.github.io) for logic-based services,
    and
  - A [GitLab](http://gitlab.org) instance <http://gl.mathhub.org> for
    management of GIT-based repositories.

![MathHub Architecture](img/mh-arch.jpg)

All MathHub content is stored in GIT repositories, that are managed in a
special GitLab instance: <http://gl.mathhub.info>. The repositories are
organized into [[libraries|libraries]] (usually for
community-supported resources; MathHub may be imported from an external
library for archiving) and [[user spaces|user-spaces]]
(personal collections of flexiformal repositories).

MathHub content can be authored both in a [online
interface](/help/online-authoring.html) or a [offline
workflow](/help/offline-authoring.html). The two workflows are
coordinated by GIT-based distribution facilities.

([[flexiformal|FlexiForms]]) content is uniformly represented
in the [[OMDoc/MMT|omdoc-mmt]] format for
[[interoperability|interoperability]], but can be
authored/edited in various [[surface formats|surface-formats]]
better suited for human manipulation and then converted to OMDoc by the
[[MathHub build system|build-system]], which also supports
collection maintenance by error reporting and continuous integration.

User/account management is supported by Drupal and GitLab (accounts are
synchronized between the two), and access control is provided by GIT at
the level of [[math archives|math-archives]]: a user can work
with all the content in MathHub she can clone from GitLab.

User-specific semantic services are provided by service providers, e.g.
the [MMT API](http://uniformal.github.io), which load a subset of the
MathHub content visible to the respective user into a local working copy
and provide services and interactions on this basis. To be able to serve
multiple users at the same time, MathHub bundles working copies, [build
processes](/help/build-system.html), and service providers into [MathHub
workers](/help/workers.html). The Drupal component only relays user
requests and generated content in a uniform interface.
