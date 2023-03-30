pom.xml
web.xml

src/main/java

team1.project.bookshop.admin.controller

AdminController.java
AdminMemberController.java
RestAdminController.java
RestAdminMemberController.java


team1.project.bookshop.aop

AdminGlobalException.java
AdminLoginCheckAdvice.java
MemberGlobalException.java
MemberLoginCheckAdvice.java   ->  로그인 필요한 링크들 추가해야 합니다.
RestAdminGlobalException.java
RestMemberGlobalException.java
RestShopGlobalException.java
ShopGlobalException.java

team1.project.bookshop.domain

Admin.java
Info.java
LoginForm.java
Member.java
MemberForm.java
NewPassCheckForm.java
Sns.java

team1.project.bookshop.exception

AdminException.java
HashException.java
MemberException.java

team1.project.bookshop.model.admin

AdminDAO.java
AdminService.java
AdminServiceImpl.java
MybatisAdminDAO.java

team1.project.bookshop.model.member : 패키지 복붙

team1.project.bookshop.mybatis

AdminMapper.xml
config.xml
InfoMapper.xml
LoginFormMapper.xml
MemberMapper.xml
SnsMapper.xml

team1.project.bookshop.shop.controller

MemberController.java
RestMemberController.java
ShopController.java -> 메인페이지 이동 
-> 병준씨가 MainController.java로 메인페이지 보여주고 있어서 삭제


team1.project.bookshop.sns : 패키지 복붙

team1.project.bookshop.util

BindingMessage.java
ErrorBinder.java
MemberConverter.java
Message.java
NewPassChecker.java
PassConverter.java


WEB-INF

spring

appServlet

admin-context.xml
shop-context.xml

root-context.xml


views - admin

inc

sidebar_left.jsp

login

loginform.jsp

member

list.jsp



views - bookshop

inc

header_section.jsp
header.jsp
sidebar_left.jsp

member : 폴더 복붙

메인페이지 : MainController









