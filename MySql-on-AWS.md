server.xml 에 드래그한 내용 추가해주세요.

![image](https://user-images.githubusercontent.com/117049994/227435380-3d4b02a2-ab0d-4533-967c-3032c188f048.png)

\<!-- AWS mysql database 설정--> <br>
\<Resource auth="Container" driverClassName="com.mysql.jdbc.Driver" maxActive="20" maxIdle="10" maxWait="3000" name="aws/mysql" password="1234" type="javax.sql.DataSource" url="jdbc:mysql://13.124.123.14:3306/bookshop?characterEncoding=utf8" username="team1"/>