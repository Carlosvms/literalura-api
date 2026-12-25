<div align="center">
  <img src="docs/badge-literalura.png" alt="Badge LiterAlura - Oracle Next Education (ONE)" width="220" />

  <h1>LiterAlura</h1>
  <p>
    Catálogo de livros via linha de comando (CLI) construído com Java e Spring Boot, integrado à API pública <a href="https://gutendex.com/">Gutendex</a> e persistência em PostgreSQL.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
    <img src="https://img.shields.io/badge/Spring_Boot-4.2.0-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot 4.2.0" />
    <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white" alt="Maven" />
  </p>
</div>

---

## Sobre o Projeto

Projeto desenvolvido como desafio da formação **ONE (Oracle Next Education) + Alura**. O objetivo é consumir dados literários da API Gutendex, estruturar o domínio em camadas com Spring Data JPA e disponibilizar consultas e filtros persistidos em banco relacional.

<!--
TODO: descomentar e ajustar após concluir o menu CLI:
- Buscar livro pelo título (consulta na Gutendex e persistência local)
- Listar livros registrados
- Listar autores registrados
- Listar autores vivos em um determinado ano
- Listar livros por idioma
-->

---

## Arquitetura e Modelagem

Os arquivos fonte dos diagramas estão versionados em [`docs/`](docs/):

- Fluxo da aplicação: [`docs/arquitetura.mmd`](docs/arquitetura.mmd)
- Modelo Entidade-Relacionamento (MER): [`docs/banco-mer.mmd`](docs/banco-mer.mmd)

### Diagrama de Arquitetura

<!--
TODO: inserir aqui o diagrama de arquitetura (exportado do Excalidraw em docs/ ou bloco mermaid de docs/arquitetura.mmd):

![Arquitetura do LiterAlura](docs/arquitetura.png)

```mermaid
...
```
-->

### Modelo Entidade-Relacionamento (Banco de Dados)

<!--
TODO: inserir aqui o MER do banco (exportado do Excalidraw em docs/ ou bloco mermaid de docs/banco-mer.mmd):

![MER do LiterAlura](docs/banco-mer.png)

```mermaid
...
```
-->

---

## Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 4.2.0** (`spring-boot-starter-data-jpa`)
- **PostgreSQL** (banco principal em runtime)
- **H2 Database** (banco em memória para testes)
- **Maven Wrapper** (`mvnw` / `mvnw.cmd`)
- **Gutendex API** (`https://gutendex.com/books/`)

---

## Pré-requisitos e Configuração

1. **Java 21** instalado.
2. **PostgreSQL** em execução com um banco criado para a aplicação.
3. Defina as variáveis de ambiente exigidas em [`application.properties`](src/main/resources/application.properties):

```bash
DB_URL=jdbc:postgresql://localhost:5432/literalura
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha
```

Variáveis opcionais (já possuem valores padrão):

```bash
GUTENDEX_BASE_URL=https://gutendex.com/books/
GUTENDEX_CONNECT_TIMEOUT=3s
GUTENDEX_READ_TIMEOUT=5s
```

<!--
TODO: atualizar esta seção caso passe a usar .env, Docker Compose ou perfis do Spring (dev/prod).
-->

---

## Como Executar

### Executar a aplicação

**Linux / macOS:**
```bash
./mvnw spring-boot:run
```

**Windows (PowerShell):**
```powershell
.\mvnw.cmd spring-boot:run
```

### Executar os testes

```bash
./mvnw test
```

<!--
TODO: adicionar print ou GIF da execução no terminal após finalizar a CLI:
![Execução no terminal](docs/demo-cli.png)
-->
