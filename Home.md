<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ws="http://jax-ws.dev.java.net/spring/core"
	xmlns:wss="http://jax-ws.dev.java.net/spring/servlet"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
       http://jax-ws.dev.java.net/spring/core 
       http://jax-ws.java.net/spring/core.xsd
       http://jax-ws.dev.java.net/spring/servlet 
       http://jax-ws.java.net/spring/servlet.xsd">

	<bean id="employeeService" class="vn.com.techcombank.service.EmployeeServiceImpl">
	</bean>

	<bean id="bancaServiceEndpoint" class="vn.com.techcombank.ws.BancaServiceEndpoint">
		<property name="employeeService" ref="employeeService" />
	</bean>
	
	<wss:binding url="/banca">
		<wss:service>
			<ws:service bean="#bancaServiceEndpoint" />
		</wss:service>
	</wss:binding>
	<!-- Websphere datasource -->
	<bean id="wasDataSource" class="org.springframework.jndi.JndiObjectFactoryBean">
		 <property name="jndiName" value="java:comp/env/jdbc/springdb"/>
		 <property name="lookupOnStartup" value="false"/>
		 <property name="cache" value="true"/>
		 <property name="proxyInterface" value="javax.sql.DataSource"/>
	</bean>
	
	<!-- Alternatively, from Spring 2.5 onwards -->
	<!-- <jee:jndi-lookup id=" wasDataSource "
		 jndi-name="jdbc/springdb"
		 cache="true"
		 resource-ref="true"
		 lookup-on-startup="false"
		 proxy-interface="javax.sql.DataSource"/> -->
		 
	<!-- End websphere datasource -->
</beans>