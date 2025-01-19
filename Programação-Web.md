# Modelo Cliente-Servidor
[[/images/modelo-cliente-servidor.png|Modelo Cliente-Servidor]]

# Ativos Cliente-Servidor
[[/images/ativos-cliente-servidor.png|Ativos da Arquitetura Cliente-Servidor]]

[[/images/practice.png|Prática]] **_Domain Name System_**
- Tradução **Domínio** -> **Endereço IP**  (Windows/Linux): Comando `nslookup`

# Uniform Resource Locator
[[/images/url.png|URL]]

[[/images/think.png|Para Pensar]] **_World Wide Web_**
- Diferencia os vários tipos de serviços hospedados em um mesmo domínio (_ftp.unibrasil.com.br_)
- Servidores DNS são capazes de redirecionar _exemplo.com.br_ para _www.exemplo.com.br_

[[/images/practice.png|Prática]] **No Navegador**
- Acessar **unibrasil.com.br** -> Redirecionamento para **https://www.unibrasil.com.br/home-portal/** 

# Hypertext Transfer Protocol
[[/images/http.png|URL]]

# Documento Web
[[/images/html-document.png|Documento Web]]

[[/images/youtube.png|Youtube]] **CTLR+Clique**
- [A Diferenca Entre HTML, CSS e Javascript](https://youtu.be/dVMyDBXcOI4?si=Y9t1VGoUDZI5CXaN)

# HTML + CSS + JavaScript
[[/images/web-page.png|Página Web]]

# Java Web
[[/images/servlets.png|Servlets]]

[[/images/www.png|Website]] **CTRL+Clique:** **_Servlet Containers_**
- [Apache Tomcat](https://tomcat.apache.org/)
- [Eclipse Jetty](https://jetty.org/)
- [Undertow](https://undertow.io/)

# Servlet Java
[[/images/java-servlet.png|Jav Servlet]]

`
    var servlet = new HttpServlet() {

        @Override
        protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
            try (var writer = resp.getWriter()) {
                writer.println("<html><title>Welcome</title><body>");
                writer.println("<h1>Bem vindos &agrave; etapa pr&aacute;tica da <b>prova did&aacute;tica</b>!</h1>");
                writer.println("</body></html>");
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    };
`
[[/images/practice.png|Prática]] **Servlets Na Prática**
1. Baixar [Aplicação de Exemplo](https://github.com/tnas/self-contained-app/releases/tag/v1.0.0)
2. Descompactar arquivo _self-contained-app-1.0.0.zip_ (`tar -xvf self-contained-app-1.0.0.zip`) 
3. Executar script `run.bat` (Windows) ou `run.sh` (Linux)
3. Acessar página com HTML puro [http://localhost:8080/ola](http://localhost:8080/ola)
4. Acessar página com HTML+CSS [http://localhost:8080/engsoftware/](http://localhost:8080/engsoftware/)

# Frameworks e Ferramentas
[[/images/frameworks.png|Frameworks]]
