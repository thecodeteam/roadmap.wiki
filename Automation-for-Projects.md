# Purpose
Finding automation for relevant Open Source technology that the {code} team has worked on should be innate for Github users.  This means that in addition to listing projects in [emccode.github.io](https://emccode.github.io) we also must consolidate this information under a repo focused on a specific tool.  For example, someone looking for anything Vagrant related should look no further than the `/vagrant` repo.  See the following guidelines for the basis on how to decide where automation goes.

# Guidelines
- What type of automation should exist
 - Under the {code} repos?
   - Shows functionality from a {code} blog post or video
    - Does not include continuous integration requirements
 - A project repo?
   - Should always point to proper repo where demo is
- What deserves a dedicated repo? 
 - Can use continuous integration
 - Directly to config mgmt saas portal through Github should be in their own repo, ie. configtool-project
- Examples 
 - /puppet-scaleio
 - /ansible-scaleio
 - /vagrant
 - /compose
 - /docker