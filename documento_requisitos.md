# Documento de Requisitos — Barbara.dev

## 1. Visão geral

O projeto é uma página web de portfólio pessoal voltada à apresentação de conhecimentos em **IA generativa aplicada à programação**, formação acadêmica, tecnologias, projetos desenvolvidos e canais de contato.

A página é construída em HTML, utiliza **Tailwind CSS via CDN**, Material Symbols e fontes Google Fonts. O conteúdo está estruturado como uma página única com navegação por âncoras.

> **Base da análise:** `index.html`. Requisitos abaixo são derivados do conteúdo e comportamento identificáveis no arquivo. Funcionalidades não implementadas no HTML são sinalizadas como lacunas.

---

## 2. Objetivo do sistema

O sistema deve apresentar um portfólio profissional/técnico que permita ao visitante:

- Conhecer o perfil e a proposta profissional da autora.
- Conhecer a formação em IA e programação.
- Visualizar tecnologias e conhecimentos.
- Consultar projetos desenvolvidos.
- Acessar informações de contato/perfil profissional.
- Navegar entre as seções da página.

---

## 3. Estrutura funcional

A aplicação possui as seguintes áreas principais:

1. **Cabeçalho e navegação**
2. **Início / Hero**
3. **Sobre o curso**
4. **Tecnologias e conhecimentos**
5. **Projetos desenvolvidos**
6. **Sobre mim / Contato**
7. **Rodapé**

---

## 4. Requisitos funcionais

### RF-01 — Exibir cabeçalho fixo

O sistema deve exibir um cabeçalho fixo no topo da página contendo:

- Identidade textual `Barbara.dev`.
- Menu de navegação.
- Indicador visual de perfil.

O cabeçalho deve permanecer sobreposto ao conteúdo durante a rolagem.

### RF-02 — Navegação entre seções

O sistema deve disponibilizar navegação por âncoras para:

- Início (`#inicio`)
- Sobre (`#sobre`)
- Conhecimentos (`#conhecimentos`)
- Projetos (`#projetos`)
- Certificação (`#certificacao`)
- Contato (`#contato`)

**Observação:** a opção `Certificação` aponta para `#certificacao`, porém não existe uma seção correspondente no HTML analisado.

### RF-03 — Exibir seção inicial

A seção inicial deve apresentar:

- Identificação do portfólio como `IA & Programação`.
- Título sobre IA generativa aplicada à programação.
- Descrição da formação realizada no SENAI Ary Torres.
- Referência à mentoria do Prof. Leandro Toniati.
- Imagem/representação visual da autora.
- Tags visuais para IA, Python e Java.
- Indicador visual de status.
- Indicador de rolagem.

### RF-04 — Ação para explorar projetos

A seção inicial deve disponibilizar o botão `Explorar projetos`.

**Lacuna:** no HTML fornecido, o botão é um elemento `<button>` sem evento JavaScript ou link associado. Portanto, não há implementação funcional identificável para navegação automática até projetos.

### RF-05 — Ação para conhecer o curso

A seção inicial deve disponibilizar o botão `Conhecer o curso`.

**Lacuna:** o botão não possui link ou evento JavaScript implementado no arquivo analisado.

### RF-06 — Exibir informações do curso

A seção `Sobre o Curso` deve apresentar:

- Instituição: SENAI Ary Torres.
- Carga horária: 48 horas.
- Mentor: Prof. Leandro Toniati.
- Foco: IA + Programação.

### RF-07 — Exibir conhecimentos e tecnologias

A seção `Tecnologias e Conhecimentos` deve apresentar:

- Conceitos de IA.
- Machine Learning.
- IA Generativa.
- Python.
- Games com HTML/CSS/JS.
- GitHub.
- Java + IA.
- APIs.

### RF-08 — Exibir projetos

A seção `Projetos Desenvolvidos` deve apresentar três projetos:

#### RF-08.1 — Snake Game

Deve apresentar:

- Nome: Snake Game.
- Tecnologias: HTML5 e JavaScript.
- Uso de ChatGPT no desenvolvimento.
- Descrição do projeto.
- Botão `Ver Projeto`.

#### RF-08.2 — ChatBot com IA

Deve apresentar:

- Nome: ChatBot com IA.
- Python.
- OpenAI API.
- Contexto de conversação.
- Descrição do projeto.
- Botão `Ver Projeto`.

#### RF-08.3 — Dev Assistido por IA

Deve apresentar:

- Nome: Dev Assistido por IA.
- Java.
- Copilot.
- ChatGPT.
- Uso de IA para refatoração, documentação e testes unitários.
- Botão `Ver Projeto`.

### RF-09 — Ação para visualizar projetos

Cada projeto deve disponibilizar um botão `Ver Projeto`.

**Lacuna:** os três botões são `<button>` sem links ou eventos JavaScript no HTML fornecido. Não é possível identificar uma implementação funcional de abertura dos projetos.

### RF-10 — Exibir perfil pessoal

A seção `Sobre Mim` deve apresentar:

- Perfil como entusiasta de tecnologia.
- Interesse na aplicação de IA ao desenvolvimento de software.
- Visão da IA como copiloto do programador.
- Competências comportamentais:
  - Adaptabilidade.
  - Resolução de Problemas.
  - Aprendizado Contínuo.

### RF-11 — Acessar LinkedIn

A seção de perfil deve disponibilizar o botão `Conectar no LinkedIn`.

**Lacuna:** o botão não possui URL nem evento associado no HTML analisado.

### RF-12 — Exibir rodapé

O rodapé deve apresentar:

- Identificação `AI × CODE × CREATE`.
- Mensagem de desenvolvimento com curiosidade, código e IA.
- Nome `Barbara Barros`.
- Links para LinkedIn e GitHub.
- Copyright de 2024.

**Lacuna:** os links de LinkedIn e GitHub utilizam `href="#"`, portanto não apontam para endereços externos identificáveis.

---

## 5. Principais funções

O HTML não contém funções JavaScript declaradas. Portanto, **não existem funções de negócio ou funções JavaScript implementadas identificáveis no arquivo**.

Os comportamentos presentes são majoritariamente providos por HTML e CSS/Tailwind.

### Comportamentos funcionais identificáveis

| Comportamento | Implementação |
|---|---|
| Navegação por seção | Links HTML com `href="#..."` |
| Rolagem suave | CSS `scroll-behavior: smooth` |
| Cabeçalho fixo | CSS/Tailwind `fixed` |
| Responsividade | Classes Tailwind com breakpoints |
| Animações visuais | Classes Tailwind/CSS |
| Hover de elementos | Classes Tailwind |
| Indicador de rolagem | CSS/Tailwind + animação |
| Imagem de perfil | `background-image` externo |

Não há código JavaScript próprio no documento para controlar esses comportamentos.

---

## 6. Principais classes/componentes

O arquivo não define classes JavaScript ou classes CSS próprias com nome semântico. A estrutura é composta principalmente por elementos HTML e classes utilitárias do Tailwind CSS.

### Componentes lógicos identificados

#### Header
Responsável pela identidade e navegação principal.

Elementos:
- `header`
- identidade `Barbara.dev`
- `nav`
- links de seção
- indicador de perfil

#### Hero
Responsável pela apresentação inicial do portfólio.

Elementos:
- título principal
- descrição
- ações
- imagem
- tags tecnológicas
- indicador de scroll

#### CourseInfo
Representado pela seção `#sobre`.

Responsável por informações da formação.

Dados:
- instituição
- carga horária
- mentor
- foco

#### KnowledgeGrid
Representado pela seção `#conhecimentos`.

Responsável por listar tecnologias e conhecimentos.

#### ProjectGrid
Representado pela seção `#projetos`.

Responsável pela apresentação dos projetos.

Subcomponentes:
- `Snake Game`
- `ChatBot com IA`
- `Dev Assistido por IA`

#### ProfileContact
Representado pela seção `#contato`.

Responsável pelo perfil pessoal e informações de contato.

#### TerminalProfile
Bloco visual que simula um terminal e apresenta competências.

#### Footer
Responsável pelas informações finais e links externos.

---

## 7. Dados e conteúdo

### Formação

| Campo | Valor |
|---|---|
| Instituição | SENAI Ary Torres |
| Carga horária | 48 Horas |
| Mentor | Prof. Leandro Toniati |
| Foco | IA + Programação |

### Tecnologias

- Conceitos de IA
- Machine Learning
- IA Generativa
- Python
- HTML
- CSS
- JavaScript
- GitHub
- Java
- APIs
- OpenAI API
- Copilot
- ChatGPT

### Projetos

| Projeto | Tecnologias | Objetivo descrito |
|---|---|---|
| Snake Game | HTML5, JS, ChatGPT | Demonstrar geração de código front-end |
| ChatBot com IA | Python, OpenAI API | Chatbot com contexto de conversação |
| Dev Assistido por IA | Java, Copilot, ChatGPT | Refatoração, documentação e testes |

---

## 8. Requisitos de interface

### RI-01 — Tema visual

A interface deve utilizar tema predominantemente escuro, com destaque para:

- Verde neon.
- Azul/ciano.
- Tons escuros de superfície.

### RI-02 — Tipografia

O projeto utiliza:

- **Inter** para textos.
- **JetBrains Mono** para títulos, labels e elementos com estética de código.

### RI-03 — Responsividade

A interface deve adaptar sua estrutura para diferentes tamanhos de tela utilizando breakpoints do Tailwind CSS.

O menu principal, por exemplo, é ocultado em telas menores e exibido a partir do breakpoint `md`.

### RI-04 — Navegação visual

A navegação deve possuir indicação visual do item ativo.

### RI-05 — Animações

A interface utiliza animações para:

- Pulsação do título.
- Movimento do indicador de scroll.
- Movimento das tags sobre a imagem.
- Efeitos de hover.
- Transições de elementos.

---

## 9. Dependências externas

O HTML utiliza recursos externos:

- Tailwind CSS via `cdn.tailwindcss.com`.
- Google Fonts.
- Material Symbols.
- Imagem externa hospedada em `lh3.googleusercontent.com`.

A disponibilidade desses recursos depende de conexão com a internet.

---

## 10. Requisitos não funcionais

### RNF-01 — Responsividade

A página deve funcionar em diferentes dimensões de viewport.

### RNF-02 — Usabilidade

A navegação deve permitir acesso rápido às principais áreas por meio de links de âncora.

### RNF-03 — Desempenho visual

A interface utiliza recursos como blur, backdrop blur, gradientes e sombras, que podem aumentar o custo de renderização em dispositivos de baixo desempenho.

### RNF-04 — Dependência de CDN

A aparência completa depende do carregamento dos recursos externos de Tailwind, fontes, ícones e imagem.

### RNF-05 — Acessibilidade

O documento utiliza `aria-current="page"` no link inicial.

**Ponto de atenção:** a imagem principal é aplicada como `background-image` e possui apenas `data-alt`, não um atributo `alt` em uma imagem `<img>`. Isso deve ser avaliado para garantir acessibilidade adequada.

---

## 11. Fluxo principal do usuário

1. Usuário acessa a página.
2. O cabeçalho fixo é exibido.
3. Usuário visualiza a apresentação inicial.
4. Usuário pode navegar pelas âncoras do menu.
5. Usuário consulta os dados do curso.
6. Usuário consulta tecnologias e conhecimentos.
7. Usuário consulta os três projetos.
8. Usuário visualiza o perfil pessoal.
9. Usuário pode tentar acessar LinkedIn/GitHub.

**Limitação atual:** as ações de exploração de projetos, visualização dos projetos e conexão com LinkedIn não possuem destinos funcionais definidos no HTML analisado.

---

## 12. Regras de negócio identificadas

### RN-01
O portfólio deve posicionar IA como ferramenta de apoio ao desenvolvimento de software.

### RN-02
O conteúdo deve destacar a relação entre IA e programação.

### RN-03
Os projetos apresentados devem evidenciar aplicações práticas de IA ou desenvolvimento assistido por IA.

### RN-04
O portfólio deve apresentar a formação realizada no SENAI Ary Torres.

---

## 13. Lacunas e pendências

Os seguintes pontos devem ser considerados em uma implementação completa:

1. Criar a seção de **Certificação**, ou remover o item correspondente do menu.
2. Definir destino para `Explorar projetos`.
3. Definir destino para `Conhecer o curso`.
4. Definir URLs para os três botões `Ver Projeto`.
5. Definir URL real para `Conectar no LinkedIn`.
6. Substituir `href="#"` do LinkedIn no rodapé.
7. Substituir `href="#"` do GitHub no rodapé.
8. Avaliar uso de JavaScript caso sejam necessários comportamentos interativos.
9. Avaliar acessibilidade da imagem de perfil.
10. Validar dependências externas e comportamento quando CDN/imagem não estiverem disponíveis.
11. Atualizar o copyright se o projeto continuar sendo utilizado após 2024.

---

## 14. Escopo resumido

O sistema é um **portfólio web estático de página única**, cujo escopo principal é:

- Apresentar a autora.
- Apresentar sua formação em IA e programação.
- Listar conhecimentos técnicos.
- Demonstrar projetos.
- Apresentar competências pessoais.
- Disponibilizar canais de contato.

Não foram identificados no arquivo:

- Backend.
- Banco de dados.
- Autenticação.
- Cadastro de usuários.
- Formulários funcionais.
- APIs próprias.
- Código JavaScript de negócio.
- Classes JavaScript.
- Funções JavaScript.
- Persistência de dados.

## 15. Conclusão

O `index.html` representa uma interface de portfólio focada em **IA Generativa × Programação**, com arquitetura de página única e forte ênfase visual em estética tecnológica.

A maior parte dos requisitos atualmente implementados está relacionada à **apresentação de conteúdo e navegação interna**. As ações que deveriam levar o usuário a projetos, curso ou redes profissionais ainda precisam receber destinos ou lógica de interação para serem consideradas funcionalidades completas.
