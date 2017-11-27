 #mysql defined
#jdbc.driverClassName = com.mysql.jdbc.Driver
#jdbc.url = jdbc:mysql://localhost:3306/bancass
#jdbc.url = java:jboss/datasouces/MySqlDS
#jdbc.username = root
#jdbc.password = abc@123
#hibernate.dialect = org.hibernate.dialect.MySQLDialect
hibernate.show_sql = false
hibernate.format_sql = false

hibernate.connection.useUnicode=true
hibernate.connection.characterEncoding=UTF-8
hibernate.connection.charSet=UTF-8
hibernate.connection.autocommit=false

hibernate.connection.provider_class=org.hibernate.c3p0.internal.C3P0ConnectionProvider
#hibernate.connection.provider_class=org.hibernate.connection.C3P0ConnectionProvider
#hibernate.connection.provider_class=org.hibernate.service.jdbc.connections.internal.C3P0ConnectionProvider
hibernate.connection.autoReconnect=true
hibernate.c3p0.acquire_increment=1
hibernate.c3p0.min_size=5
hibernate.c3p0.max_size=20
hibernate.c3p0.timeout=3000
hibernate.c3p0.max_statements=50
hibernate.c3p0.idle_test_period=300
hibernate.c3p0.acquireRetryAttempts=1
hibernate.c3p0.acquireRetryDelay=250

#oracle 11g defined
#jdbc.driverClassName = oracle.jdbc.driver.OracleDriver
jdbc.url = jdbc:oracle:thin:@dev2008:1521/WHUAT
jdbc.username = SCOTT
jdbc.password = tiger 
hibernate.dialect = org.hibernate.dialect.Oracle10gDialect
#hibernate.show_sql = true
#hibernate.format_sql = false
hibernate.default_schema=SCOTT


#testing jdni datasources jboss
#hibernate.connection.datasource = java:jboss/datasouces/bcs
#hibernate.transaction.factory_class = \
#    org.hibernate.transaction.JTATransactionFactory
#hibernate.transaction.manager_lookup_class = \
#    org.hibernate.transaction.JBossTransactionManagerLookup

#testing jdni datasources websphere
hibernate.connection.datasource = java:comp/env/jdbc/springdb
hibernate.transaction.factory_class =  org.hibernate.transaction.CMTTransactionFactory
hibernate.transaction.manager_lookup_class = org.hibernate.transaction.WebSphereExtendedJTATransactionLookup