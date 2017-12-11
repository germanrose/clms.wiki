0.Tren Tomcat
-Mo file setenv
-set "CATALINA_OPTS=%CATALINA_OPTS% -Xdebug -Xrunjdwp:transport=dt_socket,address=1034,server=y,suspend=n"
1.Tren Eclipse
-Run/Debug configuration
-Tao mot new Configuration. Ex: ConnectTomcatToDebug
-Remote Java Application/ Chon WebAppWar (la file war cua ung dung chay)
	+Project: Browse den web app project
	+Connection Type: Chon Standard (Socket Attach)
	+Connection Properties: Host=localhost	Port=1034 (Port listner cua Tomcat)
	+Allow termination of remote VM (Bo check chon)
	
2.Build ung dung ra file war
-Vao thu muc target de lay file war: D:\VietinAviva\SourceCodes\SPS\web-app-war\target	

3.Deploy tren tomcat
-Copy file war vao thu muc webapps cua Tomcat: D:\tomcat-sps\apache-tomcat-7.0.28\webapps  

4.Start tomcat
-Run: D:\tomcat-sps\apache-tomcat-7.0.28\bin\startup.bat
-Man hinh Tomcat den hien ra dong sau: Listening for transport dt-socket at address: 1034 la ok

5.Start  ConnectTomcatToDebug de ket noi toi Tomcat

6.Mo browser de test
-http://localhost:7070/sps/  (7070 la port cau hinh tren tomcat)
-Dat debug tren eclipse		(Neu thay vao debug la ok)
