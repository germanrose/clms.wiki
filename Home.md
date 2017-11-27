<?xml version="1.0" encoding="ISO-8859-1"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
         id="WebApp_ID" version="2.5">

    <display-name>bcs</display-name>

    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>
    
    <servlet>
        <servlet-name>jaxws-servlet</servlet-name>
        <servlet-class>com.sun.xml.ws.transport.http.servlet.WSSpringServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>

	<servlet-mapping>
        <servlet-name>jaxws-servlet</servlet-name>
        <url-pattern>/banca/*</url-pattern>
    </servlet-mapping>
	
	<context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>      
      classpath:quartz-context.xml
      <!-- classpath:appConfig.xml -->
      classpath:applicationContext.xml
    </param-value>
  </context-param>
  
  <!--  WebSphere-managed resources -->
	<resource-ref>
		<res-ref-name>jdbc/springdb</res-ref-name>
		<res-type>javax.sql.DataSource</res-type>
		<res-auth>Container</res-auth>
		<res-sharing-scope>Shareable</res-sharing-scope>
	</resource-ref>
<!--  End WebSphere-managed resources -->

</web-app>