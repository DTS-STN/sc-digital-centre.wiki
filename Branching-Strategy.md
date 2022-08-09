## Overview

Our branching strategy consists of two constant (non-deleteable, protected) branches, main, and dev. And also consists of two dynamic (multiple of the same kinds are possible) branches, *feature, and *hotfix. This only differs slightly from the DC Branching Strategy to reduce merging overhead maintenance, remain more up-to-date with production code, and be closer to a standard trunk-based development pattern.

## The branches

### main

Main branch will hold code that is ready for production. The production environment would deploy code from a tag on the main branch to facilitate easier roll-backs, deploying code from any point in time. It will also deploy code to any pre-prod environment, such as "Staging". Key tests (A11y, Perf, Pen), should be performed against this branch.

### dev

The Dev branch is to bring together features, or partial features that are ready for some level of testing. The primary purpose of this branch will be to test integrations with other systems and other internal coded features for regression issues.

The _dev_ branch should merge to _main_ at the end of every sprint.

### *Feature

These branches should follow a naming convention of `ADO#-description`. They are to build and test features independently of other development. They should only be merged to _dev_.

### *Hot-Fix

These branches should follow a naming convention of `HF-ADO#-description`. These are to make a fix to a production build that **must** be deployed as-soon-as-possible. These should only be merged to _main_. They should not contain any new features. They should be as minimal as possible to fix the issue and avoid breaking changes for dependencies as much as possible. 

Generally used as a method to patch for security.

Once merged to _main_, _main_ should then be merged to _dev_. This is the only instance _main_ should merge to _dev_.

## Visual Representation

![image](https://user-images.githubusercontent.com/22419216/183718481-1d3ceecc-4d3a-41bd-84b4-0892ea78d6e1.png)  
Update diagram in confluence https://confluence.dts-stn.com/display/DD/SCH+Branching+Strategy
