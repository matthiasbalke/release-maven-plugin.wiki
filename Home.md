# flaws of maven-release-plugin
* muplitple runs of compile and test 
* multiple commits for version changing
* two phases for preparation and releasing
* not repeatable from the same source, because files are changed and committed during release

# planned workflow

1. setting artefact(s) release version
1. compile
1. run tests
1. tag/branch a release
1. deploy to artifact repository
1. update development artefact(s) version _compatiblity to maven-release-plugin_

# planned features
* setting artefact(s) version
 * [versions-maven-plugin](http://mojo.codehaus.org/versions-maven-plugin/)
* compile
 * [maven-compiler-plugin](http://maven.apache.org/plugins/maven-compiler-plugin/)
* test
 * [maven-surefire-plugin](http://maven.apache.org/surefire/maven-surefire-plugin/)
* create a tag or branch
 * [maven-release-plugin](http://maven.apache.org/maven-release/maven-release-plugin/)
* deploy to artefact repository
 * [maven-deploy-plugin](http://maven.apache.org/plugins/maven-deploy-plugin/)