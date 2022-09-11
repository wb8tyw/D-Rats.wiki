# Overview

This is to document building the lzhuf binary on Microsoft Windows.

The goal is to be able to build that lzhuf binary on a GitHub Microsoft Windows runner and package it up in an MSI or equivalent module.

Of course that means we need to have a way to locally do the build using the hopefully the same tools to save cycles in the maintenance.

The GitHub runners are described at [About GitHub Hosted Runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)

The actual packages available are at [Windows2022 Readme](https://github.com/actions/runner-images/blob/main/images/win/Windows2022-Readme.md)

For lzhuf, we want to build a native Windows MSI package for D-Rats to use.

As a secondary goal we will want to make a msys2 mingw64 installable package.

Visual Studio Community edition appears to be the best choice for debugging.

It is downloaded from Microsoft [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/vs/community/)

It is a 10 GB download, trying it on Windows 7, which it warns is not supported and may not fully work.

Then we need to create an MSBUILD XML file.

WIX is an Open Source Microsoft tool to create a MSI file.

The final part we need to determine is is how to make the package created by the GitHub action to be downloadable by users.



