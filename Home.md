# flaws of maven-release-plugin
* muplitple runs of compile and test 
* multiple commits for version changing

# planned workflow

1. setting artefact(s) release version
1. compile
1. run tests
1. tag/branch a release
1. deploy to artifact repository
1. update development artefact(s) version _compatiblity to maven-release-plugin_

# planned features
* setting artefact(s) version
* compile
* test
* create a tag or branch
* deploy to artefact repository