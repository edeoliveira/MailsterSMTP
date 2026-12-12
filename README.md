MailsterSMTP [![CodeQL](https://github.com/edeoliveira/MailsterSMTP/actions/workflows/codeql.yml/badge.svg)](https://github.com/edeoliveira/MailsterSMTP/actions/workflows/codeql.yml)
============

A NIO SMTP server API written in Java

This is notably used by the Mailster project (https://github.com/edeoliveira/Mailster)

## Publishing and using the Maven package

The Maven artifact is published to GitHub Packages at
`https://maven.pkg.github.com/edeoliveira/MailsterSMTP`. To publish, create a
GitHub personal access token (classic) with the `write:packages` scope and add
credentials to `~/.m2/settings.xml` (use `read:packages` to download only):

```xml
<settings>
    <servers>
        <server>
            <id>github</id>
            <username>YOUR_GITHUB_USERNAME</username>
            <password>YOUR_GITHUB_TOKEN</password>
        </server>
    </servers>
</settings>
```

Publish version `1.0.2` with `mvn deploy`. To use the package, add the GitHub
Packages repository and dependency to your Maven project:

```xml
<repositories>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/edeoliveira/MailsterSMTP</url>
    </repository>
</repositories>

<dependency>
    <groupId>org.mailster</groupId>
    <artifactId>smtp-core</artifactId>
    <version>1.0.2</version>
</dependency>
```

Consumers need a GitHub token with `read:packages` configured under the same
`github` server ID in their Maven settings.
