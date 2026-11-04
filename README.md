# GUIDesigner

This is a visual GUI designer for Cuis Smalltalk (v7.7), built on the Morphic framework. It allows users to design GUIs visually at design-time, then generates runnable Smalltalk code.

## How to use it

There are three different ways to use **GUIDesigner** and you have to load a different package based on that:
1) If you only want to deploy your app that uses GUIDesigner, you only need the package **GUIDesigner-Runtime.pck.st**
2) If you want to design widgets with GUIDesigner, you need to load **GUIDesigner-DesignTime.pck.st** that has the runtime package as requirement
3) If you want to add features, fix bugs or just load all the development tools and environment we created to develop GUIDesigner, load **GUIDesigner-Development.pck.st** This packages requieres many other packages such as coverage, tests, etc.

This is the package structure:

| Package | Purpose                                                                                            |
|---|----------------------------------------------------------------------------------------------------|
| `GUIDesigner-Runtime.pck.st` | Runtime models and widgets for executing generated GUIs                                            |
| `GUIDesigner-DesignTime.pck.st` | Visual designer tools, code generation, property editors                                           |
| `GUIDesigner-Test.pck.st` | Full test suite                                                                                    |
| `GUIDesigner-Development.pck.st` | Release tooling (`GUIDesignerReleaseProcess`) and adding several buttons to the Taskbar |


## How to contribute

If you want to contribute, clone the repo and create PRs for the changes you us to merge. To merge a PR we will review if the code follows the development standard we have, if all the test pass, etc.
There are several scripts to help you create an image with all the tools from scratch. All scripts are run from the repository root.

**First-time setup:**
```sh
./bin/downloadPackages.sh Packages
./bin/buildDevelopmentImage.sh
```

**Build + run (fresh image):**
```sh
./bin/runNewDevelopmentImage.sh
```

**Run existing image:**
```sh
./bin/runDevelopmentImage.sh
```

**Run with LiveTyping support:**
```sh
./bin/runLiveTypingDevelopmentImage.sh
```


