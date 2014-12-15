Importing an existing codebase and database is one of the powerful features of vampd. It allows you to work on a live site locally; import a database without any extra steps; and run update.php in a reproducible, testable fashion.

Below are some steps to get vampd up and running with an existing site. Note that `%site_name` is used in place of how you want to identify your site (e.g., http://www.example.com could have the `%site_name` of "example").

1. Download the Drupal database to the `~/vagrant/vampd` directory. We recommend placing it in a directory named `sites/%site_name/db`. Consider renaming the database dump to `%site_name.sql`, or some derivation thereof.  This method of organization makes it easy to manage multiple sites at once.
1. Create a new Chef role by copying the JSON below into a new file called `%site_name.json` under `chef/roles`.
 1. Change the `"db_file"` property to reflect the path of the database dump created in step #1.
 1. Make sure to update the repository information to match that of your site.
 1. Save the JSON file once you have completed any other tweaks you may have.
1. Add this new Chef role to the `Vagrantfile` at the bottom, with this line: `chef.add_role("%site_name")`
1. Now, you can apply your changes by provisioning vampd in one of two ways:
 1. If Vagrant is already running, use `vagrant reload --provision`
 1. Otherwise, start Vagrant with `vagrant up`, and then run `vagrant provision`
 
Example JSON for the Drupal database import:
```
{
  "name": "%site_name",
  "description": "The role for %site_name",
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
              "db_file": "/vagrant/sites/%site_name/db/%site_name.sql"
            }
          },
          "drupal_user": {
            "admin_user": "administrator"
          },
          "repository": {
            "host": "github.com",
            "uri": "http://github.com/drupal/drupal",
            "revision": "master"
          }
        }
      }
    }
  }
}
```