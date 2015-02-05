There will invariably be issues when spinning up a new site because deploying a Drupal site, installing it, importing a database, or just running an update is an intensive process. With that though, it is important to learn how to troubleshoot with Vagrant and Chef. 

### The most important thing to do: Read.
Reading is not a difficult thing to do for most of us. Exhibit A: you are doing it right now. However, the log messages that are produced by vampd/Chef take time to learn how to read. For example, what errors are important and which ones pertain to my site. 

Here is a typical issue you might find: 
![](http://content.screencast.com/users/Tim_Whitney/folders/Jing/media/fdac2a85-af33-40fd-8fba-d8d6da1b5f8b/00000009.png)

The **red text** is telling you where the issue is coming from. 

**NoMethodError** is telling you what the actual ruby issue is. This says that there is an empty hash where data is expected. 

**Cookbook Trace:** is describing where in the cookbook it is coming from. This is generally only important if you are debugging the cookbook.

**Relevant File Content:** This is **important**! While this looks like a bunch of ruby code that has just been dumped to the screen, it is actually just parsing the JSON file and describing what the cookbook is looking for. For example, here it is saying that in your JSON, a path is expected for your `docroot`, and that empty is not acceptable. 

To resolve this issue, go into `chef/roles` and edit the JSON file with the missing docroot, and add it accordingly. 

##Common issues
###Pathing
A common issue that we see is pathing. Check your paths to make  sure the file exists where you are calling it. Often it is just a word or character off and will cause quite the headache.

When using a Windows host, replace paths containing backslashes (`\`) with forward slashes (`/`). This keeps paths consistent between the host and guest operating systems.

###"Permission denied @ rb_sysopen" / "It appears that you are not using the ChefDK"
If your box fails to provision with a bunch of red text and the above messages, the fix is here:

https://github.com/berkshelf/vagrant-berkshelf/issues/237#issuecomment-65250551

Basically, edit /opt/chefdk/embedded/apps/berkshelf/lib/berkshelf/berksfile.rb and add an exclusion for .git to the FileSyncer.sync line so it reads:

    FileSyncer.sync(scratch, destination, exclude: ['**/metadata.rb', '**/.git'])


###"Shared folders that Chef requires are missing on the virtual machine."

If your box fails to provision with the above message, it appears to be a bug in Vagrant:

https://github.com/mitchellh/vagrant/issues/5199

The work-around, from your vampd directory:

    rm .vagrant/machines/drupaldev/virtualbox/synced_folders
    vagrant reload --provision