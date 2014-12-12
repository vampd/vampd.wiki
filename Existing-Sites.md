Importing an existing codebase and database is one of the powerful features of vampd. It allows you to work on a live site locally, import a database without any extra steps and run update.php in a reproducible, testable fashion. 

To get up and running with an existing site, follow these steps:

1. Download the database to the `~/vagrant/vampd` directory. We recommend placing it in a directory named `sites/site_name/db`. This method of organization makes it easy to manage multiple sites at once.
1. Create a new Chef role by copying the JSON below into a new file called `[site_name].json` under `chef/roles`. Where `[site_name]` is the machine name of your site. Example: example.json would be the name of the JSON for the site example.com
1. Edit the copied JSON and change `existing_site` to the name of your site. This should be the same name used for the file in step #2. 
1. Change the `"db_file"` property to reflect the path of the database dump created in step #1.
1. Update the repository information to match that of your site.
1. Save the JSON file once you have completed any other tweaks you may have.
1. Add this new Chef role to the `Vagrantfile` at the bottom, with this line: `chef.add_role("existing_site")`
1. Now, with the vampd box up and running, execute `vagrant provision` on the host system to incorporate your new site into the VM.
 
Example JSON for Database import:
```
{
  "name": "existing_site",
  "description": "The role for existing site",
  "chef_type": "role",
  "json_class": "Chef::Role",
  "default_attributes": { },
  "override_attributes": {
    "drupal": {
      "sites": {
        "existing_site": {
          "active": true,
          "deploy": {
            "action": ["deploy", "import", "update"]
          },
          "drupal": {
            "settings": {
              "docroot": "",
              "db_file": "/vagrant/sites/existing_site/db/existing_site.sql"
            }
          },
          "drupal_user": {
            "admin_user": "administrator"
          },
          "repository": {
            "host": "github",
            "uri": "http://github.com/drupal/drupal",
            "revision": "master"
          }
        }
      }
    }
  }
}
```