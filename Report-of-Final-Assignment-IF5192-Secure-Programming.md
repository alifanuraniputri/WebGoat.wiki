
Alifa Nurani Putri - 23515071

## 1. Problems Found using Code Analysis

This code analysis is done using FindBugs. Other environment used are Java JDK 1.7, Maven 3.0.5, and Eclipse Mars. Before doing code analysis, first step is customizing FindBugs on Eclipse. The "minimum rank to report" is set to be 20, the "minimum confidence to report" is set to be Low, and "bug categories" checked are only "Security" and “Malicious Code Vulnerability". The setting screenshot is on Image 1.1.

![Image 1.1](https://github.com/alifanuraniputri/WebGoat/blob/master/screenshots/setting.PNG)

Next step is running FindBugs on the project "webgoat-container". Findbugs founds 9 issues, and this number is the maximum bugs compare to other setting (default setting are 3 issues). The issues found can be seen on Image 1.2

![Image 1.2](https://github.com/alifanuraniputri/WebGoat/blob/master/screenshots/bugs.PNG)

Detail of each issues and the reason why these happen will be explain on the following item based on classification:

***

**SCARY**

**1) Empty Database Password**

location : (../src/main/java/org/owasp/webgoat/session/DatabaseUtilities.java:134)
confidence : normal

`return DriverManager.getConnection(url, "sa", "");`

This issue is caused by calling database connection with blank password. It is an alert for unsecured database used by the program. However it is a configuration flaw, so we can fix with database password change, not by fixing the code.

**2) Empty Database Password**

location : (../src/main/java/org/owasp/webgoat/session/UserDatabase.java:51)
confidence : normal

`userDB = DriverManager.getConnection(USER_DB_URI, "webgoat_admin", "");`

The explanation is same with point 1 above

***

**TROUBLING**

**3) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

locations : (../src/main/java/org/owasp/webgoat/lessons/AbstractLesson.java:731)
confidence : high

`String query = "SELECT * FROM auth WHERE role = '" + role + "' and functionid = '" + functionId + "'";`
`ResultSet answer_results = answer_statement.executeQuery(query);`

This issue is caused by execute a dynamic (nonconstant) string query. The way to fix it is by using prepare statement, and in advance, we can add several regex to detect non expected string such as 'a OR 1=1'.

***

**OF CONCERN**

**4) Field isn't final and can't be protected from malicious code**

location : (../src/main/java/org/owasp/webgoat/session/Course.java:7)
confidence : normal

`private final static String PROPERTIES_FILENAME = HammerHead.propertiesPath;`

This issue is caused by declaring a final string, but assign it with a static non-final string (HammerHead.propertiesPath). It can be danger if the value changed by malicious code or accident. Findbugs tells how to fix this issues is by creating package protected.

**5) Field should be package protected**

location : (../src/main/java/org/owasp/webgoat/HammerHead.java:78)
confidence : normal

`protected static SimpleDateFormat httpDateFormat;`

Actually this issues is same with issue no 4. A mutable static variable could be danger by malicious code or accident. The way to fix is also by adding package protected.

**6) Field isn't final but should be**

location : (../src/main/java/org/owasp/webgoat/session/Screen.java:53)
confidence : low

`public static int MAIN_SIZE = 375;`

This issue is caused by a public static variable, but not a final. So, this variable can be change by malicious code or accident too. To fix it, the variable should be final.

**7) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

location : (src/main/java/org/owasp/webgoat/lessons/admin/ViewDatabase.java:82)
confidence : low

`ResultSet results = statement.executeQuery(sqlStatement.toString());`

The same with issue no 3, caused by execute a dynamic (nonconstant) string query. 

**8) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

location : (../src/main/java/org/owasp/webgoat/session/CreateDB.java:998 )
confidence : low

`statement.executeUpdate("INSERT INTO Transactions VALUES (" + data[i] + ");");`

The same with issue no 3, caused by execute a dynamic (nonconstant) string query, although this case is not dangerous since variable on the query is declared inside the function, not from user input or other.

**9) Passes a Nonconstant String to an Execute or AddBatch Method on an SQL Statement**

location : (../src/main/java/org/owasp/webgoat/session/UserDatabase.java:90 )
confidence : low

`ResultSet countResult = statement.executeQuery(QUERY_TABLE_COUNT.replace("table", tableName));`

The same with issue no 3, caused by execute a dynamic (nonconstant) string query. 

## 2. Test Cases to Test Issues

* **Issue 1** and **Issue 2** is configurations problem and also using third party, so there is no way to create JUnit testing for them.

* **Issue 3**

To test issue 3, we can make a test code like this on ../src/test/java/org/owasp/webgoat/lessons/AbstractLessonTest.java

    `@Test`
    `public void tesIsAuthorized() {`
    	`WebSession s = null;`
    	`boolean auth = lesson.isAuthorized(s, "a OR 1=1", "a OR 1=1");`
    	`assertEquals(auth, false);`

    	`auth = lesson.isAuthorized(s, "", "");`
    	`assertEquals(auth, false);`
    	
    	`auth = lesson.isAuthorized(s, " ", " ");`
    	`assertEquals(auth, false);`
    `}`

However it needs WebSession that too complicated to be used on a single function. So, this test case can't be executed, and also for **Issue 7, 8, and 9**. Moreover, Issue 7, 8, and 9 using variable SQL query inside the function (not parameter)

* **Issue 4, 5, and 6** are about static fields, it cannot be tested by JUnit too.

## 3. Fixes to Resolve Issues

### Empty Database Password (Issue 1 and 2)

Actually those issues are not bugs on code, but on the configuration. The correct fix is by using strong database password. This case is also hard to be tested by JUnit since it is  depend on third party library. However only to pass the code analysis, we can try to not hardcode username and password by using properties or even store them into credentials.properties file. The fix is like this:

for issue 1

		`Properties info = new Properties( );`
		`info.put( "username", "sa" );`
		`info.put( "password", "" );`	
		`return DriverManager.getConnection(url, info);`

for issue 2                
                                
                `Properties info = new Properties( );`
        	`info.put( "username", "webgoat_admin" );`
        	`info.put( "password", "" );`
                `userDB = DriverManager.getConnection(USER_DB_URI, info);`


### Passes a Nonconstant String SQL Statement (Issue 3, 7, 8 and 9)

The fix generally is about creating prepare statements, except for issue 7, there is something different.

for issue 3 

            `String query = "SELECT * FROM auth WHERE role = ? and functionid = ?";`
            `try {`
                
            `PreparedStatement updateemp = WebSession.getConnection(s).prepareStatement`
                	      `(query);`
                	      `updateemp.setString(1,role);`
                	      `updateemp.setString(2,functionId);`
                
            `ResultSet answer_results = updateemp.executeQuery();`
            `authorized = answer_results.first();`

for issue 7

This issue can't be solved using only prepare statement, caused the whole SQL string comes from input, so no field/attribute/column is known. 
            
for issue 8 
			`for (int i = 0; i < data.length; i++)`
			`{`
				`PreparedStatement prep = connection.prepareStatement`
			       	      `("INSERT INTO Transactions VALUES ( ? );");`
				`prep.setString(1,data[i]);`
				`prep.executeQuery();`
			`}`

for issue 9

            `private final String QUERY_TABLE_COUNT = "SELECT count(id) AS count FROM ?;";`

            `...`

            `PreparedStatement prep = userDB.prepareStatement(QUERY_TABLE_COUNT);`
            `prep.setString(1, tableName);`
            `ResultSet countResult = prep.executeQuery();`
            `if (countResult.next()) {`
                `count = countResult.getInt("count");`
            `}`
            `countResult.close();`
            `prep.close();`

### Field Issues (Issue 4, 5, and 6)

for issue 4

    `private final static String PROPERTIES_FILENAME = HammerHead.propertiesPath;`

Compare with other issues, like Findbugs doesn't allow (warning) a non-final static method. In this case, actuallu it's decalred on final static, but it is assigned by other class field, which is not final. Using static like this is not safe by default, but not too danger. There is no way found to fix this issue except avoiding all static variable, then **using getter only**.

for issue 5

    `protected static SimpleDateFormat httpDateFormat;`

Same with issue 4, it should be a non-static variable, and other classes can access it using getter. 

for issue 6

    **public static int MAIN_SIZE = 375;**

Same with issue 4 adn 5, it should be a non-static variable, and other classes can access it using getter. 