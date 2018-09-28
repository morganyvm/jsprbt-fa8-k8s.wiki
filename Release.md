# Bem vindo a wiki de jsprbt-fa8-k8s!

```bash
mvn release:prepare -DdryRun=true
mvn release:prepare
```

Como não tem deploymentRepository (e.g. Nexus) configurado:

```bash
mvn release:update-versions
```

E as versões são atualizadas manualmente:

```bash
git commit -m "[maven-release-plugin manually] version fixed by release:update-versions"
```

[Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)