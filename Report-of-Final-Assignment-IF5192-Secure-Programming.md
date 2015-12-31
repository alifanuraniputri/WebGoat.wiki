
Alifa Nurani Putri - 23515071

## 1. Problems Found using Code Analysis

This code analysis is done using FindBugs. Other environment used are Java JDK 1.7, Maven 3.0.5, and Eclipse Mars. Before doing code analysis, first step is customizing FindBugs on Eclipse. The "minimum rank to report" is set to be 20, the "minimum confidence to report" is set to be Low, and "bug categories" checked are only "Security" and “Malicious Code Vulnerability". The setting screenshot is on Image 1.1.

IMAGE 1.1 setting

Next step is running FindBugs on the project "webgoat-container". Findbugs founds 9 issues, and this number is the maximum bugs compare to other setting (default setting are 3 issues). The issues found can be seen on Image 1.2

IMAGE 1.2 Bugs

Detail of each issues and the reason why these happen will be explain on the following item based on classification:

**SCARY**

**1) Empty Database Password**

location : (../src/main/java/org/owasp/webgoat/session/DatabaseUtilities.java:134)
confidence : normal

**2) Empty Database Password**

location : (../src/main/java/org/owasp/webgoat/session/UserDatabase.java:51)
confidence : normal

**TROUBLING**

**1) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

locations : (../src/main/java/org/owasp/webgoat/lessons/AbstractLesson.java:731)
confidence : high

**OF CONCERN**

**1) Field isn't final and can't be protected from malicious code**

location : (../src/main/java/org/owasp/webgoat/session/Course.java:7)
confidence : normal

**2) Field should be package protected**

location : (../src/main/java/org/owasp/webgoat/HammerHead.java:78)
confidence : normal

**3) Field isn't final but should be**

location : (../src/main/java/org/owasp/webgoat/session/Screen.java:53)
confidence : low

**4) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

location : (src/main/java/org/owasp/webgoat/lessons/admin/ViewDatabase.java:82)
confidence : low

**5) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

location : (../src/main/java/org/owasp/webgoat/session/CreateDB.java:998 )
confidence : low

**6) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

location : (../src/main/java/org/owasp/webgoat/session/UserDatabase.java:90 )
confidence : low

## 2. Test Cases to Test Issues

in the category “security” and “malicious code vulnerability”

## 3. Fixes to Resolve Issues