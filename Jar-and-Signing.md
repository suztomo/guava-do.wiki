# Maven Central and Signed Artifacts

Publishing artifacts to Maven Central requires the artifacts to be signed.
https://central.sonatype.org/pages/working-with-pgp-signatures.html


# Jar and signing.


> You can optionally sign a JAR file with your electronic "signature." Users who verify your signature can grant your JAR-bundled software security privileges that it wouldn't ordinarily have. Conversely, you can verify the signatures of signed JAR files that you want to use.
[Oracle Java Tutorial: Signing and Verifying JAR Files](https://docs.oracle.com/javase/tutorial/deployment/jar/signindex.html)

# GPG key and Maven
GNU Privacy Guard (GnuPG, or GPG) is a cryptographic software suite implementing specification of OpenPGP. 

Maven-gpg-plugin has goal ['sign'](https://maven.apache.org/plugins/maven-gpg-plugin/sign-mojo.html), where it signs project artifact, the POM, and attached artifacts with GnuPG. This is usually associated with 'verify' phase.

```
mvn clean deploy -B \
  -DskipTests=true \
  --settings ${MAVEN_SETTINGS_FILE} \
  -Dgpg.executable=gpg \
  -Dgpg.passphrase=${GPG_PASSPHRASE} \
  -Dgpg.homedir=${GPG_HOMEDIR} \
  -P release
```
From [google-cloud-java's release script](https://github.com/googleapis/google-cloud-java/blob/master/.kokoro/release/stage.sh)

- gpg.homedir: The directory from which gpg will load keyrings
- gpg.passphrase: The passphrase to use when signing.

```
          <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-gpg-plugin</artifactId>
            <version>1.6</version>
            <executions>
              <execution>
                <id>sign-artifacts</id>
                <phase>verify</phase>
                <goals>
                  <goal>sign</goal>
                </goals>
                <configuration>
                  <gpgArguments>
                    <arg>--pinentry-mode</arg>
                    <arg>loopback</arg>
                  </gpgArguments>
                </configuration>
              </execution>
            </executions>
          </plugin>
```
From https://github.com/googleapis/google-cloud-java/blob/master/google-cloud-clients/pom.xml

- `--pinentry-mode loopback`: this is required to specify passphrase

# GPG command

Following https://github.com/sevntu-checkstyle/dsm-maven-plugin/wiki/How-to-config-GPG-and-sign-artifact-with-it

Creating a key
```
$ gpg --gen-key
gpg (GnuPG) 2.2.12; Copyright (C) 2018 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Note: Use "gpg --full-generate-key" for a full featured key generation dialog.

GnuPG needs to construct a user ID to identify your key.

Real name: Tomo Suzuki
Email address: suztomo@xxxxx.com
You selected this USER-ID:
    "Tomo Suzuki <suztomo@xxxxx.com>"

Change (N)ame, (E)mail, or (O)kay/(Q)uit? O
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: /usr/local/google/home/suztomo/.gnupg/trustdb.gpg: trustdb created
gpg: key 51B40559CA6D7EC0 marked as ultimately trusted
gpg: directory '/usr/local/google/home/suztomo/.gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as '/usr/local/google/home/suztomo/.gnupg/openpgp-revocs.d/6CF73670C20EB30DA10F97B851B40559CA6D7EC0.rev'
public and secret key created and signed.

pub   rsa3072 2019-05-08 [SC] [expires: 2021-05-07]
      6CF73670C20EB30DA10F97B851B40559CA6D7EC0
uid                      Tomo Suzuki <suztomo@xxxxx.com>
sub   rsa3072 2019-05-08 [E] [expires: 2021-05-07]

```
listing keys
```

suztomo@suxtomo24:~/gpg-learning$ gpg --list-key
gpg: checking the trustdb
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
gpg: next trustdb check due at 2021-05-07
/usr/local/google/home/suztomo/.gnupg/pubring.kbx
-------------------------------------------------
pub   rsa3072 2019-05-08 [SC] [expires: 2021-05-07]
      6CF73670C20EB30DA10F97B851B40559CA6D7EC0
uid           [ultimate] Tomo Suzuki <suztomo@xxxxx.com>
sub   rsa3072 2019-05-08 [E] [expires: 2021-05-07]
```


# Example with a Simple Maven Project

```
~/gpg-learning/hellogpg$ mvn clean verify -Dgpg.passphrase=wrong -Dgpg.homedir=$HOME/.gnupg
...
[INFO] --- maven-gpg-plugin:1.6:sign (sign-artifacts) @ hello-gpg ---
gpg: signing failed: Bad passphrase
gpg: signing failed: Bad passphrase
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
```

With correct passphrase, the build works. It generates 'asc' files

```
$ find . -name '*.asc'
./target/hello-gpg-1.0-SNAPSHOT.pom.asc
./target/hello-gpg-1.0-SNAPSHOT.jar.asc
```

gpg command can verify the asc file

```
$ gpg --verify ./target/hello-gpg-1.0-SNAPSHOT.jar.asc
gpg: assuming signed data in './target/hello-gpg-1.0-SNAPSHOT.jar'
gpg: Signature made Wed 08 May 2019 11:20:45 AM EDT
gpg:                using RSA key 6CF73670C20EB30DA10F97B851B40559CA6D7EC0
gpg: Good signature from "Tomo Suzuki <suztomo@google.com>" [ultimate]
```

However the resulting jar does not pass jarsigner.



```
$ jarsigner -verify -verbose /usr/local/google/home/suztomo/gpg-learning/hellogpg/target/hello-gpg-1.0-SNAPSHOT.jar

         108 Wed May 08 10:59:22 EDT 2019 META-INF/MANIFEST.MF
           0 Wed May 08 10:59:22 EDT 2019 META-INF/
           0 Wed May 08 10:59:20 EDT 2019 suztomo/
           0 Wed May 08 10:59:22 EDT 2019 META-INF/maven/
           0 Wed May 08 10:59:22 EDT 2019 META-INF/maven/suztomo/
           0 Wed May 08 10:59:22 EDT 2019 META-INF/maven/suztomo/hello-gpg/
         530 Wed May 08 10:59:20 EDT 2019 suztomo/App.class
        3268 Wed May 08 10:55:52 EDT 2019 META-INF/maven/suztomo/hello-gpg/pom.xml
          89 Wed May 08 10:59:22 EDT 2019 META-INF/maven/suztomo/hello-gpg/pom.properties

  s = signature was verified 
  m = entry is listed in manifest
  k = at least one certificate was found in keystore
  i = at least one certificate was found in identity scope

jar is unsigned.

```


# nexus-staging-maven-plugin

Nexus-staging-maven-plugin is recommended way to publish artifacts to staging are of Maven.
https://central.sonatype.org/pages/apache-maven.html

```
        <plugin>
          <groupId>org.sonatype.plugins</groupId>
          <artifactId>nexus-staging-maven-plugin</artifactId>
          <version>1.6.6</version>
          <extensions>true</extensions>
          <configuration>
            <serverId>ossrh</serverId>
            <nexusUrl>https://oss.sonatype.org/</nexusUrl>
            <autoReleaseAfterClose>false</autoReleaseAfterClose>
          </configuration>
        </plugin>
```

This plugin also can release the repository (with deployed artifacts in staging area):

```
mvn nexus-staging:release -B \
  -P release \
  --settings ${MAVEN_SETTINGS_FILE} \
  -DstagingRepositoryId=${STAGING_REPOSITORY_ID}
```
https://github.com/googleapis/google-cloud-java/blob/master/.kokoro/release/promote.sh

[Apache Maven: Manually Releasing the Deployment to the Central Repository](https://central.sonatype.org/pages/apache-maven.html#manually-releasing-the-deployment-to-the-central-repository)



# Glossary

## keyring
A set of keys




