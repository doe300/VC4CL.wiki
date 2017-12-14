
## The easy way

Download the latest (stable) debian packages and install on your Raspbian via `sudo dpkg -i DEB_PACKAGE`.

**NOTE**: The packages need to be installed in this order: `vc4cl-stdlib`, `vc4c`, `vc4cl`.

### Nightly builds

**TODO**: How to get them, need a way to extract the URL from the CircleCI artifacts file. Or at least provide script to do so (e.g. script from CircleCI build)


### Latest releases

Download the debian package for the latest release for [VC4CLStdLib](https://github.com/doe300/VC4CLStdLib/releases), [Vc4C](https://github.com/doe300/VC4C/releases) and [VC4CL](https://github.com/doe300/VC4CL/releases).


### Updating
Since the nightly builds all share the same package number, on update a previous removal of the old package may be required. This can be done via `sudo dpkg -r PACKAGE_NAME`, where `PACKAGE_NAME` is `vc4cl-stdlib`, `vc4c` or `vc4cl`. 

## Built it yourself

Recommended setup:

* Make sure, all required software is installed (see requirements for [VC4C](https://github.com/doe300/VC4C/blob/master/Readme.md#required-software) and [VC4CL](https://github.com/doe300/VC4CL/blob/master/Readme.md#required-software)) 
* Checkout [VC4C](https://github.com/doe300/VC4C), [VC4CL](https://github.com/doe300/VC4CL) and [VC4CLStdLib](https://github.com/doe300/VC4CLStdLib) into a common base directory (So you have the directories `<root>/VC4C`, `<root>/VC4CL` and `<root>/VC4CLStdLib`).
* Build VC4C
* Build VC4CL