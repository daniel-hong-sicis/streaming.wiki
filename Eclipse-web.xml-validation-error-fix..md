```
Window -> Preferences -> WEB and XML : XML catalog Entries 설정에서

User Specified Entries 을 선택하고 [ Add ] 버튼을 눌러 아래 내용을 입력하세요.

-----------------------------------------------------------------------------------
URI: http://java.sun.com/xml/ns/j2ee/j2ee_web_services_client_1_1.xsd 
Key Type: Schema Location
Key: http://www.ibm.com/webservices/xsd/j2ee_web_services_client_1_1.xsd 
-----------------------------------------------------------------------------------

* URI와 Key을 먼저 입력하고 Key Type을 제일 나중에 선택합니다.

이렇게 재 설정을 하고 오류표시가 나는 프로젝트의 WEB-INF/web.xml 파일을 재 저장하면
오류가 없어집니다.

참고 :
https://bugs.eclipse.org/bugs/show_bug.cgi?format=multiple&id=152355 
```
