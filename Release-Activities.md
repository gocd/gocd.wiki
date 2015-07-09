These are the release activities to be performed when releasing Go
## Review
- Review pull requests for this milestone and take a call on testing.

## Installers 

- Mark the RC candidate/experimental build, as the supported build build (with green tick mark). Edit the file `http://download.go.cd/local/releases.json` on the download server and change `release_type` from `experimental` to `supported`.
- Upload installers onto bintray.
- Sign mac installers.
- Generate solaris installers.
- Test upgrade of versions

## API

- Publish new plugin-api.jar and update plugin java docs.

## Website and Docs

- Small banner on http://go.cd website announcing the release (this would be removed after few days).
- Upload documentation pdf to http://go.cd, change the current to point to the latest documentation. Update `www.go.cd/documentation/user/current/` to point to latest version.
- Create/update release notes on http://www.go.cd/releases/.

## Publicise

- Send mail to Google groups - {go-cd,go-cd-dev}@googlegroups.com.
- Update Blog on http://go.cd/blog.html to mention new release.
- Send tweets.
- Update Announcements, Go knowledge base on http://support.thoughtworks.com.

## Commercial stuff

- Bump versions for BC and PG jars.
- Push BC and PG documentation to thoughtworks.com, if required.
- Push BC and PG jars to the download server (send over link to the relevant people).

## Post release

- Bump versions to 15.3. Edit `buildfile` to bump version numbers and run `./bn cruise:update_versions`.