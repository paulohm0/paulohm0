Desenvolvedor **Spring Boot** e **Flutter**, formado em ADS e pós-graduado em Engenharia de Software. Já levei um app até a Google Play e agora estou construindo uma API. A ideia é ir até a nuvem com ela.

![Flutter][flutter] ![Dart][dart] ![Firebase][firebase] ![Bloc][bloc]<br>
![Java][java] ![Spring Boot][spring-boot] ![Spring Security][spring-security] ![RabbitMQ][rabbitmq] ![JUnit5][junit5]<br>
![PostgreSQL][postgresql] ![Docker][docker]<br>
![Testes][testes] ![Git][git] ![IA][ia]

**Estudando agora:**
- Mensageria com RabbitMQ e observabilidade
- Claude Code com subagents e MCP no fluxo de desenvolvimento
- RAG e integração de LLMs com Spring AI

Em busca da primeira oportunidade profissional como desenvolvedor.<br>
[→ LinkedIn](https://www.linkedin.com/in/paulohmo/)

---

<h3 align="center" style="border-bottom: none; padding-bottom: 0;">🗂 Projetos em Destaque</h3>

### AutoLog

![Flutter][flutter] ![Firebase][firebase] [![Google Play][google-play]](https://play.google.com/store/apps/details?id=dev.paulo.autolog_app)

Aplicativo mobile para controle de manutenções veiculares — histórico de serviços, troca de óleo/bateria e gastos por veículo. O objetivo foi ir além de "só fazer funcionar": aplicar Clean Architecture com boas práticas, e percorrer o fluxo real de publicação em loja — identidade visual, assinatura de release, política de privacidade, monitoramento de erros em produção, teste fechado com usuários reais e publicação na Google Play.

- **Stack:** Flutter/Dart · Firebase (Auth, Firestore, Crashlytics) · flutter_bloc (Cubit) · get_it · dartz
- **Arquitetura:** Clean Architecture em 4 camadas, Repository Pattern, isolamento de dados por usuário via regras de segurança do Firestore
- **Testes:** unitários, widget e de repositório contra Firestore simulado (mocktail · bloc_test · fake_cloud_firestore)

**[→ Repositório](https://github.com/paulohm0/autolog_app)**<br>
**[→ Google Play](https://play.google.com/store/apps/details?id=dev.paulo.autolog_app)**

<p>
  <img src="https://github.com/user-attachments/assets/52613776-cdcf-428a-9e12-9fca6d897692" width="100" />
  <img src="https://github.com/user-attachments/assets/15c33df3-dbdd-473a-a75b-e85a0dbe6749" width="100" />
  <img src="https://github.com/user-attachments/assets/ab639023-1e84-4b71-8c9a-598ab2f3160e" width="100" />
  <img src="https://github.com/user-attachments/assets/62435743-8b0c-409e-9ee5-bb8e0dc98688" width="100" />
</p>

---

### Sentinel API

![Spring Boot][spring-boot] ![PostgreSQL][postgresql] ![Docker][docker] ![Em desenvolvimento][em-desenvolvimento]

API REST para gestão de imóveis alugados — condomínios, apartamentos, inquilinos e contratos, pensada pra substituir o controle manual em planilha. O objetivo foi ir além de "só fazer funcionar": aplicar arquitetura em camadas por domínio, autenticação stateless com JWT, escopo de dado por dono do recurso e cobertura de testes automatizados.

- **Stack:** Java 21 · Spring Boot · Spring Security (JWT) · Spring Data JPA/Hibernate · PostgreSQL · Docker
- **Arquitetura:** módulos por domínio em camadas (entity/repository/service/controller/dto), soft delete como padrão em toda a API, escopo de dado por dono do recurso e tratamento de erros centralizado
- **Testes:** unitários de service e controller (JUnit 5 · Mockito)
- **Status:** Em desenvolvimento ativo 🚧

Mais informações no readme do projeto: **[→ Repositório](https://github.com/paulohm0/sentinel_api)**

---

<h3 align="center" style="border-bottom: none; padding-bottom: 0;">🗂 Outros Projetos</h3>

### ⚙️ Backend

<table>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/orderflow"><b>OrderFlow · Gestão de pedidos</b></a></p>
      <p><small><small>API REST de pedidos e usuários com autenticação JWT, mensageria assíncrona com RabbitMQ e eventos em tempo real para o front via SSE.</small></small></p>
      <code>Java 21</code> <code>Spring Boot 4</code> <code>Spring Security</code> <code>JWT</code> <code>PostgreSQL</code> <code>RabbitMQ</code> <code>Docker</code>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/investments-aggregator"><b>Investments Aggregator</b></a></p>
      <p><small><small>API de carteiras de investimento que calcula o valor total em tempo real com cotações da Brapi. Refatorada para Clean Architecture e DDD.</small></small></p>
      <code>Java 17</code> <code>Spring Boot 4</code> <code>OpenFeign</code> <code>MySQL</code> <code>Swagger</code> <code>DDD</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/latency-tracker_api"><b>Latency Tracker API</b></a></p>
      <p><small><small>Lê arquivos de log (.xlsx, .csv, .txt) de tempos em tempos, classifica os endpoints pelo tempo de resposta e mostra os gargalos com filtro e paginação.</small></small></p>
      <code>Java 21</code> <code>Spring Boot 4</code> <code>Apache POI</code> <code>Strategy</code> <code>Factory</code>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

### 📱 Mobile

<table>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/kinvo-mobile-test"><b>Kinvo · Carteira de investimentos</b></a></p>
      <p><small><small>App com telas de ações, fundos e previdência consumindo API REST. Cada tela trata os estados de carregamento, erro sem internet e lista vazia.</small></small></p>
      <code>Flutter</code> <code>Provider</code> <code>Dio</code> <code>MVVM</code> <code>Clean Architecture</code>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/techtaste-app"><b>TechTaste · Delivery de comida</b></a></p>
      <p><small><small>Começou na Imersão Mobile da Alura e continuei sozinho: filtro por categorias, checkout que envia o resumo do pedido pelo WhatsApp e busca de restaurantes com a OpenAI.</small></small></p>
      <code>Flutter</code> <code>Provider</code> <code>MVVM</code> <code>OpenAI API</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/wemovies-mobile-test"><b>WeMovies · E-commerce de filmes</b></a></p>
      <p><small><small>E-commerce simplificado feito do zero, com o fluxo Home → Carrinho → Compra realizada e imagens em cache.</small></small></p>
      <code>Flutter</code> <code>Dio</code> <code>MVVM</code> <code>Repository Pattern</code>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://github.com/paulohm0/telemedicina-mobile-test"><b>Portal Telemedicina · Especialistas</b></a></p>
      <p><small><small>Lista de especialistas com tela de detalhes, navegação nomeada, tratamento de erros da API e ligação direta pelo app.</small></small></p>
      <code>Flutter</code> <code>Dio</code> <code>Repository Pattern</code> <code>url_launcher</code>
    </td>
  </tr>
</table>

<!-- badges -->
[flutter]: https://img.shields.io/badge/flutter-555555?style=for-the-badge&logo=flutter&logoColor=26BEFD
[dart]: https://img.shields.io/badge/dart-555555?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBmaWxsPSIjMDBjNGIzIiBkPSJNMzUuMiAzNC45bC04LjMtOC4zdjU5LjdsLjEgMi44YzAgMS4zLjIgMi44LjcgNC4zbDY1LjYgMjMuMSAxNi4zLTcuMi03NC40LTc0LjR6Ii8%2BPHBhdGggZD0iTTI3LjcgOTMuNHptODEuOSAxNS45bC0xNi4zIDcuMi02NS40LTIzLjFjMS4zIDQuOCA0IDEwLjEgNyAxMy4ybDIxLjMgMjEuMiA0Ny42LjEgNS44LTE4LjZ6IiBmaWxsPSIjMjJkM2M1Ii8%2BPHBhdGggZmlsbD0iIzAwNzVjOSIgZD0iTTEuNyA2NS4xQy0uNCA2Ny4zLjcgNzIgNCA3NS41bDE0LjcgMTQuOCA5LjIgMy4zYy0uMy0xLjUtLjctMy0uNy00LjNsLS4xLTIuOC0uMi01OS44bTgyLjcgODIuNmw3LjItMTYuNC0yMy02NS42Yy0xLjUtLjMtMy0uNi00LjMtLjdsLTIuOS0uMS01OS42LjEiLz48cGF0aCBkPSJNOTMuNiAyNy4zYy4yIDAgLjIgMCAwIDAgLjIgMCAuMiAwIDAgMHptMTYgODJsMTcuNy01LjhWNTQuOGwtMjAuNC0yMC41Yy0zLTMtOC4zLTUuOC0xMy4yLTdsMjMuMSA2NS42IiBmaWxsPSIjMDBhOGUxIi8%2BPHBhdGggZmlsbD0iIzAwYzRiMyIgZD0iTTkwLjUgMTguMkw3NS43IDMuNWMtMy40LTMuNC04LTQuNC0xMC40LTIuM0wyNi45IDI2LjZoNTkuNWwyLjkuMWMxLjMgMCAyLjguMiA0LjMuN2wtMy4xLTkuMnoiLz48L3N2Zz4%3D
[firebase]: https://img.shields.io/badge/firebase-555555?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBmaWxsPSIjZmZhMDAwIiBkPSJNMTcuNDc0IDEwMy4yNzYgMzMuMjI5IDIuNDYyYTIuOTEgMi45MSAwIDAgMSA1LjQ0LS45MjRsMTYuMjk0IDMwLjM5IDYuNDk0LTEyLjM2NmEyLjkxIDIuOTEgMCAwIDEgNS4xNSAwbDQzLjk3IDgzLjcxNEgxNy40NzRaIi8%2BPHBhdGggZmlsbD0iI2Y1N2MwMCIgZD0iTTcxLjkwMyA2NC4wMDUgNTQuOTU1IDMxLjkxM2wtMzcuNDgxIDcxLjM2M1oiLz48cGF0aCBmaWxsPSIjZmZjYTI4IiBkPSJNMTEwLjU3NyAxMDMuMjc2IDk4LjUxIDI4LjYwNGEyLjkxMyAyLjkxMyAwIDAgMC0xLjk4NC0yLjI4NiAyLjkwNiAyLjkwNiAwIDAgMC0yLjk0LjcxNGwtNzYuMTEyIDc2LjI0MyA0Mi4xMTUgMjMuNjE4YTguNzI4IDguNzI4IDAgMCAwIDguNTEgMGw0Mi40NzgtMjMuNjE4WiIvPjxwYXRoIGZpbGw9IiNmZmYiIGZpbGwtb3BhY2l0eT0iLjIiIGQ9Ik05OC41MSAyOC42MDRhMi45MTMgMi45MTMgMCAwIDAtMS45ODQtMi4yODYgMi45MDYgMi45MDYgMCAwIDAtMi45NC43MTNMNzguNDc5IDQyLjE3OCA2Ni42IDE5LjU2MmEyLjkxIDIuOTEgMCAwIDAtNS4xNSAwbC02LjQ5NCAxMi4zNjVMMzguNjYyIDEuNTM4QTIuOTEgMi45MSAwIDAgMCAzNS42MDUuMDQ0YTIuOTA3IDIuOTA3IDAgMCAwLTIuMzg0IDIuNDI1TDE3LjQ3NCAxMDMuMjc2aC0uMDUxbC4wNS4wNTguNDE1LjIwNCA3NS42NzYtNzUuNzY0YTIuOTEgMi45MSAwIDAgMSA0LjkzMiAxLjU3MWwxMS45NjUgNzQuMDAzLjExNi0uMDczTDk4LjUxIDI4LjYwM1ptLTgwLjg5OCA3NC41MzRMMzMuMjI4IDMuMTgyQTIuOTEgMi45MSAwIDAgMSAzNS42MTMuNzU2YTIuOTExIDIuOTExIDAgMCAxIDMuMDU3IDEuNDk1bDE2LjI5MiAzMC4zOSA2LjQ5NS0xMi4zNjZhMi45MSAyLjkxIDAgMCAxIDUuMTUgMEw3OC4yNDUgNDIuNDEgMTcuNjEgMTAzLjEzOFoiLz48cGF0aCBmaWxsPSIjYTUyNzE0IiBkPSJNNjguMDk5IDEyNi4xOGE4LjcyOCA4LjcyOCAwIDAgMS04LjUxIDBsLTQyLjAxNS0yMy41NS0uMTAyLjY0NyA0Mi4xMTUgMjMuNjFhOC43MjggOC43MjggMCAwIDAgOC41MSAwbDQyLjQ4LTIzLjYxLS4xMS0uNjctNDIuMzcgMjMuNTc1eiIgb3BhY2l0eT0iLjIiLz48L3N2Zz4%3D
[bloc]: https://img.shields.io/badge/bloc_/_cubit-555555?style=for-the-badge&logo=flutter&logoColor=26BEFD
[java]: https://img.shields.io/badge/java-555555?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBmaWxsPSIjMDA3NEJEIiBkPSJNNDcuNjE3IDk4LjEycy00Ljc2NyAyLjc3NCAzLjM5NyAzLjcxYzkuODkyIDEuMTMgMTQuOTQ3Ljk2OCAyNS44NDUtMS4wOTIgMCAwIDIuODcxIDEuNzk1IDYuODczIDMuMzUxLTI0LjQzOSAxMC40Ny01NS4zMDgtLjYwNy0zNi4xMTUtNS45Njl6bS0yLjk4OC0xMy42NjVzLTUuMzQ4IDMuOTU5IDIuODIzIDQuODA1YzEwLjU2NyAxLjA5MSAxOC45MSAxLjE4IDMzLjM1NC0xLjYgMCAwIDEuOTkzIDIuMDI1IDUuMTMyIDMuMTMxLTI5LjU0MiA4LjY0LTYyLjQ0Ni42OC00MS4zMDktNi4zMzZ6Ii8%2BPHBhdGggZmlsbD0iI0VBMkQyRSIgZD0iTTY5LjgwMiA2MS4yNzFjNi4wMjUgNi45MzUtMS41OCAxMy4xNy0xLjU4IDEzLjE3czE1LjI4OS03Ljg5MSA4LjI2OS0xNy43NzdjLTYuNTU5LTkuMjE1LTExLjU4Ny0xMy43OTIgMTUuNjM1LTI5LjU4IDAgLjAwMS00Mi43MzEgMTAuNjctMjIuMzI0IDM0LjE4N3oiLz48cGF0aCBmaWxsPSIjMDA3NEJEIiBkPSJNMTAyLjEyMyAxMDguMjI5czMuNTI5IDIuOTEtMy44ODggNS4xNTljLTE0LjEwMiA0LjI3Mi01OC43MDYgNS41Ni03MS4wOTQuMTcxLTQuNDUxLTEuOTM4IDMuODk5LTQuNjI1IDYuNTI2LTUuMTkyIDIuNzM5LS41OTMgNC4zMDMtLjQ4NSA0LjMwMy0uNDg1LTQuOTUzLTMuNDg3LTMyLjAxMyA2Ljg1LTEzLjc0MyA5LjgxNSA0OS44MjEgOC4wNzYgOTAuODE3LTMuNjM3IDc3Ljg5Ni05LjQ2OHpNNDkuOTEyIDcwLjI5NHMtMjIuNjg2IDUuMzg5LTguMDMzIDcuMzQ4YzYuMTg4LjgyOCAxOC41MTguNjM4IDMwLjAxMS0uMzI2IDkuMzktLjc4OSAxOC44MTMtMi40NzQgMTguODEzLTIuNDc0cy0zLjMwOCAxLjQxOS01LjcwNCAzLjA1M2MtMjMuMDQyIDYuMDYxLTY3LjU0NCAzLjIzOC01NC43MzEtMi45NTggMTAuODMyLTUuMjM5IDE5LjY0NC00LjY0MyAxOS42NDQtNC42NDN6bTQwLjY5NyAyMi43NDdjMjMuNDIxLTEyLjE2NyAxMi41OTEtMjMuODYgNS4wMzItMjIuMjg1LTEuODQ4LjM4NS0yLjY3Ny43Mi0yLjY3Ny43MnMuNjg4LTEuMDc5IDItMS41NDNjMTQuOTUzLTUuMjU1IDI2LjQ1MSAxNS41MDMtNC44MjMgMjMuNzI1IDAtLjAwMi4zNTktLjMyNy40NjgtLjYxN3oiLz48cGF0aCBmaWxsPSIjRUEyRDJFIiBkPSJNNzYuNDkxIDEuNTg3Uzg5LjQ1OSAxNC41NjMgNjQuMTg4IDM0LjUxYy0yMC4yNjYgMTYuMDA2LTQuNjIxIDI1LjEzLS4wMDcgMzUuNTU5LTExLjgzMS0xMC42NzMtMjAuNTA5LTIwLjA3LTE0LjY4OC0yOC44MTVDNTguMDQxIDI4LjQyIDgxLjcyMiAyMi4xOTUgNzYuNDkxIDEuNTg3eiIvPjxwYXRoIGZpbGw9IiMwMDc0QkQiIGQ9Ik01Mi4yMTQgMTI2LjAyMWMyMi40NzYgMS40MzcgNTctLjggNTcuODE3LTExLjQzNiAwIDAtMS41NzEgNC4wMzItMTguNTc3IDcuMjMxLTE5LjE4NiAzLjYxMi00Mi44NTQgMy4xOTEtNTYuODg3Ljg3NCAwIC4wMDEgMi44NzUgMi4zODEgMTcuNjQ3IDMuMzMxeiIvPjwvc3ZnPg%3D%3D
[spring-boot]: https://img.shields.io/badge/spring_boot-555555?style=for-the-badge&logo=springboot&logoColor=6DB33F
[spring-security]: https://img.shields.io/badge/spring_security-555555?style=for-the-badge&logo=springsecurity&logoColor=6DB33F
[rabbitmq]: https://img.shields.io/badge/rabbitmq-555555?style=for-the-badge&logo=rabbitmq&logoColor=FF6600
[junit5]: https://img.shields.io/badge/junit_5-555555?style=for-the-badge&logo=junit5&logoColor=25A162
[postgresql]: https://img.shields.io/badge/postgresql-555555?style=for-the-badge&logo=postgresql&logoColor=699EFF
[docker]: https://img.shields.io/badge/docker-555555?style=for-the-badge&logo=docker&logoColor=2496ED
[testes]: https://img.shields.io/badge/testes_automatizados-555555?style=for-the-badge&logo=checkmarx&logoColor=54B848
[git]: https://img.shields.io/badge/git-555555?style=for-the-badge&logo=git&logoColor=F05032
[ia]: https://img.shields.io/badge/ia_aplicada-555555?style=for-the-badge&logo=claude&logoColor=D97757
[google-play]: https://img.shields.io/badge/google_play-publicado-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white
[em-desenvolvimento]: https://img.shields.io/badge/em_desenvolvimento-yellow?style=for-the-badge
