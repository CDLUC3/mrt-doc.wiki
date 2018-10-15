# JDK 11 Roadmap

## Draft proposal

### Qualification process

(All steps except phase 1 step 1 to be repeated for each project.)

[![JDK 11 Qualification Process](images/merritt-jdk-11-qualification-1440.png)](images/src/merritt-jdk-11-qualification.pdf)

##### Phase 1: building Java 8 source/bytecode with JDK 11

1. Developer installs JDK locally.
2. Developer creates JDK qualification branch.
3. Developer enables Travis build and commits `travis.yml` file,
   configuring Travis to build (unmodified) code against both JDK 8 and JDK
   11 (both JDKs in order to distinguish Travis set up issues from JDK 11
   issues).
   - note that for builds with internal dependencies (everything except
     mrt-core2?) we will need to solve the problem of Travis access to
     those dependencies. A few options:
     - make our Nexus repository accessible to Travis, with credentials in
       [Travis encrypted
       values](https://docs.travis-ci.com/user/encryption-keys/)
     - use Travis to upload the upstream build artifacts to
       [S3](https://docs.travis-ci.com/user/uploading-artifacts/), and
       modifying the Travis build to pull those artifacts into its local `~/.m2`
     - just putting our (public) artifacts on [Maven Central](https://maven.apache.org/repository/guide-central-repository-upload.html)
       and/or [Bintray](https://jfrog.com/knowledge-base/how-do-i-upload-my-stuff-to-bintray/)
   - private config repos present a similar problem (probably also solvable
     with Travis encrypted values in one way or another)
4. Travis builds current (Java 8) source with JDK 11 compiler
5. Developer investigates and fixes any JDK 11 build failures
6. Travis builds fixed code
7. Developer confirms clean build of current (Java 8) source on both JDK 8 and JDK 11
8. Developer merges any JDK 11 fixes back to `master`
   - 8a (optional): if the developer has any concerns about the fixes that require
     manual testing, at this point we could build the (fixed, but still Java 8) code
     on `master` with our existing Jenkins configuration, and deploy it to a service
     host for testing

##### Phase 2: building Java 11 source and bytecode

1. (from Phase 1) Developer merges any JDK 11 fixes back to `master`. Then,
   on the qualification branch:
2. Developer sets compiler target bytecode level to Java 11 in POM file
3. Developer sets compiler source language level to Java 11 in POM file
4. Developer removes Java 8 config from Travis build
5. Developer commits changes to JDK 11 qualification branch
6. Travis builds the updated source on JDK 11
7. Developer investigates and fixes any build failures at Java 11 language level or
   with Java 11 bytecode
8. Developer merges Java 11 POM changes, Travis config, and fixes back to `master`.

### Build / Deployment / Confirmation Process

(All steps except step 2 to be repeated for each project. Also, realistically, many steps
will be repeated as we work through the process.)

[![JDK 11 Build & Deployment Process](images/merritt-jdk-11-build-deploy-1440.png)](images/src/merritt-jdk-11-build-deploy.pdf)

1. (from above) Developer qualifies JDK 11 build on Travis.
2. Ops installs JDK 11 on the Jenkins build server.
   - note: this should be _in parallel_ with JDK 8. We're not ready to take JDK 8 off the
     Jenkins server till all services are fully migrated to JDK 11 and we're confident we
     won't need to do any bug fix releases against Java 8.
3. Developer configures Jenkins to use JDK 11 to build the project.
4. (from above) Developer merges Java 11 POM changes, Travis config, and fixes back to `master`.
5. Developer configures service to run on JRE 11.
   - this may or may not be necessary, it depends on how we install/configure things
     on the service hosts. However, it would be safest if rather than depending on deleting
     all JREs except the one we want, we can affirmatively select the JRE we want to run on.
     That puts us in a much better position if we need to temporarily roll back to Java 8.
6. Developer configures Jenkins to set version number, including build number, in POM (see e.g.
   "[Maven Release Plugin: Dead and Buried](https://axelfontaine.com/blog/dead-burried.html)"
   by Axel Fontaine) at build time
   - POMs in GitHub, & on developer desktops, always use SNAPSHOT revisions
7. Jenkins builds the service with JDK 11, at the Java 11 language and bytecode level
8. Jenkins tags the release on GitHub
   - note: this isn't committing any code, just tagging the source code
     revision that produced the build with the same version and build
     number we set in the POM in step 6. The POM on GitHub still uses a
     SNAPSHOT revision.
9. Steps 6 and 8 allow a version w/Jenkins build number to be traceable to a particular Maven
   configuration, as well as the Jenkins build history itself (this will be important later)
10. Ops installs JRE 11 on the service host.
    - again, ideally, this would be in parallel with JDK 8, not replacing it; see above
      under step 5.
11. Developer or Ops deploys the Jenkins build to the service host.
12. The service is running on Java 11. &#127881;
    - &#129300; except, we can't prove it, at least not easily
    - anybody (Jim, David M., Perry, Marisa) should be able to confirm the run-time configuration
      of each service, in a consistent and documented way
13. Developer adds a new feature to the service: a runtime environment report, giving the
    runtime Java version, Tomcat version, and anything else we think appropriate (e.g.
    environment variables, though that might require some filtering if we keep any secrets there)
    - accessible via web / curl (unless we can think of something even easier)
    - human and machine-readable
14. Developer or ops _confirms_ we're running on Java 11. &#127881;
    - &#129300; however, we still can't be sure that we were
      - built on JDK 11
      - at Java 11 language level
      - as Java 11 bytecode
      - with (internal) dependencies _also_ built on JDK 11, etc.
15. Developer adds another new feature to the service (or an addition to the runtime environment
    report above): a build-time environment report, giving (at minimum) the version number, including
    build number
    - if we can get the compiler version, language & bytecode level, etc. into the report, so much
      the better
16. Developer or ops confirms version number / build number
17. Developer or ops checks build number against Jenkins config to get compiler version, language
    level etc, confirming we're not only running on Java 11, but built on Java 11; the Java 11 migration
    for this service is officially done.
18. &#127881;&#127882;&#127880;&#127867;&#127829;&#127874;&#127870;&#129347;:bangbang:

