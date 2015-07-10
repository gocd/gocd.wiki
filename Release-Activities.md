These are the release activities to be performed when releasing Go
## Review - Zabil/Jyoti
- [ ] Review pull requests for this milestone and take a call on testing.-- done. zenhub boards "ready for QA" has the things pending to be tested.

## Sanity Testing
- [ ] On supported browsers - Zabil
- [ ] On supported platforms (part of installer testing)

## Installers 
- [ ] Sign mac installers and testing - Ali/Pooja 
- [ ] Windows and zip installers - Srinivas
- [ ] Linux (rpm/debian) installers - Ali/Pooja
- [ ] Check Solaris installers -- Aravind
- [ ] Upload installers onto bintray - Ketan/Juhi
- [ ] Mark the RC candidate/experimental build, as the supported build build (with green tick mark). Edit the file `http://download.go.cd/local/releases.json` on the download server and change `release_type` from `experimental` to `supported`. - Ketan/Juhi

## API - Srinivas

- [ ] Publish new plugin-api.jar and update plugin java docs.

## Website and Docs - Ketan/Juhi

- [ ] Small banner on http://go.cd website announcing the release (this would be removed after few days).
- [ ] Upload documentation pdf to http://go.cd, change the current to point to the latest documentation. Update `www.go.cd/documentation/user/current/` to point to latest version.
- [ ] Create/update release notes on http://www.go.cd/releases/.

## Publicise - Zabil/Jyoti

- [ ] Send mail to Google groups - {go-cd,go-cd-dev}@googlegroups.com.
- [ ] Update Blog on http://go.cd/blog.html to mention new release.
- [ ] Send tweets. - Sam and Ken
- [ ] Update Announcements, Go knowledge base on http://support.thoughtworks.com.

## Commercial stuff - Zabil/Jyoti

- [ ] Bump versions for BC and PG jars.
- [ ] Push BC and PG documentation to thoughtworks.com, if required.
- [ ] Push BC and PG jars to the download server (send over link to the relevant people).

## Post release - Zabil

- [ ] Bump versions to 15.3. Edit `buildfile` to bump version numbers and run `./bn cruise:update_versions`
- [ ] Tag Github with 15.3