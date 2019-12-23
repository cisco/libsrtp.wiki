Welcome to the LibSrtp Project Wiki!
This wiki aims at documenting and defining the development process and status of the LibSrtp Project

Up to date documentation for the libSRPT library is available either in [README.md](../blob/master/README.md) or a html version, including API documentation, can be generated in the [doc/html](http://htmlpreview.github.io/?https://github.com/cisco/libsrtp/blob/master_generated_doc/doc/html/index.html) folder with `make libsrtp2doc`.

## Status
The current released version of libsrtp is 2.2.0, the next planned release is 2.3.0 .
The 1.6 version of libsrtp is effectively frozen with only major security fixes or bugs going in to the 1_5_x_throttle. The expectation is for users of libsrtp to move to the most recent 2.x release.    

## Releases
For details regarding what is included in each release see the CHANGES file in the libsrtp repo.  
The following links can be used to download latest stable release.

### Version 2.2
* [Latest v2.2.0](https://github.com/cisco/libsrtp/archive/v2.2.0.tar.gz)
* [Latest v2.2](https://github.com/cisco/libsrtp/archive/v2.2.tar.gz)
* [Latest v2](https://github.com/cisco/libsrtp/archive/v2.tar.gz)

### Version 1.6
* [Latest v1.6.0](https://github.com/cisco/libsrtp/archive/v1.6.0.tar.gz)
* [Latest v1.6](https://github.com/cisco/libsrtp/archive/v1.6.tar.gz)
* [Latest v1](https://github.com/cisco/libsrtp/archive/v1.tar.gz)

## Development
This provides a brief overview of the development process for the LibSrtp Project.
There is only one active branch/version and that is the master branch. Code committed to the master branch will be used in the next major/minor release, at which point the focus of the will shift to the next release.

### Mailing lists
There are two libSRTP mailing list.
* libsrtp@lists.packetizer.com for general news / announcements / discussions. This is an open list, see 
https://lists.packetizer.com/mailman/listinfo/libsrtp  for singing up.
* libsrtp-security@lists.packetizer.com for disclosing security issues to the libsrtp maintenance team. This is a closed list but anyone can send to it. 

### Submitting Code
...
### Merging Code
...
### Release Process
#### Prepare release
* Ensure that CHANGES file has been updated
* If this a new minor release then create throttle branch eg "2_3_x_throttle"
#### Create release
1. Edit configure.in to contain the correct release number `[2.1.3]`, ie remove the `-pre`.
2. Generate configure script with new version: `autoreconf -ivf`
3. Commit both configure.ac and generated files, this is now the release commit.
4. Tag this commit with a release tag: `git tag v2.1.3`
5. Increment the version number in configure.in and append  `[2.1.4-pre]`
6. Generate configure script with new version: `autoreconf -ivf`
7. Increment the version number in CMakeLists.txt
7. Commit configure.ac , CMakeLists.txt and generated files.
8. Push commits to throttle branch.
9. Push release tag `git push origin tag v2.1.3`
10. Update release tags.
11. Create new release in github https://github.com/cisco/libsrtp/releases/new .
12. If this release results in a new branch then ensure that version numbers in parent branch are updated.
#### Release Tags
The commit that is meant to be used for the release should be tag with vX.Y.Z, afterwards the major and minor release tags should be updated.  
The major and minor release tags can be update from the command line with:
```
git tag v2 v2.1.3 -f
git push origin tag v2 -f
git tag v2.1 v2.1.3 -f
git push origin tag v2.1 -f
``` 

## Active Branches
The Following branches are "actively" maintained by libsrtp project.
### master
Master branch for all development and security/bug fixes.
### master_generated_doc
Used for hosting most up to date generated documentation.
### 2_0_0_ekt_dev
Development of EKT support based of version 2.0 This is on going work and will be merged in to master when complete.
### 2_2_x_throttle
Security and patch releases for version 2.2
### 1_6_x_throttle
Security and patch releases for version 1.6

