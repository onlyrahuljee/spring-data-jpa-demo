# M-UPGRADE: spring-data-jpa-demo, Java 17 to Java 25

## Job
- Application: spring-data-jpa-demo; component: spring-data-jpa-demo; stack: Java; build tool: Maven
- Current version: Java 17; target version: Java 25

## Analysis summary
- totalIssues 4 (critical 2, high 2, medium 0, low 0); estimatedEffort 4-8 hours; upgradeComplexity Moderate
- deprecatedApisFound 0; breakingChanges 4; compatibilityScore 70

## Analysis issues
| id | severity | category | title | file | line | description | remediation |
|---|---|---|---|---|---|---|---|
| issue-1 | critical | framework-compatibility | Spring Boot 3.3.7 (Spring Framework 6.1) does not run on Java 25 | pom.xml | 26 | Boot 3.3 line (Spring 6.1, ASM, Byte Buddy 1.14, Mockito 5.11) supports Java up to 23 only | Raise spring-boot.version to latest 3.5.x and re-check pinned overrides |
| issue-2 | critical | build-configuration | Lombok 1.18.36 does not know Java 25 | pom.xml | 28 | Lombok 1.18.36 fails inside javac 25 | Raise lombok.version to 1.18.40 or later |
| issue-3 | high | build-configuration | JaCoCo 0.8.10 cannot read Java 25 class files | pom.xml | 43 | Bundled ASM does not know class file version 69 | Raise jacoco-maven-plugin.version to 0.8.14 or later |
| issue-4 | high | build-configuration | Mockito and Byte Buddy of the Boot 3.3 BOM do not support Java 25 | myproject-core/pom.xml | 117 | Byte Buddy older than 1.17.5 fails on Java 25 | Move to Boot 3.5.x so the BOM brings newer Mockito and Byte Buddy |

## Dependencies
- Incompatible: spring-boot-dependencies 3.3.7 (recommended 3.5.x); lombok 1.18.36 (1.18.40); jacoco-maven-plugin 0.8.10 (0.8.14)
- Upgradeable: Maven wrapper 3.6.3 to 3.9.x; junit-jupiter-engine 5.10.5 to 5.12.x or the Boot 3.5 BOM version
- Build tool analysis: Maven, wrapper 3.6.3 (Jenkins uses Maven-3.9), recommended 3.9.x; compiler plugin 3.13.0 and surefire/failsafe are fine for Java 25 in principle; JaCoCo, Lombok and the Boot 3.3 BOM are not.

## Transformation summary
- updatesCompleted 7, updatesFailed 0, filesModified 6, successRate 100
- Raised the build to Java 25: Spring Boot 3.5.16, Lombok 1.18.48, JaCoCo 0.8.16, JUnit Jupiter 5.12.2, surefire/failsafe 3.5.6, Maven wrapper 3.9.11, Jenkins JDK 25, and corrected one JPQL attribute name that Hibernate 6.6 rejects.

## Changes made
1. Spring Boot 3.3.7 to 3.5.16 (pom.xml line 26, Critical, framework-compatibility): Spring Framework 6.2, Byte Buddy, Mockito and Hibernate from the new BOM run on Java 25. issue-1, issue-4. Original `<spring-boot.version>3.3.7`, fixed `3.5.16`.
2. Lombok 1.18.36 to 1.18.48 (pom.xml line 28, Critical, build-configuration): annotation processor works with javac 25. issue-2.
3. JaCoCo 0.8.10 to 0.8.16 (pom.xml line 43, High, build-configuration): reads Java 25 class files. issue-3.
4. java.version 17 to 25 (pom.xml line 24, High, build-configuration): compiler source/target are `${java.version}`; all classes are Java 25 (major 69). No issue id.
5. JUnit Jupiter 5.10.5 to 5.12.2 and surefire/failsafe 3.5.2 to 3.5.6 (pom.xml, Medium, build-configuration): the pinned engine 5.10.5 clashed with the platform launcher ("OutputDirectoryProvider not available; probably due to unaligned versions of the junit-platform-engine and junit-platform-launcher jars"). Also settles the junit-jupiter-engine upgradeable entry.
6. JPQL attribute fix in StaffDao.findAllActives (myproject-core/src/main/java/net/andresbustamante/myproject/core/dao/StaffDao.java line 19, High, runtime): `a.phone AS phone` became `a.phoneNumber AS phone`. Hibernate 6.6 failed with "Could not resolve attribute 'phone' of Address" (the entity field is phoneNumber, column phone). The projection alias stays `phone`.
7. Tooling files (Medium): Jenkinsfile `jdk 'JDK-17'` to `'JDK-25'`; .mvn/wrapper/maven-wrapper.properties Maven 3.6.3 to 3.9.11; README.md "Java 17+" to "Java 25+".

## Changes not made
None.

## Files changed
- pom.xml
- Jenkinsfile
- .mvn/wrapper/maven-wrapper.properties
- README.md
- myproject-core/src/main/java/net/andresbustamante/myproject/core/dao/StaffDao.java
- M-UPGRADE.md

## Build, tests and target
- `mvn -B -U clean test-compile` compiles all modules (main and test) on JDK 25.
- `mvn -B -fae verify`: BUILD SUCCESS; StaffSearchServiceImplTest, StaffDaoIT, FilmManagementServiceImplIT, DemoApplicationIT, BatchApplicationIT all pass (the ITs use the project's own H2 test configuration, unchanged).
- check_target: 107 classes read, none older than Java 25. Build output was removed afterwards.
- Not run here: the application itself against MySQL/MariaDB, and the Jenkins pipeline.

## After the upgrade
- Spring Boot moved from 3.3 to 3.5 (Spring Framework 6.2, Hibernate 6.6); the code was already on jakarta.* and SecurityFilterChain, so no further source migration was needed.
- The pinned overrides logback.version 1.5.16, hibernate-validator 8.0.2.Final, jakarta.el 4.0.x and mapstruct were left as they were; they build and test fine. Consider dropping them to follow the Boot 3.5 BOM.
- Make sure the Jenkins tool named JDK-25 exists.
- Review JPQL queries against Hibernate 6.6 on a real MySQL/MariaDB database.
