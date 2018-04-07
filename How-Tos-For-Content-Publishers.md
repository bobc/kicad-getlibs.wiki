# Overview

A data package consists of two components:

1. A package file in yaml format, which contains metadata about the data content
2. Data content in the form of Zip files or a git repository

The package file can be published anywhere that provides http access to a raw copy of the file. It does not need to be published in the same place as the data content, but it is more convenient if it is. The package file can refer to more than one data content.

There are two ways to publish data content:
1. By zip files. This is the preferred method. Any web site can be used to host the zip files, and access is made by http which is universally supported. Zip files are assigned a SHA256 hash key, which helps ensure users get correct downloads.

2. By a git repository. The repo will be cloned to install, and then pull requests used to get updates.

Note that if your git host provides access to raw downloads of individual files in the repository, then it can also be used to host zip files. For example, github provides a "Releases" feature. This is an ideal way to maintain a git repo for developers or advanced users, who want access to latest data, and at the same time host versioned releases for end users who prefer stable versioned releases.

# Creating content

## By zip

1. Create a zip file containing the files you wish to distribute.
2. Note that the path within the zip may be used to extract the files depending on content type.
3. Name the zip file <package_name>-x.y.x.zip, where x.y.z is a [semantic version number](https://semver.org/).
A version number in the form x.y is also ok.

    > Example: complex_plugin_example-0.1.0.zip

4. Upload the zip file to a website. You can commit the zip file to a public git repositroy, provided
that the git host provides raw access to the file, e.g. on github files can be accessed via https://raw.githubusercontent.com/
    > Example: https://raw.githubusercontent.com/bobc/KC_ComplexPluginExample/master/complex_plugin_example-0.1.0.zip
5. Make a note of the raw URL.


## By git repository

1. If you have a public git repository, all you need to do is make a note of the http link to the 
repository. e.g https://github.com/bobc/KC_ComplexPluginExample.git

## Create the package file

1. The package file is in [yaml format](http://www.yaml.org/spec/). 
2. The package file should be named <publisher>-<package name>.yml
3. Indenting by spaces is used to group elements (do not use tabs)
4. "-" introduces a group that may be repeated (array)
5. The order of elements within a group is not important
6. An element that is a list is wrapped in square brackets `e.g. [x,y,z]`

> Example
```
bobc-ComplexPluginExample:
  publisher: bobc
  description: ComplexPlugin example
  target: [5]
  packages:
  - version: '0.1.0'
    content:
    - name: ComplexPluginExample
      checksum: "SHA-256:6e8d712474a417b125d5d84f67e551b11fb10079f45199e1d86911d4d07f8092"
      size: 1268
      type: script
      url: https://raw.githubusercontent.com/bobc/KC_ComplexPluginExample/master/complex_plugin_example-0.1.0.zip
```

1. Note: several fields are used as a filename, so they must use only chracters valid in filenames. These
include:
    * package name
    * publisher
2. The first line specifies the package name. 
3. `publisher` must a unique name identifying the publisher
4. `description` is a description useful for the user
5. `target` lists the versions of KiCad that the package is compatible with in the form of `major` or `major.minor` or `major.minor.patch`
6. 'packages' is a list of released versions
7. `version` identifies the version using semantic version number. The `major.minor.patch` form must be used for kipi to identify newer versions. 
The form "x.y.z-tag" is also acceptable.
8. `content` is a list of items that comprise the data content. It is possible to specify more than one content entry,
e.g. if you have symbols and footprints that need to be released simultaneously
9. For zip file, a checksum and zipped length must be specified, which are used by kipi to verify the download. Currently
SHA-256 must be used. An http link to the raw zip file must be specified
10. `type` indicates the type of content, and kipi will use this to install the data appropriately.
`type` may be `footprint`, `symbol`, `3dmodel`, `script`, `template`, or `bom-script`
The singular form is used but the zip may contain many items of that type. If the zip contains more than one type
then the types are specified as a list e.g. `type: footprint, symbol`
 * `footprint`: the unzipped contents are searched for `.pretty` folders
 * `symbol`: the unzipped contents are searched for `.lib` files
 * `3dmodel`: the unzipped contents are searched for `.wrl` or `.step` files
 * `template`: the unzipped contents are search for folder containing a `.pro` file
 * `script`: the unzipped contents are searched for `.py` files
 * `bom-script`: the unzipped contents are searched for `.py` files
11. `filter` can be used to extract a subset of the files, e.g. `filter: my_libraries/release`
12. For a git repository, the version is not applied and should be `latest`. `checksum` and `size` should not be specified for git repositories
The URL should be a git repository accessed via http, and end with `.git` 

When the package file has been created, the package file should be uploaded to a public server.


# Syntax of package file

TODO

# Tools for creating package files

TODO

# Publishing package files

TODO

# Examples

TODO

## pure git

The package file is put into the git repo. Data is accessed by cloning the repo.

## git with zips

The package file is put into the git repo. Versioned zip files are created and added to the repo.

## github with zips using Releases

The package file is put into the git repo. The github Releases features is used to create a release. Zip files are attached to the release.