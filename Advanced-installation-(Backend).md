# Patterns and back-end manager

This covers the installation of MODX through Gitify, up to the initial build.

## Create starting point

- Clone Romanesco Soil
- Install Gitify
- Create empty database
- Copy / rename `.gitify.project` to `.gitify`

## Install MODX

`$ Gitify modx:install`

## Change autoincrement value of relevant database tables

In order to make it easier to maintain and reuse Romanesco elements in different installs, some element types will benefit from a fixed ID. To make sure an element can always receive the same ID from Gitify, we have to reserve a range of ID's for it in the database. We'll do this by hiking up the autoincrement value of the table to a high enough number. You can read more about that [here](insert link to explanation).

To adjust the relevant autoincrement values, run the following queries inside your database:
```
TRUNCATE TABLE modx_site_templates;

ALTER TABLE modx_access_actiondom AUTO_INCREMENT=100001;
ALTER TABLE modx_access_actions AUTO_INCREMENT=100001;
ALTER TABLE modx_access_category AUTO_INCREMENT=100001;
ALTER TABLE modx_access_context AUTO_INCREMENT=100001;
ALTER TABLE modx_access_elements AUTO_INCREMENT=100001;
ALTER TABLE modx_access_media_source AUTO_INCREMENT=100001;
ALTER TABLE modx_access_menus AUTO_INCREMENT=100001;
ALTER TABLE modx_access_namespace AUTO_INCREMENT=100001;
ALTER TABLE modx_access_permissions AUTO_INCREMENT=100001;
ALTER TABLE modx_access_policies AUTO_INCREMENT=100001;
ALTER TABLE modx_access_policy_template_groups AUTO_INCREMENT=100001;
ALTER TABLE modx_access_policy_templates AUTO_INCREMENT=100001;
ALTER TABLE modx_access_resource_groups AUTO_INCREMENT=100001;
ALTER TABLE modx_access_templatevars AUTO_INCREMENT=100001;

ALTER TABLE modx_actiondom AUTO_INCREMENT=100001;
ALTER TABLE modx_actions AUTO_INCREMENT=100001;
ALTER TABLE modx_actions_fields AUTO_INCREMENT=100001;

ALTER TABLE modx_categories AUTO_INCREMENT=100001;
ALTER TABLE modx_dashboard AUTO_INCREMENT=100001;
ALTER TABLE modx_dashboard_widget AUTO_INCREMENT=100001;
ALTER TABLE modx_document_groups AUTO_INCREMENT=100001;
ALTER TABLE modx_documentgroup_names AUTO_INCREMENT=100001;
ALTER TABLE modx_fc_profiles AUTO_INCREMENT=100001;
ALTER TABLE modx_fc_sets AUTO_INCREMENT=100001;
ALTER TABLE modx_lexicon_entries AUTO_INCREMENT=100001;
ALTER TABLE modx_media_sources AUTO_INCREMENT=100001;
ALTER TABLE modx_member_groups AUTO_INCREMENT=100001;
ALTER TABLE modx_membergroup_names AUTO_INCREMENT=100001;
ALTER TABLE modx_property_set AUTO_INCREMENT=100001;

ALTER TABLE modx_site_htmlsnippets AUTO_INCREMENT=100001;
ALTER TABLE modx_site_plugins AUTO_INCREMENT=100001;
ALTER TABLE modx_site_snippets AUTO_INCREMENT=100001;
ALTER TABLE modx_site_templates AUTO_INCREMENT=100001;
ALTER TABLE modx_site_tmplvar_access AUTO_INCREMENT=100001;
ALTER TABLE modx_site_tmplvars AUTO_INCREMENT=100001;

ALTER TABLE modx_user_group_roles AUTO_INCREMENT=100001;
```

(The autoincrement value also needs to be adjusted for some packages, but that can only be done after the packages are installed.)

## Install packages

- Create API key at modmore.com
- Add ModMore username to .gitify
- Add ModMore API key to modmore.com.key file in root

`$ Gitify package:install --all`

Then run the last batch of SQL queries. This will delete the default Collections template (Blog) and update the autoincrement value for the newly installed packages as well:

```
TRUNCATE TABLE modx_collection_templates;
TRUNCATE TABLE modx_collection_template_columns;

ALTER TABLE modx_clientconfig_group AUTO_INCREMENT=100001;
ALTER TABLE modx_clientconfig_setting AUTO_INCREMENT=100001;
ALTER TABLE modx_collection_settings AUTO_INCREMENT=100001;
ALTER TABLE modx_collection_template_columns AUTO_INCREMENT=100001;
ALTER TABLE modx_collection_templates AUTO_INCREMENT=100001;
ALTER TABLE modx_contentblocks_category AUTO_INCREMENT=100001;
ALTER TABLE modx_contentblocks_default AUTO_INCREMENT=100001;
ALTER TABLE modx_contentblocks_field AUTO_INCREMENT=100001;
ALTER TABLE modx_contentblocks_layout AUTO_INCREMENT=100001;
ALTER TABLE modx_contentblocks_template AUTO_INCREMENT=100001;
ALTER TABLE modx_contentblocks_template AUTO_INCREMENT=100001;
ALTER TABLE modx_migx_config_elements AUTO_INCREMENT=100001;
ALTER TABLE modx_migx_configs AUTO_INCREMENT=100001;
ALTER TABLE modx_migx_elements AUTO_INCREMENT=100001;
ALTER TABLE modx_migx_formtab_fields AUTO_INCREMENT=100001;
ALTER TABLE modx_migx_formtabs AUTO_INCREMENT=100001;
ALTER TABLE modx_quickstartbuttons_buttons AUTO_INCREMENT=100001;
ALTER TABLE modx_quickstartbuttons_sets AUTO_INCREMENT=100001;
```

## Extract packages

- Gitify extract
- git add -i (select "Untracked")
- git commit -m "Extract package data" 
- git reset --hard HEAD

Now, the extract is deleting all the Romanesco elements, BUT!!

**By only adding the untracked items with git add -i, the package data is correctly merged with the Romanesco data files.**

After that, simply discard the other changes (missing and modified) and your Git repo now contains both the new project data and the Romanesco stuff.

Bonus tip: use this command to go through all the interactive steps in `git add -i` for you:

```
echo -e "a\n*\nq\n"|git add -i
```

http://stackoverflow.com/questions/7446640/adding-only-untracked-files

>Note for MODX Cloud users: the Git version on Cloud does not support the --interactive function yet, so you'll have to bypass that somehow. What I did was to just commit everything after the first extract, effectively deleting all Romanesco elements. After that:

>- Clone your repo in an environment with Git > 2.0 installed.
>- Reset to the single latest commit (not --hard!!). This will put all the files from the latest commit back into the working tree.
>- Unstage any files if necessary, so the extracted files are untracked again.
>- Perform the git add -i action as described above.
>- Commit and *force* push the result.
>- Pull on cloud using `git fetch origin` followed by `git reset --hard origin/master`, so everything will be overwritten with your fixed extract.

## Build Romanesco

Now we are ready to build the full Romanesco install for the first time!

`$ Gitify build --force`

In case something goes wrong or you want to revert for other reasons: Gitify will back up your database inside a `_backup` folder in your root directory before building.

## Change context settings

Of course we don't want Romanesco to decide which domain name our project will use; we want to define our own. That's why the following context settings have been excluded from the build script:

- set `base_url` to `/`
- set `site_url` to `http://your-domain.loc/`
- set `http_host` to `your-domain.loc`
- set `site_start` to `1`

You'll have to add these keys to every context yourself, in order for them to function correctly.

## Change system settings

For Romanesco system settings to become visible, you'll have to create a namespace with the name "Romanesco". No need to fill in any paths here. All system settings are there already in the background, but the Romanesco namespace could not be included with Gitify without also including file paths (which often point to local dev environment).

After you made them reappear, you can set the IDs of some Overview pages, so Romanesco knows where to look for certain files:

- romanesco.cta_container_id
- romanesco.global_backgrounds_id
- romanesco.global_footer_id
- romanesco.search_result_id

You can also change other settings there, like alter the dist paths if you want to install Semantic UI in a different location, or change the way date / timestamps are being displayed on the website.

## Wrapping it up

By now, you will have a MODX installation with 1 page (Home) and not that much to see on the front page itself. In fact, it still looks kind of broken if you visit your site in the browser. That's because the styling needs to be set up also, which we'll cover in part 2 of this installation guide. Nobody said it was easy ;) But don't worry: although the styling has quite a story of its own, step 1 of "applying the basic theme" is a matter of seconds.

---

## Install GPM (optional)

>With Git Package Management (GPM), you can attach all the files inside the pattern library directly to MODX as static files. This means that any edits inside the PatternLab package will be reflected in your installation immediately. No need to update Romanesco first and merge that update into your install. It's basically a shortcut for your development workflow, but beware of limitations and possible conflicts!

- Clone [GPM][2] in packages/gpm/
- Install GPM from inside packages/gpm/cli/
- `$ sudo composer install`
- `$ sudo chmod +x bin/gpm`
- `$ sudo ./bin/gpm gpm:install --corePath=/var/www/fractal-farming/core/`

- Clone Romanesco in /var/www/packages/patternlab/
- Make sure GPM looks in this folder for new packages
- Create a new context with key `hub`
- Create a new context with key `global`
- Add package

[1]: https://raw.githubusercontent.com/modxcms/revolution/d1f05558c26a04b892169b211239947f6ff2e293/core/model/modx/transport/modtransportprovider.class.php
[2]: https://github.com/hugopeek/Git-Package-Management.git

## Import existing content (optional)

This can be done, but will only work with existing *resources*. Chunks, snippets and TVs can not be copied without changing their IDs. If you also keep an eye on the following, I think you'll be ok:

- It's probably best to copy the resources directly into the database.
- Perform this action *before* you install the Romanesco Backyard package, since this will also generate new resources.
- After copying, you may want to change the template IDs for each resource, since those probably no longer match the templates you used in the old installation. You can do this with the following SQL query:
```
UPDATE modx_site_content SET value = '1' WHERE template = 'XX'
```
- You can keep it simple by assigning the BasicOverview template to all resources as starting point, or check out the available templates and already give old blog articles or portfolio pages a corresponding Romanesco template.
- If you weren't using ContentBlocks before, then your newly imported content doesn't know yet that it's living inside an apartment block from now on. Unfortunately, the only way to inform your resources that ContentBlocks exists is to open them in the manager one by one and save them 1 time (Quick Edit won't work here!). This generates the necessary ContentBlocks code inside the properties column of the site_content table. The old content will automatically be placed inside the default Rich Text block.

### Import content from Evolution

If you are importing content from MODX Evolution, there's a few extra differences to attend to:

- Be careful not to copy the old data structure of the database table into the new Revolution database.
- Contexts are referenced by ID in Evo, so you'll have to change all context_key values from '1' to 'web' (or additional context if applicable). You can use a similar SQL update query as shown above.
- The class_key column wasn't there in Evo yet, so you'll have to add a value there for each resource to indicate what type of document it is. Probably 'modResource'.
- Internal links have a different syntax in Evo: `[~45~]`. If you want to retain them, you'll have to do a find/replace action so that `[~` becomes `[[~` and `~]` becomes `]]`.

### Closing comments
 
There's probably stuff I'm forgetting here still, plus it completely ignores information inside TVs, chunks or other elements, as well as dynamic content and settings and such. But I hope these pointers will get you up and running at least, and provide you with a good starting point to revamp your old project into something shiny and refreshed.