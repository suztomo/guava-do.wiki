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

# Glossary

## keyring

