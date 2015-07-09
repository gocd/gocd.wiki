These are the release activities to be performed when releasing Go

- Small banner on http://go.cd website announcing the release (this would be removed after few days)
- Mark the RC candidate/experimental build, as the supported build build (with green tick mark). Edit the file `http://download.go.cd/local/releases.json` on the download server and change `release_type` from `experimental` to `supported`.
- Update Announcements, Go knowledge base on http://support.thoughtworks.com
- Upload installers onto bintray.
- Sign mac installers
- Generate solaris installers
- Upload documentation pdf to http://go.cd, change the current to point to the latest documentation – Ali
- Create/update release notes on http://www.go.cd/releases/

Publicise - 

- Send mail to Google groups - {go-cd,go-cd-dev}@googlegroups.com
- Update Blog on http://go.cd/blog.html to mention new release
- Send tweets

Commercial stuff -

- Push BC and postgres documentation to thoughtworks.com if applicable
- Push PG and HA jars to the download server (send over link to the relevant people)
