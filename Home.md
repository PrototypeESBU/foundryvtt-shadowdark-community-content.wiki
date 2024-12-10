# Contributing via Pull Request
Foundry stores compendiums as level databases. In order to finely track changes and ease bulk operations, we can convert the contents of these databases into JSON source files and store only those files. By re-exporting the database contents after a changes to the compendiums, we can confirm the exact changes to the source files before committing them to the repo. We can also rebuild the pack databases at anytime from known clean source files.

## Setting up a Development Environment
1. Create a fork of the _foundryvtt-shadowdark-community-content_ project
1. Git clone the forked project to a *project_folder*
2. While in the *project_folder* install dependencies by running `npm install`
3. `npm run build`
4. Start a local Foundry instance. From the main setup screen, to go application configuration (two cog wheels) and copy the *User Data Path*.
5. `npm run link -- --user-data-path "REPLACE this WITH USER DATA PATH"`
6. Restart Foundry
7. Verify the Shadowdark Community Content module is loaded.

## Capturing Changes
1. Start Foundry and load into a world with Shadowdark Community Content activated.
2. Unlock and make changes to the compendiums.
3. Exit world and then stop Foundry
4. Run `npm run export` in the project folder to capture database changes to *project_folder/data/packs*
5. Review and git commit changes to source files

## Reverting Changes / Build from Source Changes
Warning: This will revert all pack databases to the state reflected by the current source code
1. Stop Foundry
2. `npm run clean`
3. `npm run build`
4. Start Foundry

## Available Commands

`npm run build` 
Builds the compendium packs databases from the JSON source found in *foundryvtt-shadowdark-community-content/data/packs*

`npm run export`
Exports the content of the current compendium databases into JSON files and stores them in *project_folder/data/packs*, overriding the existing source code.

`npm run clean`
Deletes all compendium pack databases currently in *shadowdark-community-content*/packs. Warning: This will erase any un-exported changes in the current compendium databases. 

`npm run link -- --user-data-path "REPLACE WITH USER DATA PATH"`
Creates a link in your Foundry install's modules directory to *project_folder*/module. This allows the module directory to exist in your project_folder and be loaded into foundry as an active module at the same time.  Used to edit compendiums and then capture those changes.