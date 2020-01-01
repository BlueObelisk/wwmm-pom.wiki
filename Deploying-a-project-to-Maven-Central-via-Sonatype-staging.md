The following is a guide on how to deploy Maven artifact to Maven Central. It assumes a Linux OS, and is based upon an example deployment of wwmm-pom, but is applicable for most of the [BlueObelisk](https://github.com/BlueObelisk) Maven projects.

1) Create a GPG key
```bash
gpg --full-generate-key --pinentry-mode=loopback
```

2) Submit the output of the following command to http://keyserver.ubuntu.com/
```bash
gpg --armor --export <key identifier>
```

3) Create a OSSRA/JIRA account, see [here](http://central.sonatype.org/pages/ossrh-guide.html).
    
4) File a JIRA ticket for the [new project](https://issues.sonatype.org/secure/CreateIssue.jspa?issuetype=21&pid=10134). This is only needed for a new project; deploying updates to an existing project does not need this.
    

5) Ensure the following is in your ~/.m2/settings.xml:
```xml
<settings>
  ...
  <servers>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
  </servers>
  ...
</settings>
```

5) Build, package and sign:
```bash 
mvn release:prepare -DautoVersionSubmodules=true -DreleaseVersion=6 -DdevelopmentVersion=7-SNAPSHOT

<enter GPG password>

```
6) Upload it to oss.sontatype.org
```bash
mvn release:perform -DconnectionUrl=scm:git:https://github.com/BlueObelisk/wwmm-pom -Dtag=wwmm-parent-6
```

6b) If this fails (which it can), checkout the release tag for that version and use the following
```bash
mvn verify gpg:sign  install:install deploy:deploy
```
7) Log in to https://oss.sonatype.org with your OSSRA/JIRA details.

8) Go to “Staging Repositories” on the left, and close the project. A series of [checks](https://central.sonatype.org/pages/requirements.html) will be performed.

9) If all goes OK, Release the project and it should [appear](https://search.maven.org/artifact/uk.ac.cam.ch.wwmm/wwmm-parent) a few hours later.

### Refs
http://maven.apache.org/guides/mini/guide-central-repository-upload.html

https://docs.sonatype.org/display/Repository/Choosing+your+Coordinates

https://central.sonatype.org/pages/ossrh-guide.html

https://central.sonatype.org/pages/releasing-the-deployment.html
