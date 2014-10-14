Whether you are a one person team or a 20+ person team it is important to have a standard development practice. After having worked at many shops, the VAMPD team noticed an inherent problem in the dev process from one company to another, and it is that it is never the same. There are very large issues with this, namely onboarding people takes time and everywhere a developer goes a new system is necessary to learn. 

Through the course of brutal trial and error, and from community examples, we feel we have formed what we can call a standard dev process for Drupal, it does not rely on chef, vampd, or any time of virtualization/provisioner/automation/magic on the server side but it does rely on solid reusable code from environment to environment. 

The dev process changes depending on whether the project is a new build or an existing build.

##New builds

For new builds, we recommend using install profiles. The benefit of an install profile is that you can enable all your modules, features and even run migrations on install. This allows for a site to be completely set up and reproducible on every person's machine. 

An example of how we utilized install profiles recently while doing very templated brochure sites that change slightly is by making a common profile `template_profile` and then having this enable a `template_profile` module that was located in `sites/all/modules`. This allowed each site to maintain many of the same features, base theme, etc, while also having the ability to branch out and become its own site. This is important because now when each template site is ready to launch, we are able to install the profile from it's specific git repo, knowing the specific theme will take and no other instructions are needed to update the content.

One of the biggest tools that is crucial for New/Old Builds is [Features](http://drupal.org/projects/features). Features allows you to use a GUI interface to capture site config and see if site config has changed from a stored code base. This allows capturing reproducible code much easier than having to train people how to create content types, write field groups or use some backward code to get an entity to import. 

So once you capture all your site settings into features, you can then enable the features automatically using the profile.

**Drush Make:** Drush make is a way to create a Drupal site using small config files. It allows for you to keep a repo light and not store what is stored elsewhere. It is also, nice because updating modules, if using chef, is as simple as changing one of the numbers and re-provisioning. 

##Old Builds

coming soon. 
