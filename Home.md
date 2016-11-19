## Administrative tasks

The tasks described below are only needed when changing the code to support a new upstream release of Consul.

### Importing new upstream releases

A new release can be imported to the upstream branch and merged into the Debian package development branch with the
following commands:

    $ git remote add upstream git@github.com:hashicorp/consul.git
    $ git fetch upstream master:upstream
    $ git checkout debian
    $ git merge vx.y.z

where `x.y.z` is the new release to package.
After the commit, edit `debian/changelog` with the new release/platform to build. Then commit with

    $ git commit -am "New upstream release"

### Testing the package build

Before uploading the source package to a PPA, the build process for the binary package needs to be tested:

    $ make -C debian/build/

If all goes well, binary (`.deb`) packages will be produced in `/tmp/consul-deb`. In case changes are required, 
remember to commit them before retrying the build (uncommitted modifications will be discarded by `git-buildpackage`).

### Uploading the source package

Once satisfied with the binary packages produced, uploading them with the commands

    $ make -C debian/build buildsource
    $ make -C debian/build upload PPA=myuser/myppa

will also tag the `debian` branch with the current package version and revision.