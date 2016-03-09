These are the release activities to be performed when releasing Go. 

**WARNING**: Use this page as a "template", create a new issue with the contents of this page and do not alter this unless you're adding/removing item(s).

These are the release activities to be performed when releasing Go. 

## Review
- [ ] Review pull requests for this milestone and take a call on testing.

## Sanity Testing
- [ ] On supported browsers
- [ ] On supported platforms (part of installer testing)

## Instance updates
- [ ] Update docker instances

## API
- [ ] Check new plugin-api.jar and update plugin java docs.

## Website and Docs

- [ ] Small banner on http://go.cd website announcing the release (this would be removed after few days).
- [ ] Update `www.go.cd/documentation/user/current/` to point to latest version
- [ ] Update `www.go.cd/documentation/developer/current/` to point to latest version
- [ ] Create/update release notes on http://www.go.cd/releases/.
- [ ] Update api.go.cd's "current" to point to latest version.

## Publicize

- [ ] Send mail to Google groups - {go-cd,go-cd-dev}@googlegroups.com.
- [ ] Send tweets. - Jen and Ken

## Commercial stuff

- [ ] Bump versions for BC and PG jars.
- [ ] Push BC and PG documentation to thoughtworks.com, if required.
- [ ] Push BC and PG jars to the download server (send over link to the relevant people).

## Post release

- [ ] Tag version in repository
- [ ] Create a github release
- [ ] Bump versions to next release. Edit `buildfile` to bump version numbers and run `./bn cruise:update_versions`
- [ ] Close the related [milestone](https://github.com/gocd/gocd/milestones)
- [ ] Update all `GO_VERSION` in cruise-config.xml file on build.go.cd