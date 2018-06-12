# Overview

The data generation service is used to create and evolve populations of people data, with corresponding events and locations, within a community project.  While relatively simplistic, the logic follows an iterative evolution cycle by location, including immigration, emigration, marriage, divorce, birth, death, alignment, and event impact. 

# Setup

In order to use the data generation service, the data files must first be obtained, and then made accessible to the Web application.  Refer to `AccountManager/data/readme.txt` for instructions to obtain the location and dictionary files.

## Note about Database Tuning

If you haven't tuned your database before attempting any of the following, do so now.  There are a number of functions and views that will wind up needing to process fairly large queries.  Failure to tune appropriately will result in **massive** query times.

## Staging

Stage the data directory in a location that is read-only accessible from the filesystem by the account running the AccountManagerService application.

## Configuration

Configure the following parameters in AccountManagerService/WEB-INF/web.xml:

* data.generator.names: The path to the directory containing the names.json file.
* data.generator.dictionary: The path to the Princeton WordNet dictionary files
* data.generator.location: The path to the GeoNames location exports.  Obtain all of the code and info files listed in `data/location/readme.txt`, plus one or more countries of your choice.

## Configure Organization for Communities

Due to the size of the data import, the DataGenerator is coded to work within a community versus the scope of a single user.  Therefore, it is necessary to configure an organization to use communities, and add a new community lifecycle and project.  The following example shows how to create a new organization and configure that organization to use communities with the shell scripts.

Add a new organization under Development.

     ./auth.sh /Development Admin password
     ./addOrganization.sh /Development Admin "Test Community 1" password

Configure the new organization to use communities.  This process adds a group and role structure appropriate for creating and sharing data within Lifecycle and Project structures.

     ./configureCommunity.sh "/Development/Test Community 1" Admin

Next, add a new community.
     ./auth.sh "/Development/Test Community 1" Admin password
     ./addCommunity.sh "/Development/Test Community 1" Admin "Data Generator"

## Importing Location Data

Use the configureCommunityLocations.sh script to direct AccountManagerService to import the GeoNames location and trait data into the specified community.  These values are stored at the community lifecycle level, so when attempting to view with any user other than the Admin user, that user will need read access to the lifecycle in addition to any subordinate project.

**WARNING**: The following process is somewhat resource intensive depending on the number and size of country data being imported.  Additional time is spent normalizing the location relationships and hierarchies, so this is not a raw bulk import.

     ./configureCommunityLocations.sh "/Development/Test Community 1" Admin "Data Generator" "US,CA,M
X" true

## Validate

Authenticate to the AccountManagerService Web application.
    /Development/Test Community 1/Admin
    password

Click the person icon in the top toolbar to switch to community mode, and select "Data Generator". (Bug note: It may be necessary to reselect this item)

Open the fly-out menu and select Events.  Select the Locations tab and verify that some locations were loaded.  Select the traits tab and verify the traits were loaded.

# Generating Data

Following the setup process, an organization (/Development/Test Community 1) should be configured for communities, a new community (Data Generator) was created, and GeoNames location and trait data loaded into that community.

## Create a Project

