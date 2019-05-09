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

However the resulting jar does not pass jarsigner. Because the concept of singing is different between gpg and jarsigner.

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

## Verify artifacts by others

For example, `google-api-client-appengine-1.28.0-javadoc.jar.asc` and `google-api-client-appengine-1.28.0-javadoc.jar` are downloaded from [Maven Central](https://repo1.maven.org/maven2/com/google/api-client/google-api-client-appengine/1.28.0/). 

```
$ gpg --verify ~/Downloads/google-api-client-appengine-1.28.0-javadoc.jar.asc 
gpg: assuming signed data in '/usr/local/google/home/suztomo/Downloads/google-api-client-appengine-1.28.0-javadoc.jar'
gpg: Signature made Mon 14 Jan 2019 05:40:49 PM EST
gpg:                using RSA key 47504B76CF89C15C0512D9AFE16AB52D79FD224F
gpg: Can't check signature: No public key
```

This machine is missing the public key from Google API team. Let's import it. A public key is identified by the ID shown above. In this case it's 47504B76CF89C15C0512D9AFE16AB52D79FD224F.

There are distributed public key infrastructure called [SKS key server](https://bitbucket.org/skskeyserver/sks-keyserver/wiki/Home) in the world. https://sks-keyservers.net/ is one instance of such infrastructure.

```
suztomo@suxtomo24:~/gpg-learning/hellogpg$ gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 47504B76CF89C15C0512D9AFE16AB52D79FD224F
gpg: key E16AB52D79FD224F: public key "Google Api Client Libraries (Releases) <google-api-client-libraries@google.com>" imported
gpg: Total number processed: 1
gpg:               imported: 1
suztomo@suxtomo24:~/gpg-learning/hellogpg$ gpg --verify ~/Downloads/google-api-client-appengine-1.28.0-javadoc.jar.asc 
gpg: assuming signed data in '/usr/local/google/home/suztomo/Downloads/google-api-client-appengine-1.28.0-javadoc.jar'
gpg: Signature made Mon 14 Jan 2019 05:40:49 PM EST
gpg:                using RSA key 47504B76CF89C15C0512D9AFE16AB52D79FD224F
gpg: Good signature from "Google Api Client Libraries (Releases) <google-api-client-libraries@google.com>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 4750 4B76 CF89 C15C 0512  D9AF E16A B52D 79FD 224F
```

Jib-core:

```
$ gpg --verify ~/Downloads/jib-core-0.9.2.jar.asc 
gpg: assuming signed data in '/usr/local/google/home/suztomo/Downloads/jib-core-0.9.2.jar'
gpg: Signature made Tue 07 May 2019 12:57:38 PM EDT
gpg:                using RSA key 6494C6D6997C215E
gpg: Can't check signature: No public key
$ gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 6494C6D6997C215E
...
gpg: Total number processed: 1
gpg:               imported: 1
$ gpg --verify ~/Downloads/jib-core-0.9.2.jar.asc 
gpg: assuming signed data in '/usr/local/google/home/suztomo/Downloads/jib-core-0.9.2.jar'
gpg: Signature made Tue 07 May 2019 12:57:38 PM EDT
gpg:                using RSA key 6494C6D6997C215E
gpg: Good signature from "Google Inc. (Linux Packages Signing Authority) <linux-packages-keymaster@google.com>" [unknown]
...
```

So the keys are different
- google-java-client: `Google Api Client Libraries (Releases) <google-api-client-li(omit)google.com>`
- jib-core: `Google Inc. (Linux Packages Signing Authority) <linux-packages-keym(omit)google.com>`
- guava: `Colin Decker <cg(omit)google.com>`
- grpc: grpc-java-team-sonatype <grpc-java-team-son(omit)google.com>

## gpg key can be identified long name or short name

```
# Long
$ gpg --edit-key 47504B76CF89C15C0512D9AFE16AB52D79FD224F
# Short (The last 16 characters of the long version)
$ gpg --edit-key E16AB52D79FD224F
```


# PGP Web of Trust

A public key can be signed by another private key. The fact can be published and appended to the public key. For example, Google's Linux Packages Signing Authority's key has been signed by many folks.

```
$ gpg --list-sigs EB4C1BFD4F042F6DDDCCEC917721F63BD38B4796
pub   rsa4096 2016-04-12 [SC]
      EB4C1BFD4F042F6DDDCCEC917721F63BD38B4796
uid           [ unknown] Google Inc. (Linux Packages Signing Authority) <linux-packages-keym(omit)google.com>
sig          A040830F7FAC5991 2016-04-13  Google, Inc. Linux Package Signing Key <linux-packages-keymas(omit)google.com>
sig          31472C3B31B7E803 2016-04-13  Google Security Operations <seco(omit)google.com>
sig          E906D26F110B7239 2016-09-02  Reto Hasler <reto.ha(omit)dectris.com>
sig          C972EFFDB7B66A8A 2018-04-21  Slim Shady (matt) <mkkongdongha(omit)gmail.com>
sig          58252AE193028672 2017-01-09  [User ID not found]
sig          F5736820C20D93AE 2017-09-12  [User ID not found]
sig          BA63000CD9D053CB 2018-04-25  [User ID not found]
sig          7918AF2DD3745C02 2018-03-25  [User ID not found]
sig          98E417DF78CD7AAA 2018-04-25  [User ID not found]
sig          5884AD687967B697 2018-03-26  [User ID not found]
sig          17100A7989CB13D2 2016-08-04  [User ID not found]
sig          5FB1EB4AA4664187 2018-04-21  [User ID not found]
sig          38772EE0FDCCABC5 2018-04-25  [User ID not found]
sig          A74610D4E67A19F0 2018-04-25  [User ID not found]
sig          2A621698D23D923A 2018-04-21  [User ID not found]
sig          E37EDAF1EB4F60BB 2018-04-23  Ghetto D. Whipitgood (Candy, Cream, or Rock... I Can Serve You On The Block.) <kocaine.can(omit)il.com>
sig          CCFD6106F3E8F3A1 2018-05-07  [User ID not found]
sig 3        7721F63BD38B4796 2016-04-12  Google Inc. (Linux Packages Signing Authority) <linux-packages-keymast(omit)ogle.com>
sub   rsa4096 2017-01-24 [S] [expires: 2020-01-24]
sig          7721F63BD38B4796 2017-01-24  Google Inc. (Linux Packages Signing Authority) <linux-packages-keymas(omit)gle.com>

```

3 marginal trusts are one validity.
https://www.linux.com/learn/pgp-web-trust-core-concepts-behind-trusted-communication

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
OSSRH: open source software repository hosting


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




