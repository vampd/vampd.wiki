There will invariably be issues when spinning up a new site, because deploying a drupal site, installing it, importing a db, or just running an update is an intensive process. With that though, it is important to learn how to trouble shoot with vagrant and chef. 

### The most important thing to do: Read.
Reading is not a difficult thing to do for most of us, you are doing it right now, but the log messages that are produced by vampd/chef take time to learn how to read. For example, what error is important and which one pertains to my site. 

Here is a typical issue you might find: 
![](http://content.screencast.com/users/Tim_Whitney/folders/Jing/media/fdac2a85-af33-40fd-8fba-d8d6da1b5f8b/00000009.png)

The **red text** is telling you where the issue is coming from. 

**NoMethodError** is telling you what the actual ruby issue is. This says that there is an empty hash where data is expected. 

**Cookbook Trace:** is describing where in the cookbook it is coming from. Also, only important if you are debugging the cookbook 

**Relevant File Content:** This is **important**! While this looks like a bunch of ruby code that has just been vomited on the screen, it is actually just parsing the json file and describing what the cookbook is looking for. For example, here it is saying that in your json, a path is expected for your docroot, empty is not acceptable. 

To resolve this issue, go into chef/roles/ and edit the json file with a missing docroot, and add it. 

##Common issues
###Pathing
A common issue that we see is pathing. Check your paths to make  sure the file exists where you are calling it. Often it is just a word or character off and will cause quite the headache.
 