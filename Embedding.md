As the framework is intended to be embedded, here are some options on how to do so.

### Automatic

Using an automated packager is the preferred method of embedding the framework, as it takes out the overhead of maintaining the latest version with the layout. By either using [CurseForge's](https://authors.curseforge.com/docs/packaging) or [BigWigs'](http://www.wowinterface.com/forums/showthread.php?t=55801), you could use some simple metadata markup for retrieving dependencies.

Simply plop the this in to your `.pkgmeta` file and you're off to the races!

```yaml
externals:
  libs/LibContainer:
    url: git://github.com/p3lim-wow/LibContainer
    tag: latest
```

See [this article](https://authors.curseforge.com/docs/packaging) for more information (scroll down to "_File Packaging Configuration_").

#### Local development

While the above is nice for packaged releases, you'd still need a local copy for development.  
You could embed and ignore a git repository, but personally I've opted for placing the framework _outside_ the layout, then [symbolically linking](https://en.wikipedia.org/wiki/Symbolic_link) it to the intended path.

See the [utilities sub-directory](https://github.com/p3lim-wow/Backpack/tree/master/utils) from the layout [Backpack](https://github.com/p3lim-wow/Backpack) for an example.

### Manual

Either by using [gitmodules](https://www.git-scm.com/docs/gitmodules), [subtrees](https://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging) or manually [cloning](https://www.git-scm.com/docs/git-clone) or [downloading the archive](https://blog.github.com/2008-03-03-tarball-downloads/) and extracting, the framework can be handled manually if the layout author prefers that.

### TOC

In order for the framework to load, it must be loaded from the layout.  
Here's an example TOC file for a layout, which also sets the (**_required_**) savedvariables field:

```
## Interface: 80000
## Title: MyBagAddOn
## SavedVariables: LibContainerDB

embeds\LibContainer\embed.xml

...
```

Keep in mind that the savedvariables field can have a different name, see [LibContainer](LibContainer) for more information.