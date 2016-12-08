## New features

### UI Refresh

The entire application has been refreshed to a newer flat look. You may notice a few things are not aligned properly. Please log an issue on [GitHub](https://github.com/gocd/gocd/issues) to give us feedback.

### Agents Page

This is a new page for managing agents, which is more light weight and snappier than the existing agents page. The old page is still available, should you see an issue with the new page. We encourage you to log an issue on [GitHub](https://github.com/gocd/gocd/issues) to give us feedback.

> ![Agents Page](https://raw.githubusercontent.com/wiki/gocd/gocd/release-notes-16.12/agents-page.png)

### Elastic Agents

Elastic agents is now a fully supported feature in GoCD.

To be able to use elastic agents, you should install an existing [elastic-agent plugin](https://www.go.cd/plugins), or [write your own](https://plugin-api.go.cd/current/elastic-agents). Once the plugin is installed you must configure an "elastic agent profile" that you can associate with the jobs that require elastic agents.

> **Elastic Agent Profile**: Elastic agent profiles are used to describe the configuration of your elastic agent instance. For example, for an AWS plugin that manages EC2 instances, your profile may contain configuration about to the AMI ID, the instance type, region and availability zones to run a particular type of job.

#### Configuring your jobs to use elastic-agents

- Select "Elastic Agent Profiles" from the "Admin" menu to create a profile for your agent instance.

> ![Elastic Agent Profiles menu](https://raw.githubusercontent.com/wiki/gocd/gocd/release-notes-16.12/admin-menu.png)

- Then create a new elastic agent profile.

> ![Create Elastic Agent profile](https://raw.githubusercontent.com/wiki/gocd/gocd/release-notes-16.12/elastic-profiles-add-new.png)

- Then associate your profile with a job of your choice.

> ![Associate Profile With Job](https://raw.githubusercontent.com/wiki/gocd/gocd/release-notes-16.12/associate-with-job.png)

- When you trigger the particular job — it will run on an elastic agent matching the profile of your choice.

### TFS Upgrade

We have upgraded to [TEE](https://github.com/Microsoft/team-explorer-everywhere) SDK 14.0.3. Users will now be able to use GoCD with TFS 2012, 2013, 2015 and [Visual Studio Team Services](https://www.visualstudio.com/team-services/). Please file an issue if you're having issues connecting to TFS repositories. 

### Pipeline Edit Link

Users can now directly navigate to the pipeline settings page from the stage and job detail page.


## API Enhancements

* [`8952af2`](https://www.github.com/gocd/gocd/commit/8952af2168feca77c1e2115d0300ae1e521fa5ff) [API] (https://api.go.cd/current/#packages) to manage Packages.

* [`e599a23`] (https://github.com/gocd/gocd/commit/e599a230697f26ad51596d50c7d38ec851aa00c6) [API] (https://api.go.cd/current/#package-repositories) to manage package repositories.

* [`9aabf48`](https://github.com/gocd/gocd/commit/9aabf482c593a3b54ceac05aac8b6a3ba1d4889c) Introduce API V2 of [Plugin Info](https://api.go.cd/current/#plugin-info) to provide complete metadata for plugin type 'package-repository'.

## Other Improvements

* [`fddc9fe`](https://github.com/gocd/gocd/commit/fddc9fe2187a87720c0bb2a222af95d7029312c2) Improve performance of downloading of agent jars.

  This helps reduce load on the server when a server upgrade causes all agents to download the agent jars.

* [`5387e21`](https://github.com/gocd/gocd/commit/5387e2171ff4bd9aff68d3649f1e3ad5b13b44d5) Handling cleanup of agent and launcher jars from previous version of agent during an upgrade ([#2789](https://github.com/gocd/gocd/issues/2789))

* [`b97b635`] (https://github.com/gocd/gocd/commit/b97b6359ea4cbbab6a6a396c5d6a62a8fe3cc5b4) Generate additional windows installers to be able to package 32 bit and 64 bit jre.

## Bug Fixes

* [`b34da2d`](https://github.com/gocd/gocd/commit/b34da2d28d6d0ba4e5d36a0a2d314e67b25d41a7) Bug fixes to ensure that `git gc` on the config repository works as expected.
* [`a34c6dc`](https://github.com/gocd/gocd/commit/a34c6dcc4dd3c5869b72e976af70779536511b07) Allow dots in the repository and package id. ([#2844](https://github.com/gocd/gocd/issues/2844))
* Miscellaneous fixes to the new quick edit and agents pages.

## Library upgrades

* [`4aa1c56`] (https://www.github.com/gocd/gocd/commit/4aa1c562e6c055bf18a32df87e4d54be3f267c21) Bump JRuby to 1.7.26 from 1.7.11.
* [`f4bce94`] (https://www.github.com/gocd/gocd/commit/f4bce94a14e088caf7baf6dd9979cf69e0681146) Upgrading Jgit to 4.5.0.201609210915-r.

## Breaking changes

- [`5052154`](https://github.com/gocd/gocd/commit/5052154a4fed53d884d40b0114b9efc06b20434f) Removed Pipeline Config API V1. This API was deprecated since 16.7 and has been replaced with version 3. Version 3 of the API is available, and users are encouraged to use it.

- Microsoft Internet Explorer versions older than 11 are no longer supported. Please use IE 11 or higher. [Microsoft Edge](https://www.microsoft.com/en-in/windows/microsoft-edge) is recommended

## Deprecations

Features that become superseded or irrelevant become *deprecated*, and are scheduled to be removed in some timeframe.

The following features have been deprecated, along with the timeframe when they will be removed.

- We shall be stopping support for git versions older than 1.9 in three months time (Feb 2017). Users are recommended to upgrade git on the GoCD server and agents (if git is used as a material). We are aware that the linux distributions have an older version of git installed by default. Please refer to [this](https://www.softwarecollections.org/en/scls/rhscl/git19/) and/or [this](http://askubuntu.com/questions/571549/git-1-7-9-5-upgrade-to-current-release-of-git-2-x-on-ubuntu-12-04/571633#571633) to upgrade git.  

- As of release 16.12, the [OpenSocial gadgets](https://en.wikipedia.org/wiki/OpenSocial) have been deprecated. This feature will be removed in 17.1 (scheduled to be released in Jan 2017). This has been done for a few of reasons —
  (a) there's not enough evidence of many users using this feature in a way that'll impact their usage of GoCD
  (b) the underlying implementation framework ([Apache Shindig](https://shindig.apache.org/)) hasn't been maintained for quite some time and contain several security vulnerabilities
- As of release 16.12, version 1 of the [Plugin Info API] (https://api.go.cd/current/#get-all-plugin-info) is deprecated. This version of the API will be removed in 17.2 release (scheduled to be released in Feb 2017). Version 2 of the API is available, and users are encouraged to use it.
- As of release 16.11, version 1 of the [Templates API](https://api.go.cd/current/#template-config) is deprecated. This version of the API will be removed in 17.1 release (scheduled to be released in Jan 2017). Version 2 of the API is available, and users are encouraged to use it.
- As of release 16.12, version 2 and version 3 of the [Agents API](https://api.go.cd/current/#agents) is deprecated. Version 2 of Agents API was introduced in 15.3.0 and version 3 of the API was introduced in 16.8. These versions of the API will be removed in 17.1 release (scheduled to be released in Jan 2017). Version 4 of this API is backward compatible, and users are encouraged to use it.
- As of release 16.5, Java 7 support was deprecated. Java 7 support will be removed in 17.1 release (scheduled to be released in January 2017). GoCD works great with Java 8, and users are encouraged to use it.
- As of release 16.12, version 2 of the [Pipeline Config API](https://api.go.cd/current/#pipeline-config) is deprecated. This version of the API will be removed in 17.2 release (scheduled to be released in Feb 2017). Version 3 of this API is backward compatible, and users are encouraged to use it.
- As of release 16.7, Java API based Go Plugins have been deprecated. Support for running these plugins will be removed in 17.1 (scheduled to be released in January 2017). Plugin developers are encouraged to upgrade their plugins to use [JSON message based plugin API.](https://plugin-api.go.cd/current/tasks) to build plugins.

    Below is the list of plugins that will stop working in 17.1.

    ##### Package plugins

    -   [Maven (Nexus) repository poller](https://github.com/aresok/go-maven-poller)
    -   [Docker Registry Poller - 1](https://github.com/hammerdr/go-docker-registry-poller)
    -   [Docker Registry Poller - 2](https://github.com/decoomanj/gocd-docker-material-poller)
    -   [Puppet Forge repository poller](https://github.com/drrb/go-puppet-forge-poller)
    -   [Debian repository poller](https://github.com/gocd-contrib/deb-repo-poller)
    -   [Cloud Foundry poller](https://github.com/Sounie/springer-gocd-cloudfoundry-plugin/blob/master/README.md)
    -   [Nuget repository poller](https://github.com/ThoughtWorksInc/go-nuget-poller-plugin/)
    -   [Generic Artifactory poller](https://github.com/varchev/go-generic-artifactory-poller)
    -   [NPM repository poller](https://github.com/varchev/go-npm-poller)

    ##### Task plugins

    -   [MSBuild Task](https://github.com/akanyer/gocd-msbuild-taskplugin/blob/master/README.md)
    -   [XUnit Converter](https://github.com/gocd-contrib/xunit-converter-task)
    -   [Publish to S3](https://github.com/indix-eng/gocd-s3-artifacts)
    -   [Fetch from S3](https://github.com/indix-eng/gocd-s3-artifacts)
    -   [Powershell Task](https://github.com/manojlds/gocd-powershell-runner/blob/master/README.md)
    -   [RapidDeploy Package Builder](https://github.com/MidVision/go-rapiddeploy/wiki#rapiddeploy-package-repository-plugin)
    -   [RapidDeploy Job Runner](https://github.com/MidVision/go-rapiddeploy/wiki#rapiddeploy-job-runner-task-plugin)
    -   [Maven Task Plugin](https://github.com/ruckc/gocd-maven-plugin)
    -   [Publish to Artifactory](https://github.com/tusharm/go-artifactory-plugin)

    ##### Task plugins

    -   [MSBuild Task](https://github.com/akanyer/gocd-msbuild-taskplugin/blob/master/README.md)
    -   [XUnit Converter](https://github.com/gocd-contrib/xunit-converter-task)
    -   [Publish to S3](https://github.com/indix-eng/gocd-s3-artifacts)
    -   [Fetch from S3](https://github.com/indix-eng/gocd-s3-artifacts)
    -   [Powershell Task](https://github.com/manojlds/gocd-powershell-runner/blob/master/README.md)
    -   [RapidDeploy Package Builder](https://github.com/MidVision/go-rapiddeploy/wiki#rapiddeploy-package-repository-plugin)
    -   [RapidDeploy Job Runner](https://github.com/MidVision/go-rapiddeploy/wiki#rapiddeploy-job-runner-task-plugin)
    -   [Maven Task Plugin](https://github.com/ruckc/gocd-maven-plugin)
    -   [Publish to Artifactory](https://github.com/tusharm/go-artifactory-plugin)
