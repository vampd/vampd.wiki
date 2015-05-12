* If it does not exist, add the following to `Berksfile`:

```
cookbook "vampd-developer", git: "https://github.com/vampd/vampd-developer", branch: "master"
```

* Add the following to `roles/base.json`

```
"recipe[vampd-developer::copy]",
```

* If it does not exist, add a role to your roles folder called vampd_dev.json with 
the following content.

```
{
  "name": "vampd-developer",
  "description": "The base role that gets added to every machine.",
  "chef_type": "role",
  "json_class": "Chef::Role",
  "default_attributes": {},
  "override_attributes": {
    "vampd_developer": {
      "copy": {
        "/vagrant/.gitconfig": ["/root/.gitconfig", "/home/vagrant/.gitconfig"]
      },
    }
  }
}
```

* Add your `.gitconfig` to your vagrant directory. It is shared on the virtual machine at `/vagrant`

* Delete `Berksfile.lock`

* Reprovision your machine.