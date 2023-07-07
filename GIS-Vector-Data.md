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

GIS have the capabilities of working as relational databases. While not a 1:1 replacement, most of the features can be replicated using a main layer and a series of tabular data. One major issues in sharing spatial data is the lack of metadata and field descriptions. Using separate tables we can provide more information on our workflow, namings, etc. while also keeping our main layer uncluttered and with only relevant information.  In our case, this is done using [QGIS customisable field widgets](https://docs.qgis.org/3.28/en/docs/user_manual/working_with_vector/vector_properties.html#configure-the-field-behavior). Since these widgets are part of a layer style properties, they can be saved inside the source database (our geopackage) and shared as they are, so that no information is lost.

# Main Layer table structure

This is a detailed description of fields inside the `archaeo_sites` layer. In bold are the groupings (this a feature of QGIS that allows the editing of the UI in form view, for more details see e.g. the [Training Manual](https://docs.qgis.org/latest/en/docs/training_manual/create_vector_data/forms.html) or [the User Manual](https://docs.qgis.org/3.28/en/docs/user_manual/working_with_vector/vector_properties.html#attributes-form-properties)).

<details>

<summary>Expand</summary>

- **General Info**
  
  - fid (numeric): unique identifier for the site.

  - Name (character): name of the archaeological site.

  - NameAlt (character): alternative name of the archaeological site.

  - AncientName (character): ancient name of the site (if known).

  - State (character): in which state is the site located (from `basemap_ne_10m_admin_0_countries` and `basemap_ne_10m_admin_0_disputed_areas`tables).

  - Province (character): in which province is the site located (from `basemap_ne_10m_admin_1_states_provinces` table).

  - Notes (character): Notes field.

- **Archaeological Info**

  - Type (character): typology of archaeological site (from `archaeo_sitetype` table).

  - Morphology (character): morphology of archaeological site (from `archaeo_sitemorphology`) .

  - Period (character): the cultural period to each site-phase belongs (from `archaeo_periodisation` table).

  - StartDate (numeric): approximate start date for the cultural period expressed in absolute calendric years (automatic from `archaeo_periodisation` table). 

  - EndDate (numeric): approximate end date for the cultural period expressed in absolute calendric years (automatic from `archaeo_periodisation` table).

  - ArcheoStatus (character): status of the archaeological site (from `archaeo_status` table).

- **Geospatial Info**

  - Longitude (numeric): unprojected WGS84 eastings.

  - Latitude (numeric): unprojected WGS84 northings.

  - Northing (numeric): projected coordinates (WGS 84 / UTM zone 36 N). 

  - Easting (numeric): (WGS 84 / UTM zone 36 N).

  - LocQual (character): scale defining the accuracy of the spatial coordinates (from `archaeo_locationquality ` table).

  - SizeHA (numeric): estimated site size for each cultural period

  - SizeQual (character): scale defining the quality of the estimated site size (from `archaeo_sizequality` table)

  - SiteHeight (numeric): height of archaeological site.

- **References**

  - Source (character): publication from which the settlements data have been collected (from `archaeo_references` table). 

  - Pages (character): pages of the main source.

  - Source_id: unique identifier for the site in the original publication. 

  - DAAHL_link (character) : link to DAAHL record for the site (if present).

</details>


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

### Addendum - creating new layers with kart

Since version `0.12.3` kart provides the command `kart add-dataset` in order to track layers in the kart repo, but that were not imported through `kart import`. This command is mentioned in a [github issue](https://github.com/koordinates/kart/issues/830), but it is not documented yet in the official documentation at the time of writing (2023-07-07), thus we put here a quick reference to document its existence. 

The `add-dataset` command is useful when we are creating a new layer through QGIS "Save as.." dialogue. If we create a new layer in QGIS, and save it inside our kart geopackage (the working copy), this will not be automatically tracked by kart. However, the layer will appear as untracked when running the command `kart status --list-untracked-tables`. After this, we can just run `kart add-dataset TABLE-NAME` to make kart track this layer too. Note that this also works for the layer styles when saved to the source geopackage: these are usually saved in a `layer_styles` table inside the geopackage. We can run `kart add-dataset layer_styles` to track any changes to the layer styles. 

Note that currently due to a small mishandling of layer_styles schema by QGIS, if your layer name is longer than 30 characters and your style is named with the same name as the layer, you will incur into an error when trying to run `kart add-dataset layer_styles`. As explained [in this issue](https://github.com/koordinates/kart/issues/873), this is not a kart bug. I would then recommend keeping the layer style name below 30 characters to avoid issues. 

# Milestones

- 0.1
  - Site database structure is created with background relations and main point layer
- 0.5
  - Site database is completed with all the data necessary for further analyses
- 1.0
  - Site database is ready for publication