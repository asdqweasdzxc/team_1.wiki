server.xml 의 GlobalNamingResources에 하단 드래그한 내용 추가해주세요.

![image](https://user-images.githubusercontent.com/117049994/227435380-3d4b02a2-ab0d-4533-967c-3032c188f048.png)


<Resource auth="Container" driverClassName="com.mysql.jdbc.Driver" maxActive="20" maxIdle="10" maxWait="3000" name="aws/mysql" password="1234" type="javax.sql.DataSource" url="jdbc:mysql://13.124.123.14:3306/bookshop?characterEncoding=utf8" username="team1"/>


 	<!-- AWS mysql database 설정-->
 	<Resource auth="Container" driverClassName="com.mysql.jdbc.Driver" maxActive="20" 
 	maxIdle="10" maxWait="3000" name="aws/mysql" password="1234" 
 	type="javax.sql.DataSource" 
 	url="jdbc:mysql://13.124.123.14:3306/bookshop?characterEncoding=utf8" username="team1"/>

context.xml의 최하단에 드래그한 내용 추가해주세요.

![image](https://user-images.githubusercontent.com/117049994/227435985-69bf765b-c2a2-44ae-b762-18320984eb22.png)

    <ResourceLink type="javax.sql.DataSource"
                      name="aws/mysql"
                      global="aws/mysql" />

root-context의 jndi-lookup을 드래그한 내용으로 수정해주세요.

![image](https://user-images.githubusercontent.com/117049994/227437305-0e928c9d-0fe5-4f01-a009-bd79e45b571c.png)

	<!-- 데이터베이스 : mysql (aws) -->
	<jee:jndi-lookup 
		id="dataSource" 
		jndi-name="aws/mysql"
		resource-ref="true"/>

pom.xml의 dependency에 mysql connector 8.0.32를 추가해주세요. 현재 사용하고 있는 우분투 22.04에서는 기존의 mysql 5.7보다는 8.0 버전을 권장하고 있습니다.

![image](https://user-images.githubusercontent.com/117049994/227438823-9e3a4cce-e3f4-485e-b298-0ca10f143df0.png)

		<!-- 1-1. (AWS) mysql connector 8.0.32-->
		<dependency>
		    <groupId>mysql</groupId>
		    <artifactId>mysql-connector-java</artifactId>
		    <version>8.0.32</version>
		</dependency>