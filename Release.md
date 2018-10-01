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

```bash
git checkout development
```

E as versões são atualizadas manualmente:

```bash
git commit -m "[maven-release-plugin manually] version fixed by release:update-versions"
```

# Novas features

```bash
git checkout development
git checkout -b <new-feature-branch>
```

Veja também: [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)