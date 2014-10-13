Importing an existing codebase and database is one of the powerful things about vampd. This allows you to work on a live site locally, have the database created and imported without any extra steps and run update.php in reproducible testable fashion. 

To get up and running with an existing site follow these steps:

1. Download the database to the `~/vagrant/vampd directory`. We recommend placing it in folder named `sites/site_name/db`, that way when you are working on multiple sites your dbs are organized
1. Copy the JSON below into a new file called `site_name.json`in `chef/roles`. Where `site_name`is the machine name of your site. Example: colorado.json would be the name of the json for the site colorado.com
1. Now edit the json to change `existing_site` to the name of your site, same as the name of the file. 
1. Change the path to the path of the database next to `"db_file"`
1. Change the repository information to match your site. 
1. Add the role to Vagrantfile at the bottom with this line `chef.add_role("existing_site")
1. Now run `vagrant provision` if you have a vagrant box up and running already.
 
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