# Jar and signing.

> You can optionally sign a JAR file with your electronic "signature." Users who verify your signature can grant your JAR-bundled software security privileges that it wouldn't ordinarily have. Conversely, you can verify the signatures of signed JAR files that you want to use.
[Oracle Java Tutorial: Signing and Verifying JAR Files](https://docs.oracle.com/javase/tutorial/deployment/jar/signindex.html)

# GPG key and Maven
GNU Privacy Guard (GPG) is a cryptographic software suite implementing specification of OpenPGP. 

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
