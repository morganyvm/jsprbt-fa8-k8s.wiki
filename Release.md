# Processo de Release

```bash
git checkout development
git merge <feature-branch>
```

```bash
mvn release:prepare
mvn release:perform
```

```bash
git checkout master
git merge development
git commit -m "[release-to-master] version v<version> released"
git push
```

# Novas features

```bash
git checkout development
git checkout -b <new-feature-branch>
```

Veja também: 
* [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [Git Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
* [Maven Release Plugin](http://maven.apache.org/maven-release/maven-release-plugin/index.html)