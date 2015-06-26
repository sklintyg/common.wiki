### Listing Your Tags

    $ git tag
    v1.0.4
    v1.0.5

### Getting Tags

Make tags exist locally

    $ git fetch --tags

Checkout a tag by executing

    $ git checkout tags/<tag_name>

### Annotated Tags
Creating an annotated tag in Git is simple. The easiest way is to specify -a when you run the tag command:

    $ git tag -a v1.0.6 -m 'Release version v1.0.6'
    $ git tag
    v1.0.4
    v1.0.5
    v1.0.6

The -m specifies a tagging message, which is stored with the tag. If you don’t specify a message for an annotated tag, Git launches your editor so you can type it in.

You can see the tag data along with the commit that was tagged by using the **git show** command

### Sharing Tags
By default, the git push command doesn’t transfer tags to remote servers. You will have to explicitly push tags to a shared server after you have created them. This process is just like sharing remote branches – you can run git push origin [tagname].

    $ git push origin v1.0.6

Or if you have a lot of tags that you want to push up at once, you can also use the --tags option

    $ git push --tags

### Tags naming convention
Use this format when creating tags

    $ git tag -a <repo-name>-<version> -m 'Release version <version>'

Sample:

    $ git tag -a common-pom-1.0.6 -m 'Release version 1.0.6'
    $ git tag -a common-2.1.0-RC1 -m 'Release version 2.1.0-RC1'
    $ git tag -a schemas-2.1.0-RC1 -m 'Release version 2.1.0-RC1'
    $ git tag -a tools-2.1.0-RC1 -m 'Release version 2.1.0-RC1'
    $ git tag -a intygstyper-2.1.0-RC1 -m 'Release version 2.1.0-RC1'
    $ git tag -a intygstjanst-2.1.0-RC1 -m 'Release version 2.1.0-RC1'
    $ git tag -a mina-intyg-2.1.0-RC1 -m 'Release version 2.1.0-RC1'
    $ git tag -a webcert-3.0.0-RC1 -m 'Release version 3.0.0-RC1'