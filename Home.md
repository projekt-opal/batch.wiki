## How to publish a new version

* `pom.xml`: Remove `-SNAPSHOT` from \<version\>
* Commit + Push
* `git tag <version>`
* `git push origin <version>`
* `pom.xml`: Increase version and add `-SNAPSHOT` in \<version\>
* Commit + Push