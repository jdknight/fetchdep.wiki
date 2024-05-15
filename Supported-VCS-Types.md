# Supported types

The following site types are supported:

* [CVS](#cvs)
* [Git](#git)
* [Mercurial](#hg)
* [SVN](#svn)

## CVS

When defining a [CVS][cvs] site, users can typically add the CVSROOT value followed by the module to be checked out:

```
fetchdep:
  - name: my-awesome-lib
    site: :pserver:anonymous@cvs.example.org:/cvsroot/my-awesome-lib my-awesome-lib
```

The existence of a prefixed `:pserver:` will be used by this utility to identify a CVS site. This utility also supports `:ext:`, `:extssh:`, `:gserver:` and `:kserver:`. Users may also prefix a site value with `cvs+` to explicitly indicate the site is a CVS type:

```
fetchdep:
  - name: my-awesome-lib
    site: cvs+:pserver:anonymous@cvs.example.org:/cvsroot/my-awesome-lib my-awesome-lib
```

## Git

When defining a [Git][git] site, users can typically place the Git clone URL into a dependency's site value:

```
fetchdep:
  - name: my-awesome-lib
    site: git@example.com:my-awesome-name/my-awesome-lib.git
```

The existence of a trailing `.git` will be used by this utility to identify a Git site. Users may also prefix a site value with `git+` to explicitly indicate the site is a Git type:

```
fetchdep:
  - name: my-awesome-lib
    site: git+git@example.com:my-awesome-name/my-awesome-lib.git
```

## Mercurial

When defining a [Mercurial][hg] site, the site value should be prefixed with `hg+` followed by the clone URL of the dependency:

```
fetchdep:
  - name: my-awesome-lib
    site: hg+https://www.example.org/repo/my-awesome-lib
```

## SVN

When defining an [SVN][svn] site, the site value should be prefixed with `svn+` followed by the clone URL of the dependency:

```
fetchdep:
  - name: my-awesome-lib
    site: svn+https://svn.code.example.com/c/myteam/my-module-d/trunk
```

This path should define the `trunk` or default branch for the project.


[cvs]: https://cvs.nongnu.org/
[git]: https://git-scm.com/
[hg]: https://www.mercurial-scm.org/
[pip]: https://pip.pypa.io/
[python]: https://www.python.org/
[pyyaml]: https://pyyaml.org/
[svn]: https://subversion.apache.org/
