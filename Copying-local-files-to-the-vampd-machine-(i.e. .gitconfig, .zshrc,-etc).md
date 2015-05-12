1. If it does not exist, add the following to `Berksfile`:

```
cookbook "vampd-developer", git: "https://github.com/vampd/vampd-developer", branch: "master"
```

1. Add the following to `roles/base.json`

```
"recipe[vampd-developer::copy]",
```

1.  If it does not exist, add a role to your roles folder called vampd_dev.json with 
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

1. Add your `.gitconfig` to your vagrant directory. It is shared on the virtual machine at `/vagrant`

1. Delete `Berksfile.lock`

1. Reprovision your machine.