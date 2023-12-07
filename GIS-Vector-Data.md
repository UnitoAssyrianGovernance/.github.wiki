# Structure of the geopackage

The geopackage is structured with a main layer (the archaeological sites) with fields which gather data from background tables in the same geopackage (see below), plus some additional layers for cultural, physical and archaeological elements.

<details>
<summary>Here is a list of layers present in the geopackage with a short description (for the nomenclature see the respectice wiki page):
</summary>

- **Archaeological data**
  
  - `archaeo_sites` - Point layer - Main layer with archaeological sites
  
  - `archae_survey_areas` - Polygon layer - Limits of survey areas digitized from the[ georeferenced raster maps](https://github.com/UnitoAssyrianGovernance/.github/wiki/GIS-Raster-Data#details-of-survey-maps).
  
  - `archaeo_locationquality (table)`- Description of the location quality keys
  
  - `archaeo_periodisation (table)`- Archaeological periods and labels. Starting and Ending date are provided as BC ad BP. A Source field show the reference for the dating.
  
  - `archaeo_references (table)`- A list of references from where we gathered information on the archaeological sites.
  
  - `archaeo_sitemorphology (table)` - Description of site morphology.
  
  - `archaeo_sitetype (table)` - Description of site typology.
  
  - `archaeo_sizequality (table)` - Description of size quality keys.
  
  - `archaeo_status (table)` - Description of site status (excavated, surveyed, etc.).
  
  - `context_administration (table)` - List of administrative divisions for site geographic information (gathered from basemaps layer below).

- **Basemap data** (Unless otherwise stated, all these layers are gathered from [Natural Earth](https://www.naturalearthdata.com/), please see the respective page for a more accurate description)
  
  - `basemap_ne_10m_admin_0_countries` - Polygon layer - Political boundaries (*de facto*).
  
  - `basemap_ne_10m_admin_0_disputed_areas` - Polygon layer -Disputed areas (see [Natural Earth - Disputed boundaries policy](https://www.naturalearthdata.com/about/disputed-boundaries-policy/)).
  
  - `basemap_ne_10m_admin_1_states_provinces` - Polygon layer -Internal administrative division.
  
  - `basemap_ne_10m_lakes` - Polygon layer -Natural and artificial lakes.
  
  - `basemap_ne_10m_ocean` - Polygon layer -Ocean polygons.
  
  - `basemap_ne_10m_populated_places` - Point layer - Cities and towns.
  
  - `basemap_ne_10m_rivers_lake_centerlines` - Line layer - Rivers.
  
  - `context_project_boundaries` - Polygon layer - Boundaries of research project.

</details>


## Why so many tables?

GIS have the capabilities of working as relational databases. While not a 1:1 replacement, most of the features can be replicated using a main layer and a series of tabular data. One major issues in sharing spatial data is the lack of metadata and field descriptions. Using separate tables we can provide more information on our workflow, namings, etc. while also keeping our main layer uncluttered and with only relevant information.  In our case, this is done using QGIS built-in field widgets.

In practice, in the layer properties of a layer in QGIS, we can build relations with other tabular data by going in the Attribute Fields tab, and editing the `widget type` after clicking on one of the fields. In order to reference and fetch metadata and information from another table inside the geopackage, we modified the widget from `text edit` to `Value Relation`, referencing the layer and the field from which we want to get the info. These will be displayed in a dropdown menu (or a multiselection checkbox if the option multiple selection is enabled) in the layer attribute table.

Note that since these widgets are part of a layer style properties, they can be saved inside the source database (our geopackage) and shared as they are, in this way no information is lost.

More information on the Field Widgets are available in the [official documentation](https://docs.qgis.org/3.28/en/docs/user_manual/working_with_vector/vector_properties.html#configure-the-field-behavior).

# Main Layer table structure

This is a detailed description of fields inside the `archaeo_sites` layer. In bold are the groupings (this a feature of QGIS that allows the editing of the UI in form view, for more details see e.g. the [Training Manual](https://docs.qgis.org/latest/en/docs/training_manual/create_vector_data/forms.html) or [the User Manual](https://docs.qgis.org/3.28/en/docs/user_manual/working_with_vector/vector_properties.html#attributes-form-properties)).

<details>

<summary>Expand</summary>

- **General Info**
  
  - fid (numeric): unique identifier for the site.

  - Name (character): name of the archaeological site.

  - NameAlt (character): alternative name of the archaeological site.

  - AncientName (character): ancient name of the site (if known).

  - State (character): in which state is the site located (metadata from `basemap_ne_10m_admin_0_countries` and `basemap_ne_10m_admin_0_disputed_areas`tables).

  - Province (character): in which province is the site located (metadata from `basemap_ne_10m_admin_1_states_provinces` table).

  - Notes (character): Notes field.

- **Archaeological Info**

  - Type (character): typology of archaeological site (metadata from `archaeo_sitetype` table).

  - Morphology (character): morphology of archaeological site (metadata from `archaeo_sitemorphology`) .

  - Period (character): the cultural period to each site-phase belongs (metadata from `archaeo_periodisation` table).

  - StartDate (numeric): approximate start date for the cultural period expressed in absolute calendric years (metadata fetched automatically from `archaeo_periodisation` table). 

  - EndDate (numeric): approximate end date for the cultural period expressed in absolute calendric years (metadata fetched automatically from `archaeo_periodisation` table).

  - ArcheoStatus (character): status of the archaeological site (metadata from `archaeo_status` table).

- **Geospatial Info**

  - Longitude (numeric): unprojected WGS84 eastings.

  - Latitude (numeric): unprojected WGS84 northings.

  - Northing (numeric): projected coordinates (WGS 84 / UTM zone 36 N). 

  - Easting (numeric): (WGS 84 / UTM zone 36 N).

  - LocQual (character): scale defining the accuracy of the spatial coordinates (metadata from `archaeo_locationquality ` table).

  - SizeHA (numeric): estimated site size for each cultural period

  - SizeQual (character): scale defining the quality of the estimated site size (metadata from `archaeo_sizequality` table)

  - SiteHeight (numeric): height of archaeological site.

- **References**

  - Source (character): publication from which the settlements data have been collected (metadata from `archaeo_references` table). 

  - Pages (character): pages of the main source.

  - Source_id: unique identifier for the site in the original publication. 

  - DAAHL_link (character) : link to DAAHL record for the site (if present).

</details>


# How to use the vector kart repository

The geopackage is versioned using [kart](https://kartproject.org/), thus, there is not a single geopackage to download, but in order to work locally on your computer with this data, you need to use kart. The following will provide a small guide on how to use kart, clone this repo and work locally on your machine. 

<u>The following steps have been successfully reproduced on macOS 12 and 13 (Monterey and Ventura), and Pop! OS 22.04 (Ubuntu-based).</u>

**If you need to submit some changes, <u>please clone the repo locally and submit a pull request using a different branch than main or dev</u>**.

The instructions below assume some familiarity with git and that you have git installed on your machine and that you have at least one authenticated profile for github (see https://docs.github.com/en/get-started/getting-started-with-git). If not, please follow the instruction [on the Git website](https://git-scm.com/) to install Git. Kart is built on git, thus most [commands](https://docs.kartproject.org/en/latest/pages/command_reference.html) are  identical but prefixed with `kart` instead of `git`.

>[!WARNING]
> We noticed some difficulties in getting kart to work properly on older versions of macOS, likely because of outdated versions of git, xcode, xcode command line tools, etc. For a smoother experience we recommend using **AT LEAST** macOS 12 (Monterey) and XCode 13.

>[!WARNING]
> On Linux, if you are running the Flatpak version of QGIS, the kart plugin (see below) might have problems finding the kart binary. Switching to a different version of QGIS (e.g. following [these instructions](https://qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu) seems to solve the issue).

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

### Cloning with https

Navigate to a directory of your choice and clone the repository:

```
kart clone https://github.com/UnitoAssyrianGovernance/GISVectors.git
```

**Do not** use standard git commands (`git clone`) or Github CLI (`gh repo clone`) to clone the repository, as this will not work as intended use only the `kart clone` command.

After the previous command kart should build the geopackage in a **new directory called "GISVectors"**. Similar to git, you can edit the name of the destination directory by doing something like:

```
kart clone https://github.com/UnitoAssyrianGovernance/GISVectors.git ACustomFolderName
```

 See also the kart documentation on the [clone command](https://docs.kartproject.org/en/latest/pages/command_reference.html#cloning-an-existing-repository).

### Cloning with ssh

>[!TIP] 
> Sometimes cloning (and later pushing) through https does not work due to some authentication issues. For a more easier (and safer) process, it might be worth using SSH as authentication method.

You can follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to setup an ssh key for your github account).

The guide above for creating and adding an ssh key should be exhaustive enough, altough we can repeat some steps here (_**NOTE, if you have no previous experience, follow the guide above, these steps are not ment to replace it**_):

1. Generate a new ssh key `ssh-keygen -t ed25519 -C "your_email@example.com"` (the mail should be the same used for your github account) and follow the on-screen instructions for inputting a passphrase.
2. Ensure the ssh-agent is running `eval "$(ssh-agent -s)"` 
3. If you are on macOS 10.12.2 or later, manually edit the ~/.ssh/config file as explained in the [same guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=mac#adding-your-ssh-key-to-the-ssh-agent).
4. Add the ssh key to the ssh-agent `ssh-add ~/.ssh/id_ed25519` (if you are on macOS, you can store the ssh passphrase in your keychain by running `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`)
5. Add the key to your github account following the [respective guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

Clone the repository:

```
kart clone git@github.com:UnitoAssyrianGovernance/GISVectors.git
```

If this is your first time using ssh, you will be prompted with the ssh passphrase.

All the recommendation and suggestions made for the https method are also valid for the ssh method.


## Working with kart

 The easiest way to work with kart repositories is using the [Kart QGIS plugin](https://plugins.qgis.org/plugins/kart/). 

As long as you have kart installed, the plugin can also take care of creating a new repo, cloning an existing one (i.e. the steps we did above), etc. The plugin has an excellent documentation with substantial graphical examples, so we link to the [official docs](https://github.com/koordinates/kart-qgis-plugin/blob/main/docs/index.md) instead of rewriting our own. 

### Addendum - creating new layers with kart

In QGIS, new layers can be safely added to the kart geopackage using the `New Geopackage Layer` button ![Button](https://github.com/UnitoAssyrianGovernance/.github/blob/main/wiki_img/new_geopackage_layer.png).
However, this layer will not be automatically tracked by kart, which needs to be told manually about their existence:

Since version `0.12.3` (2023-04-26) kart provides the command `kart add-dataset`. This command tells kart to track layers that are present in the geopackage, but that were not imported through `kart import`. This command is mentioned in a [github issue](https://github.com/koordinates/kart/issues/830), but it is not documented yet in the official documentation at the time of writing (2023-10-15), thus we put here a quick reference to document its existence. 

The workflow for creating and start versioning new layers in kart is as follows:

1. Create a new geopackage layer, either from scratch using the "New Geopackage Layer" dialog, or through the "Save as.." option if you have an existing layer already in your project.
2. Open the terminal (the `add-dataset` is still not implemented in the kart qgis plugin) and navigate to the directory where your kart geopackage is located.
3. Check if the layer is indeed present inside the geopackage by running `kart status --list-untracked-tables`. You should get something along the lines of:

```
On branch main
Your branch is up to date with 'origin/main'.

Nothing to commit, working copy clean

Untracked tables:
  THE UNTRACKED LAYERS
```
NB: if you don't see any untracked layers, make sure you created/saved the layer in the correct geopackage!
NB: kart refers to Vector data as Table Datasets, which is why in the output you will see "tables" and not "layers" (which is more of a GIS concept).

4. Run `kart add-dataset YOUR-LAYER-NAME` (by replacing YOUR-LAYER-NAME with the actual name of the layer), kart will prompt for a commit message before starting to track the layer.

 Note that this also works for the layer styles when saved to the geopackage using the dialog option "Style -> Save as Default -> Datasource Database" (from the layer properties tab).
Styles saved in this way are usually saved in a `layer_styles` table inside the geopackage. We can run `kart add-dataset layer_styles` to track any changes to the layer styles (check if the layer exists and if it is indeed untracked first). 

#### A note on the commit message when running `kart add-dataset`

By default, you will be prompted to insert a commit message inside a terminal text editor. Which text editor this will be is dependent on your machine, OS, and configuration. If you have set the `$VISUAL` or `$EDITOR` variables in your shell, then you will know what will be opened.
If not, you will either be put inside nano/emacs or vi/vim.

<details>
<summary>With some possible differences, the interface will be like this for vi/vim:
</summary>

![vi_interface](https://github.com/UnitoAssyrianGovernance/.github/blob/main/wiki_img/vi_interface.png)

</details>

<details>
<summary>And like this for nano/emacs:
</summary>

![nano_interface](https://github.com/UnitoAssyrianGovernance/.github/blob/main/wiki_img/nano_interface.png)

</details>

In nano, start typing at the top of the top of the file. When you are finished, the menu at the bottom should tell you how to quit and save. Press ctrl+x (the `^` means ctrl) to exit. When asked to save the buffer, press `y` to confirm.

In vi/vim, press `i` to be able to type (this might not be necessary). Type the commit message and when satisfied press `:q` to exit (typing `:q!` will exit without saving the file).

The text editor will close and the terminal will output the details of the commit and the date, plus some other info.

### Addendum - layer styles

>[!WARNING] 
> Note that, at the time of writing (2023-11-15), due to a small mishandling of layer_styles schema by QGIS, if your layer name is longer than 30 characters and your style is named with the same name as the layer, you will incur into an error when trying to run `kart add-dataset layer_styles`. As explained [in this issue](https://github.com/koordinates/kart/issues/873), this is not a kart bug. We recommend keeping the layer style name (or the layer names) below 30 characters to avoid issues. 

# Milestones

- 0.1
  - Site database structure is created with background relations and main point layer
- 0.5
  - Site database is completed with all the data necessary for further analyses
- 1.0
  - Site database is ready for publication


## Collaboration in kart

While kart is perfectly usable on a local machine only, the goal here is to collaborate with other people. In our workflow, every person can make edits to the layers that need to be worked on. Git is, in general, a very good collaboration tool, and thus kart potentially offers similar advantages. 
Our workflow is: each person creates a secondary branch from `main`, adds the edits needed, and then merge back into `main`. 

We tested a little bit this solution and our recommendations/observations are as follows (some of them are standard git/github workflow proceedures, but it is always better to repeat). The main issue we found is the unique id (`fid`) automatically generated by the geopackage. The fid will create conflicts when more people make edits to the same layer (as the fid will be at one point duplicated between persons). We will explain how to resolve conflicts with duplicated fid below as well.

>[!TIP]
> Note that most of these operations can be done using the kart qgis plugin as well. However, the plugin does not always outputs all the information of a command, which sometimes can be useful to debug potential issues. Thus we will provide here terminal commands first. When the option to do the same operation is present in the plugin, there will be a note about that. Please check the original kart documentation regarding [branching and merging](https://docs.kartproject.org/en/latest/pages/command_reference.html#branching-and-merging) if you are not familiar.

Assuming you have already cloned the repo from the github repository:

1. Create a new branch with `kart checkout -b yourbranchname` changing yourbranchname with an actual name. This command is also available in the plugin: right-click on the repo and select `switch branch`, from the new screen select `create new` and give a name to the new branch.
2. You will already be on the new branch just created, but in case you are not sure, run `kart switch yourbranchname` or again select your new branch from the dropdown list in after selecting `switch branch` in QGIS.
3. Make your edits and commit the changes (easier to do it in the interface in QGIS through the `commit working copy changes` dialogue).
4. Switch branch to `main` using similar commands as `2.` (`kart switch main`)
5. Use `kart pull` to make sure you main branch is up to date with the hosted version on github.
6. Merge the branch `youbranchname` into `main`. This can be counterintuitive, but you need to be on the branch that you want to "update" and then tell git **from** which branch you want to import the changes through a merge. The merge is done using the `kart merge yourbranchname` command, replacing yourbranchname with the actual name of your branch. Alternatively, use the QGIS dialog `merge into current branch..`, make sure that you are on branch main and select `yourbranchname` from the dropdown list.
7. If there are no conflicts, kart will merge using the fast-forward option (thus you will not find a "merge" commit in your commit history) and your branch main will be updated with the edits from the other branch.
8. Use `kart push` or the `Push..` dialog from the QGIS interface to push the changes to the github repo.

### Dealing with conflicts

>[!WARNING]
> Please notice that the solution listed below is ideal for our worflow and our dataset and it might be unsuitable for different situations. Please always refer first to the original kart documentation [about resolving conflicts](https://docs.kartproject.org/en/latest/pages/command_reference.html#resolving-conflicts).


Let's say that you are the person receiving the updates from the steps above, or that at step `5.` you realise that the branch `main` has been updated in the meantime. If that is the case and you proceeded through steps `1.` to `5.` without issues, proceeding to step `6.` you will get an error, depending on how you attempted the merge you will get an error:

If you used the QGIS interface, a new popup will appear with a text similar to 

```
There were conflicts during the merge operation.
Resolve them and then commit your changes to complete the merge.
```

If you used the command line, you will get something like this

```
Merging branch "yourbranchname" into main
Conflicts found:

name_of_your_layer:
    name_of_your_layer:feature: n conflicts

Repository is now in "merging" state.
View conflicts with `kart conflicts` and resolve them with `kart resolve`.
Once no conflicts remain, complete this merge with `kart merge --continue`.
Or use `kart merge --abort` to return to the previous state.
```

As specified in the kart documentation, the repository is moved into a "merging" state. In this state the merge must be completed (or aborted) and all issues resolved  before any other work can be done in the repository. Admittedly, the conflct resolution tool implemented in kart is still very minimal, as there is no interactive way of changing things, but there are ways of easily solve simpler situations.

If you are working on a geopackage, the likely conflict will be the automatically-generated `fid` field (i.e. the primary keys). We suggest the following steps to solve the conflicts. See also [this github issue](https://github.com/koordinates/kart/issues/814) about the same problem. As said before, it is better to **use the terminal** as you will have more control on is happening, as the QGIS plugin is still not as verbose as the commmand line interface.

1. Use `kart conflicts` to generate a list of conflicting features. While not immediately noticeable, you will see that each feature has a `:ours` or `:theirs` after its name, indicating at which branch they pertain, `ours` meaning the branch you are currently on, and `theirs` meaning the branch you are mergin from. In our case, ours is `main` and theirs is yourbranchname (or how your feature branch is called). This view does not really tell you which fields are conflicting, but if you look at the `fid` you will see that they are duplicated.

 We need now to resolve the conflicts. In git you will be thrown in your editor, but kart lets you choose the way in which to resolve it. However, the way indicated on the official documentation ([`kart revolve --with=(ancestors|ours|theirs|delete)`](https://docs.kartproject.org/en/latest/pages/command_reference.html#resolving-a-conflict)) does not include, at the time of writing (2023-12-06) the most suitable option, i.e. automatically renumbering the features. This is instead only documented on a [pull request](https://github.com/koordinates/kart/pull/817), so we report it here too.

Since Kart version [0.12.3](https://github.com/koordinates/kart/releases/tag/v0.12.3), there is a `kart revolve --renumber=(ours|theirs)` command that is intended to automatically resolve primary key conflicts during merge operations. The `--renumber` flag takes one of the two options `ours` or `theirs`, with ours meaning the branch we are currently on, and theirs meaning the branch we are merging from. 

2. Use `kart resolve --renumber=theirs` or `ours`. We suggest using `theirs` as to preserve the order of features originally present in the main branch. **NOTE** that if there is only a partial overlapping of primary keys, kart will merge those keys that can be merged, while the other features will wait for the conflict resolution to be renumbered. This means that if you have some keys in the `yourbranchname` branch that do not overlap with primary keys in your `main` branch, and you use `theirs` as an option for renumbering, these primary keys will be added first after the keys already present in `main`. This will break the order of features from the secondary branch, however, it is more of a visual issue than a real one, unless you are relying on the order of those primary keys for other operations.

After running the above command, you will see something like:

```
Resolved *n* conflicts. 0 conflicts to go.
Use `kart merge --continue` to complete the merge
```

3. Run `kart merge --continue` (this step can also be completed in QGIS), to finish the merge. You will be thrown in your terminal text editor (see the [notes above about text editors](https://github.com/UnitoAssyrianGovernance/.github/wiki/GIS-Vector-Data#a-note-on-the-commit-message-when-running-kart-add-dataset) to manage the commit message). You will already have a commit message written for you, something like `Merge branch 1 into branch 2`. You can edit the message or accept the defaul by using `ctrl+x` in nano/emacs or `:wq` in vi/vim.

If everything went well you will see a message like this:

```
Merging branch "yourbranchname" into main # this will reflect your commit message
No conflicts!
Merge committed as 501415f1059f2fe1156f4c37343b93062b95a9f4 # this will change according to your commit hash
Updating yourgeopackagename.gpkg ...
```

And your repo will be available to edit again.

4. Push your changes with `kart push origin/main` or use the QGIS interface selecting the main branch.

>[!WARNING]
> As suggested in [this comment](https://github.com/koordinates/kart/issues/814#issuecomment-1498167436), it is recommended that one user will do the merge, push the changes, and any other user will use the merged branch as starting point for any new edits in order to avoid further conflicts. This means that after the merge into main is completed and the updated main has been pushed to remote, new edits **should be done on new branches created from the updated main branch** (after updating the local main branch with `kart pull`).

5. Delete your local development branch (**NOT MAIN**) with `kart branch -d yourbranchname`, replacing yourbranchname with the actual name of your branch. Note that you cannot delete the branch you are currently on, so you will need to switch to another branch in order to delete it. Sometimes you might use the `-D` flag instead of `-d` to complete the deletion of the branch.
6. **IF** you pushed your development branch on github, delete also the remote branch, to avoid future conflicts in case you create a new branch with the same name. Use `kart push origin --delete yourbranchname`, replacing yourbranch name with the actual name of your development branch. **IF** you deleted the branch on github before deleting it locally on your machine, the previous command will fail. You will need to update the remote information locally using `kart fetch --prune`, which will usually tell you that the remote branch is deleted. 
7. If you need to make further edits, repeat point [1. of the collaborating in kart section](https://github.com/UnitoAssyrianGovernance/.github/wiki/GIS-Vector-Data#collaboration-in-kart) (it might be safer to use a different branch name this time, but it should not matter as long as the remote development branch was also deleted in step 6 above). **Always remember to use `kart pull` before creating a new branch from main**, in case some new edits were done from another person.
