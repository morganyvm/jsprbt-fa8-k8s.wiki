# Processo de Release

```bash
mvn release:prepare -DdryRun=true
mvn release:branch -DbranchName=release-<version>
```

Como não tem deploymentRepository (e.g. Nexus) configurado:

```bash
mvn release:update-versions
```

E as versões são atualizadas manualmente:

```bash
git commit -m "[maven-release-plugin manually] version fixed by release:update-versions"
```

Veja também: [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)