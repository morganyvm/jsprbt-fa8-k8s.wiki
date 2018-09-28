# Processo de Release

```bash
git checkout development
git merge <feature-branch>
```

```bash
mvn release:prepare -DdryRun=true
mvn release:branch -DbranchName=release-<version>
git checkout release-<version>
git tag v<version>
```

```bash
git checkout master
git merge release-<version>
git commit -m "[release-to-master] version <version> released"
git push
```

```bash
git checkout development
```

Como não tem deploymentRepository (e.g. Nexus) configurado:

```bash
mvn release:update-versions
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