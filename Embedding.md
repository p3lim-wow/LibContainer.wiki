As the framework is intended to be embedded, here are some options on how to do so.

### Automatic

This is the preferred method of embedding the framework, as it takes out the overhead of maintaining the latest version with the layout. There are a [few options](http://www.wowinterface.com/forums/showthread.php?t=55801) [for packagers](https://authors.curseforge.com/docs/packaging), but they both use the same metadata markup for retrieving dependencies.

Simply plop the following in to your `.pkgmeta` file and you're off to the races!

```yaml
externals:
  libs/LibContainer:
    url: git://github.com/p3lim-wow/LibContainer
    tag: latest
```

See [this article](https://authors.curseforge.com/docs/packaging) for more information (scroll down to "_File Packaging Configuration_").

### Manual

Either by using [gitmodules](https://www.git-scm.com/docs/gitmodules), [subtrees](https://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging) or manually [cloning](https://www.git-scm.com/docs/git-clone) or [downloading the archive](https://blog.github.com/2008-03-03-tarball-downloads/) and extracting, the framework can be handled manually if the layout author prefers that.