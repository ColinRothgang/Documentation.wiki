# LMH Directory Configuration

The LMH tool allows the user to configure tool behaviour per-directory
basis. Currently this feature is only used in the OMDoc/xhtml generation
process where one can specify custom preamble and postamble files to be
used to compile sTeX modules. To do so one should create a file called
`.lmh` that looks like this:

    [gen]
    pre=./pre.tex
    post=./post.tex

For now just the configuration above is supported. In the future we want
to have the following configuration mechanism. The `.lmh` file would
have the form:

    [lmh]
    prop1=val1
    prop2=val2
    
    [cmd 1]
    prop3=val3
    prop4=val4
    
    [cmd 2]
    prop3=val3
    prop4=val4

The properties in the lmh section will be set to the current and any
child directories (unless later overwritten). These properties can be
further overwritten if the current command matches "`cmd 1`". For
example:

    [lmh]
    pre=pre1.tex
    
    [gen]
    pre=pre2.tex

means that `lmh` would use the `pre1.tex` for any command unless it is
`lmh gen`, in which case it will use `pre2.tex`.
