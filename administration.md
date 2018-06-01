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

 Make sure that you have a well-configured MathHub Library, i.e. a group on
 <http://gl.mathhub.info>
    
    1.  There must be a `meta-inf` repository with a valid
        `GROUP_MANIFEST.MF` file which has `title`, `teaser`,
        `description`, and `responsible` fields.
    2.  There must be at least one valid math archive in the group (see
        below)

### 2\. Adding a Math Archive to MathHub.info

You need a valid math archive with a valid `META-INF/MANIFEST.MF` file which has `title`, `teaser`,
        `description`, and `responsible` fields.

### 3\. Adding a News Post (NEEDS TO BE REWORKED)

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
