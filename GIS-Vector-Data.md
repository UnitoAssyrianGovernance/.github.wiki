# Structure of the geopackage

The geopackage is structured with a main layer (the archaeological sites) with fields which gather data from background tables in the same geopackage (see below), plus some additional layers for cultural, physical and archaeological elements. 

Here is a list of layers present in the geopackage with a short desciption (for the nomenclature see the respectice wiki page):

- 

# Main Layer table structure

# How to use the vector kart repository

The geopackage is versioned using [kart](https://kartproject.org/), thus, there is not a single geopackage to download, but in order to work locally on your computer with this data, you need to use kart. The following will provide a small guide on how to use kart, clone this repo and work locally on your machine. 

If you need to submit some changes, <u>please clone the repo locally and submit a pull request using a different branch than main or dev</u>.

The instructions below assume some familiarity with git and that you have git installed on your machine and that you have at least one authenticated profile for github (see https://docs.github.com/en/get-started/getting-started-with-git). If not, please follow the instruction [on the Git website](https://git-scm.com/) to install Git. Kart is built on git, thus most [commands](https://docs.kartproject.org/en/latest/pages/command_reference.html) are  identical but prefixed with `kart` instead of `git`.

## Install kart

Go to https://kartproject.org/ and in the dropdown menu under "Download for your OS" select the appropriate package for your OS. Then, open the file and follow the instruction to install the software.

On macOS, you can also install kart using [Homebrew](https://brew.sh).

```
brew install --cask koordinates/kart/kart  
```

Windows and Linux (Debian/Ubuntu-based and RPM-based distribution) have binary packages available.

More details are available in the [kart documentation](https://docs.kartproject.org/en/latest/pages/quick_guide.html#installing).

Test your install by runnning `kart --version` in your terminal. If you want, you can follow the [Quick Start guide](https://docs.kartproject.org/en/latest/pages/quick_guide.html#create-a-new-repository-import-dataset) in kart documentation and running `karts status` at one point.

## Cloning the repository locally

Navigate to a directory of your choice and clone the repository:

```
kart clone https://github.com/UnitoAssyrianGovernance/GISVectors.git
```

**Do not** use standard git or Github CLI to clone the repository, as this will not work as intended.

After the previous command kart should build the geopackage in a new directory called "GISVectors". Similar to git, you can edit the name of the destination directory by doing something like:

```
kart clone https://github.com/UnitoAssyrianGovernance/GISVectors.git MyNewFolder
```

 See also the kart documentation on the [clone command](https://docs.kartproject.org/en/latest/pages/command_reference.html#cloning-an-existing-repository).

**NOTE** sometimes cloning (and later pushing) through https does not work due to some authentication issues. For a more easier (and safer) process, it might be worth using SSH as authentication method (you can follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to setup an ssh key for your github account).

## Working with kart

 The easiest way to work with kart repositories is using the [Kart QGIS plugin](https://plugins.qgis.org/plugins/kart/). 

As long as you have kart installed, the plugin can also take care of creating a new repo, cloning an existing one (i.e. the steps we did above), etc. The plugin has an excellent documentation with substantial graphical examples, so we link to the [official docs](https://github.com/koordinates/kart-qgis-plugin/blob/main/docs/index.md) instead of rewriting our own. 

# Milestones

- 0.1
  - Site database structure is created with background relations and main point layer
- 0.5
  - Site database is completed with all the data necessary for further analyses
- 1.0
  - Site database is ready for publication