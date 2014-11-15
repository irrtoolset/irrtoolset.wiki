# IRRToolSet Development Policies

## Target Platforms

Where possible, IRRToolSet will be supported on the latest versions of:

 * Debian / Ubuntu
 * FreeBSD
 * Mac OS/X
 * Solaris

## Hosting

IRRToolSet is hosted on Github, so the usual Github bug reporting and development workflow stuff apply.  Pull requests will be honoured if they make sense.

## Releases

Historically the IRRToolSet used major.minor.patchlevel numbering.  When the developers of the IRRToolSet feel there are enough changes in the master branch to justify a release, one will be made.

## Code Review and Merging

The IRRToolSet is not very polished code, so almost every change is an improvement. Because of this, we are liberal in changes that we accept. Each patch should be reviewed by someone who is not the author. Once that is done, either the reviewer or the author can check it into the trunk.

### Bugfix patches

All bug fixes should be handled in their own individual patch.  Please don't submit patches with multiple bug fixes, as it makes it difficult to review them.  Where possible, a PR should be opened on the github web site.  Fixes should be submitted using pull requests.

### New functionality patches

All new functionality patches should be development in private branches and then submitted using pull requests.  Where possible, the patches should be broken down into individual commits so that bug-chasing is simpler.

### Other code submissions

IRRToolSet development is low priority for its dev team.  If you want something committed, we politely ask you to observe the standard dev practices above.  In particular, please do not submit huge patches for existing code as these are impossible to review and will not be accepted.

## Documentation / Working Examples

The documentation for IRRToolSet is extremely limited, outdated and severely lacking in useful examples. It needs significant work to bring it up to date and to ensure that there are adequate examples to illustrate its flexibility.

## Configuration Tolerance / User Friendliness

IRRToolSet is notoriously intolerant of minor syntactical issues, making it extremely difficult to work with in practice. It needs work to make it more usable and tolerant of perceived syntax problems.
