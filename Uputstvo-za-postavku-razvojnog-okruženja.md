### **1. Instalirati Eclipse IDE for Java Developers**

Softver možete preuzeti s lokacije:
http://eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2

### **2. Instalacija Maven-a**

Softver možete preuzeti s lokacije: 
https://maven.apache.org/download.cgi

Raspakovati arhivu. Definisati JAVA_HOME sistemsku varijablu na lokaciju gdje nam je instaliran JDK. Za Windows je to u Control Panel > System > Advanced System Settings > Advanced > Environment Variables. U dijelu System Variables kliknemo na New… U polje Variable Name stavljamo JAVA_HOME, a u Variable Value npr. C:\Program Files\Java\jdk1.7.0_51, odnosno lokaciju gdje je instaliran Java JDK. Na istom mjestu u varijablu PATH moramo dodati putanju bin direktorija od Maven-a. Na kraj PATH-a dodamo: C:\apache-maven-3.3.1\bin.

### **3. Baza podataka**

Hibernate Tools

U Eclipse okruženju izabrati Help → New Software → Add i unijeti lokaciju http://download.jboss.org/jbosstools/updates/stable/luna/. Izabrati Hibernate Tools paket. 

MySQL 

Za podršku sa radom baze podataka potrebno je instalirati WampServer ili MySQL workbench. 
Iste možete preuzeti s lokacija:
- Wamp server: http://www.wampserver.com/en/
- MySQL workbench: https://dev.mysql.com/downloads/workbench/
