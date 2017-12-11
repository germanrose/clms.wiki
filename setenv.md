rem set JPDA_OPTS="-agentlib:jdwp=transport=dt_socket,address=1043,server=y,suspend=n"
set "CATALINA_OPTS=%CATALINA_OPTS% -Xdebug -Xrunjdwp:transport=dt_socket,address=1034,server=y,suspend=n"
set "JAVA_OPTS=-Xms2000m -Xmx2000m -XX:PermSize=500m -XX:MaxPermSize=500m -Djava.net.preferIPv4Stack=true"