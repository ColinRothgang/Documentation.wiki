# MathHub Administration

Here we document the workflows of [MathHub](http:/mathhub.info)
administrators, i.e. users who have admin rights on the MathHub Drupal
installation and an account with `sudo` rights on the server (currently
`pine.pine.eecs.jacobs-university.de` for <http://mathhub.info>, or the
machine you set up your private server on).

Almost all administrative tasks can be done via the [admin
page](/mh/administrate_mathhub) and are somewhat self-explanatory. For
the rest we tabulate workflows below:

### 1\. Adding a new MathHub library

1.  Make sure that you have a well-configured MathHub Library, i.e. a
    group on <http://gl.mathhub.info>; we are going to use adding
    [`https://gl.mathhub.info/HelloWorld/meta-inf`](https://gl.mathhub.info/HelloWorld)
    to MathHub as an example.
    
    1.  There must be a `meta-inf` repository with a valid
        `GROUP_MANIFEST.MF` file which has `title`, `teaser`,
        `description`, and `responsible` fields
    2.  There must be at least one valid math archive in the group (see
        below)

2.  the library is added to MathHub by its math archives as shown below.

### 2\. Adding a Math Archive to MathHub.info

You need a valid math archive with a valid `META-INF/MANIFEST.MF` file.

1.  If you need to introduce a new surface format, follow [Workflow 5.
    below](#add_import) (first or later).

2.  Edit the [MathHub configuration
    file](https://gl.mathhub.info/meta/inf/blob/master/config/MathHub/config.mcf)
    (see [[details|configmcf]]) via git:
    
      - add entries like `HelloWorld/MMT mmt` or `HelloWorld/smglom
        stex` in the `#format` section and
      - (optionally) add or extend a group definitions in the
        `#profiles` section (for setting up build profiles).
    
    and push updated file.

3.  log into your server via `ssh`, update config file, and install the
    respective math archives via
    
        cd /var/data/localmh/MathHub/meta/inf
        sudo -u www-data git pull
        cd /var/data/localmh/MathHub
        sudo -u www-data lmh install HelloWorld/MMT
    
    If the `dependencies` are set in `MANIFEST.MF`, you this will also
    install the dependent archives if needed. Note that only those
    archives are featured in [the libraries page](/mh/archives) that are
    in the config file.

4.  go to the [admin page](/mh/administrate_mathhub) and [synchronize
    config](https://mathhub.info/mh/sync-conf) and [synchronize
    nodes](https://mathhub.info/mh/sync-nodes). After this, your new
    archive (and possibly library) will be accessible from the [the
    libraries page](/mh/archives).

5.  (still on the admin page) Start the build process by [configuring a
    build](/mh/mbt-rebuild) (your build profile should already be
    updated by the config synchronization.

6.  Wait until the build is done (see the [build
    queue](/mh/mmt/buildqueue.html) and the [error
    viewer](/mh/mmt/errorview.html)).

There is another method to edit the config file: from the
`configuration` tab in your Drupal dashboard use the `MathHub
configuration` interface there to change the config file on the . This
is deprecated, since it leads to merge conflicts on the server, which
have to be resolved manually on the server.

### 3\. Updating or Resolving Merge Conflicts on the Server

Most of the configuration and content of MathHub.info is stored in our
GitLab server [`http://gl.mathhub.info`](https://gl.mathhub.info).
Sometimes the server working copy comes out of sync (e.g. by manual
changes on the server) and needs to be synchronized again.

This can be done by (careful but) regular GIT manipulations of the
working copy: Log into `pine.pine.eecs.jacobs-university.de`, `cd` to
`/var/data/localmh/MathHub` and then you can use all GIT commands with
the prefix `sudo -u www-data` (all working copies on the server are
owned by this user), so we need to use it to avoid permission problems.

### 4\. Adding a special-purpose MathHub server

The main [MathHub](.) portal is intended as the integration platform for
all (public) MathHub content, but special projects can set up their own
MathHub instance either for a subset of MathHub content particular to
their project, or for private content. Examples are the servers
[`oaf.mathhub.info`](http://oaf.mathhub.info) for theorem prover
libraries or [`smglom.mathhub.info`](http://oaf.mathhub.info) for the
Semantic Multilingual Math Glossary.

For a new server

1.  Add a config directory to
    <https://gl.mathhub.info/meta/inf/blob/master/config/>; this takes
    the place of the MathHub config file in workflows above.
2.  @MIANCU, what else?

### 5\. Adding an new Surface Language and Transformation Pipeline

MathHub.info uses OMDoc/MMT as the base representation format for
interoperability and domain-specific [surface
languages](/help/surface-formats.html) to actually write and maintain
the content. The available surface languages and transformation
pipelines are specified in the [MathHub configuration
files](/help/configmcf.html).

To add a new surface format (let's say `mft`), we need to

1.  Make sure that the corresponding Plugin is loaded, by adding a line
    for it to the import section of `catalog.mcf` (e.g. `mft-omdoc
    info.kwarc.mmt.mft.Plugin`)
2.  Define a new format for the build target in `config.mcf` (e.g. `mft
    mft-omdoc mh-html,planetary,svg`)
3.  Add the new format to any libraries in the same file that might use
    it.

### 6\. Adding a News Post

MathHub has a news feed and we need to keep the news flowing on this.
Here is how to make a post:

1.  From the Drupal Dashboard select content --\> add content --\> News
    Item
2.  Give it a title of the form `YYYY-MM-DD: your title`, where the date
    is the date of the news event.
3.  Start writing away describing what is new.
4.  Before you hit the "save" button below you can customize the post:
      - under "authoring information", you can set the publication date,
        which is great when you remember to announce things a bit late
      - under "publication options" you can promote posts to "headline
        status for a while".
      - under "commet settings" you can allow comments (one can always
        hope).
    The other options you should never need (or touch).

### 7\. Extend the Documentation/Help

The help texts are versioned in the [`meta/inf` repository under
`doc/help`](http://gl.mathhub.info/meta/inf/tree/master/doc/help) and
can be extended by pushing to the repository. To deploy them on the
MathHub system, "Pull content" and then "Synchronize nodes" (if you have
added new files) on the [admin
page](http://mathhub.info/mh/administrate_mathhub).

### 8\. Deploy new versions of MathHub or Update

We need to pull from [the MathHub
repository](https://github.com/KWARC/MathHub) on the MathHub server
machine. So just `ssh` there and

    cd  /var/www/mathhub.info
    sudo git pull

also make sure that any changes you made locally there (hot fixes) are
committed and pushed back to the repository to keep things consistent.
