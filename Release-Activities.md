**WARNING**: Use this page as a "template", create a new issue with the contents of this page and do not alter this unless you're adding/removing item(s).

These are the release activities to be performed when releasing Go. 

These are the release activities to be performed when releasing GoCD. 

## Pre-Release
- [ ] Notify Louda (lpena@thoughtworks.com) of the upcoming release.  
      This needs to be done at least a day or two before the release. We need to draft a release email.

## Review
- [ ] Review pull requests for this milestone and take a call on testing.
- [ ] Review issues of this milestone, close those fixed and tested. Move those yet to be fixed

## Sanity Testing
- [ ] On supported browsers

## Publish GoCD.
(**NOTE:** Publishing stable release will draft a github release, resulting in sending an email about the github-release to the community who are watching/subscribed to [gocd/gocd](https://github.com/gocd/gocd). Hence we should make sure that the current release notes are available at www.gocd.org/releases before drafting a release.)

- [ ] Deploy release notes for current release on www.gocd.org. Make sure those are available at www.gocd.org/releases. 
- [ ] Kick off **PublishStableRelease** pipeline. This should trigger some downstream pipelines for websites, amis, docker, chocolatey etc.
    **NOTE:** Trigger `PublishStableRelease` pipeline with options, specifying `REALLY_REALLY_UPLOAD` environment variable with value `YES_I_REALLY_REALLY_WANT_TO_UPLOAD`.

## API
- [ ] Check new plugin-api.jar and update plugin java docs.

## Website and Docs

- [ ] Update various doc sites's `/current` and create a release branch. 

This is done by **bump_up_docs_version**. Trigger `bump_up_docs_version` pipeline with options and specify `NEXT_VERSION` and `PREVIOUS_VERSION` environment variables.

  - [ ] docs.go.cd
  - [ ] developer.go.cd
  - [ ] api.go.cd
  - [ ] plugin-api.go.cd
  - [ ] add release version in https://github.com/gocd/docs.go.cd/blob/master/build.gocd.groovy#L82
      - **Note:** *_Must automate this step_*

**NOTE:** Please verify whether versions are bumped up on all the websites and pipelines for the same are created on build.gocd.org

## Cloud images and installers 
**NOTE**: Trigger pipeline `publish-cloud-based-artifacts` with options, specifying `version` and `revision` environment variables and in materials pick appropriate instance of `publishStableRelease`.

- [ ] Docker
  - [ ] server images
  - [ ] agent images
- [ ] amazon AMIs
  - [ ] server AMIs
  - [ ] demo AMI
- [ ] chocolatey
  - [ ] GoCD agent installer
  - [ ] GoCD server installer

## Helm Chart
- [ ] Send a PR to https://github.com/kubernetes/charts to bump up the app version.
  **NOTE:**  Trigger `upgrade-helm-chart-version` pipeline with options and specify `GOCD_CURRENT_VERSION` (the previous version of GoCD) and `GOCD_VERSION_TO_RELEASE` (the new version to deploy).
 

## Commercial stuff

- [ ] Bump versions for BC and PG jars.
- [ ] Push BC and PG documentation to thoughtworks.com, if required.
- [ ] Push BC and PG jars to the extensions app



## Publicize (Last activity in the release)
- [ ] Send mail to Google groups - {go-cd,go-cd-dev}@googlegroups.com.

## Post release

**post-release-github-activities pipeline for the first two tasks**

- [ ] Tag version in repository
- [ ] Create a github release
- [ ] Create a new milestone and set the due date.
- [ ] Create a new project wall for next release:
  1. Go to: https://github.com/gocd/gocd/projects/new
  2. Set the `Project board name` to the next GoCD release version.
  3. Set `Basic Kanban` as the project template.
  4. Hit `Create Project`.
  5. Upon project creation: Create a new column for `QA Done`
- [ ] Update `build.gradle` file to next revision
- [ ] update go-plugins build.gradle - https://github.com/gocd/go-plugins/blob/master/build.gradle
- [ ] Close the related [milestone](https://github.com/gocd/gocd/milestones) and [project](https://github.com/gocd/gocd/projects)
- [ ] Update all `GO_VERSION` in cruise-config.xml file on build.go.cd 
- [ ] Update `PREVIOUS_VERSION` to be the version just released in the cruise-config.xml file on build.go.cd
- [ ] Check if other plugins in https://github.com/gocd-contrib or https://github.com/go-plugins need a new version to be released
- [ ] Update full description on all relevant dockerhub repos in gocd organization - **taken care of by the publish-cloud-based-artifacts pipeline.**