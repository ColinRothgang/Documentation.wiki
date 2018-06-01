# MathHub Offline Authoring

The offline authoring interface of MathHub.info relies on the
[GIT](https://en.wikipedia.org/wiki/Git_%28software%29)-based revision
control system built into MathHub.info. Recall that the [MathHub.info
system](http://mathhub.info/architecture) includes a GitLab installation
at <http://gl.mathhub.info> that provides personal and group-based
repositories for flexiforms. The user accounts and access rights on
[htp://gl.mathhub.info](http://gl.mathhub.info) are synchronized with
the ones on MathHub.info, therefore, the repositories can be cloned into
a working copy, which can be created and edited locally and committed
back to MathHub.info. Note that the MathHub portal is synchronized with
the repositories at [htp://gl.mathhub.info](http://gl.mathhub.info), so
that commits are directly available to the online interface as well. For
details we refer to

1.  [[Organization|gl-organization]] of
    [htp://gl.mathhub.info](http://gl.mathhub.info)
2.  The [[lmh|lmh]] tool for multiple MathHub repositories
3.  [[Authoring Workflows|lmh-workflows]]
