## Adding zsh: 

* If it does not exist, add the following to `Berksfile`:

```
cookbook "vampd-developer", git: "https://github.com/vampd/vampd-developer", branch: "master"
```

* Add the following to `roles/base.json`

```
"recipe[vampd-developer::zsh]",
```

* Add a role to your roles folder called `vampd_dev.json`

```
{
  "name": "vampd-developer",
  "description": "The base role that gets added to every machine.",
  "chef_type": "role",
  "json_class": "Chef::Role",
  "default_attributes": {},
  "override_attributes": {
    "vampd_developer": {
      "zsh": true,
    }
  }
}

```

* Delete `Berksfile.lock`

* Reprovision your machine. 