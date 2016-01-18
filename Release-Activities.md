These are the release activities to be performed when releasing Go. 

**WARNING**: Use this page as a "template", create a new issue with the contents of this page and do not alter this unless you're adding/removing item(s).

## Review
- [ ] Review pull requests for this milestone and take a call on testing.

## Sanity Testing
- [ ] On supported browsers
- [ ] On supported platforms (part of installer testing)

## Installers
- [ ] Sign mac installers
- [ ] Test signed Mac installers
- [ ] Zip installers
- [ ] Windows installers
- [ ] Linux (rpm/debian) installers
- [ ] Check Solaris installers
- [ ] Upload installers onto bintray
- [ ] Mark the RC candidate/experimental build, as the supported build build (with green tick mark). Edit the file `http://download.go.cd/local/releases.json` on the download server and change `release_type` from `experimental` to `supported`.

    This should do:

        curl -s https://download.go.cd/local/releases.json | jq 'map(select(.version == "15.2.0-2246") | .release_type = "supported") + map(select(.version != "15.2.0-2246"))'

    We should put it in the pipeline that uploads installers to bintray.
- [ ] Update docker instances
## API

- [ ] Publish new plugin-api.jar and update plugin java docs.

## Website and Docs

- [ ] Small banner on http://go.cd website announcing the release (this would be removed after few days).
- [ ] ~~Upload documentation pdf to http://go.cd, change the current to point to the latest documentation.~~ (Building this is a PITA)
- [ ] Update `www.go.cd/documentation/user/current/` to point to latest version
- [ ] Create/update release notes on http://www.go.cd/releases/.
- [ ] Update the file https://update.go.cd/channels/supported/latest.json based on https://update.go.cd/channels/experimental/latest-VERSION.json
- [ ] Update api.go.cd's "current" to point to latest version.

## Publicize

- [ ] Send mail to Google groups - {go-cd,go-cd-dev}@googlegroups.com.
- [ ] Send tweets. - Sam and Ken

## Commercial stuff

- [ ] Bump versions for BC and PG jars.
- [ ] Push BC and PG documentation to thoughtworks.com, if required.
- [ ] Push BC and PG jars to the download server (send over link to the relevant people).

## Post release

- [ ] Tag version in repository
- [ ] Bump versions to next release. Edit `buildfile` to bump version numbers and run `./bn cruise:update_versions`
- [ ] Close the related [milestone](https://github.com/gocd/gocd/milestones)
- [ ] Update all `GO_VERSION` in cruise-config.xml file on build.go.cd