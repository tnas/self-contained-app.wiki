<!--![](https://github.com/tnas/self-contained-app/blob/e10312095ebb133ee5aee7a023ca5052d223f34a/webapp/engsoftware/images/logo.png)-->

# Plano de Aula
- Arquivo para download: [Plano de Aula](files/Plano_de_Aula.pdf)

**Professor:** Thiago Nascimento Rodrigues
| Curso    | Disciplina | Período |
| :--------: | :-------: | :-------: |
| Engenharia de Software | Prática Profissional em Programação  | 4º | 

### Tema
Modelo Cliente-Servidor e Java Servlets

### Justificativa
O modelo cliente-servidor fundamenta o funcionamento de aplicações que trocam dados através da Internet. Java é uma das linguagens de programação amplamente difundida no desenvolvimento de sistemas voltados para Web. Servlets constituem os elementos básicos da linguagem para viabilizar o envio e recebimento de requisições na rede. 

### Ementa 
Modelo cliente-servidor; elementos de uma URL; protocolo HTTP; documentos HTML com CSS e JavaScript; arquitetura geral da linguagem Java para Web; Java Servlets; frameworks e ferramentas Java para programação profissional.

### Objetivos

#### Gerais
- Desenvolver a capacidade de localizar e avaliar tecnologias atuais e emergentes para o desenvolvimento de aplicações para a Web. 
- Entender o funcionamento de servidores Web e como páginas e aplicações para a Web são servidas. 

#### Específicos
- Entender o funcionamento do mecanismo de requisições HTTP na Web. 
- Conhecer como uma página da Web se interliga com elementos de estilo CSS e agrega comportamento dinâmico com JavaScript.
- Desenvolver sistemas voltados para a web utilizando tecnologias Java como Servlet e JSP. 

### Metodologia de Ensino
- Exposição de conteúdo teórico por meio de slides (wiki), recursos audiovisuais complementares (YouTube) e material disponível na Internet.
- Atividades práticas de execução de comandos e interações com aplicação Java de exemplo.

### Equipamentos
- Computador com acesso à Internet
- Datashow

## Bibliografia 
- QIAN, K et al. Desenvolvimento Web Java. São Paulo: LTC, 2010. 
- BASHAM, B.; SIERRA, K.; BATES, B. Use a Cabeça Servlets e JSP. Rio de Janeiro: Alta Books, 2008.
- LUCKOW, D.H.; MELO, A.A. Programação Java para a Web. São Paulo: Novatec, 2010
- NETO, A.S. Java na Web. Rio de Janeiro: Ciência Moderna, 2011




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

```java
var servlet = new HttpServlet() {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        try (var writer = resp.getWriter()) {
            writer.println("<html><title>Welcome</title><body>");
            writer.println("<h1>Bem vindos!</h1>");
            writer.println("</body></html>");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
};
```
[[/images/practice.png|Prática]] **Servlets Na Prática**
1. Baixar [Aplicação de Exemplo](https://github.com/tnas/self-contained-app/releases/tag/v1.0.0)
2. Descompactar arquivo _self-contained-app-1.0.0.zip_ (`tar -xvf self-contained-app-1.0.0.zip`) 
3. Executar script `run.bat` (Windows) ou `run.sh` (Linux)
3. Acessar página com HTML puro [http://localhost:8080/ola](http://localhost:8080/ola)
4. Acessar página com HTML+CSS [http://localhost:8080/engsoftware/](http://localhost:8080/engsoftware/)

# Frameworks e Ferramentas
[[/images/frameworks.png|Frameworks]]
