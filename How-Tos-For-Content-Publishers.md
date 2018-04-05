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

TODO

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