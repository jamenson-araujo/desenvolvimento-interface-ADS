# Desenvolvimento de Interface — ADS

Repositório de atividades práticas da disciplina **Desenvolvimento de Interface** do curso de **Análise e Desenvolvimento de Sistemas**.

Os exercícios apresentam a base do desenvolvimento web com HTML, CSS e JavaScript, incluindo estruturação de páginas, estilização, lógica de programação, manipulação do DOM e resposta a eventos.

## 🛠️ Tecnologias

- **HTML5** — estrutura das páginas
- **CSS3** — apresentação e layout
- **JavaScript** — lógica, validação e interação
- **Bootstrap** — framework CSS utilizado em atividades específicas
- **Vue** — utilizado em uma versão do portfólio

## 📂 Estrutura do repositório

```text
.
├── JavaScript/
│   ├── aula01-javascript/
│   │   ├── ex-fixacao/
│   │   └── lab01-javascript/ ── lab03-javascript/
│   ├── aula-02-javascript/
│   │   ├── ex-fixacao/
│   │   ├── lab01-javascript/
│   │   └── lab02-javascript/
│   ├── aula-03-javascript/       # Calculadora com teclado
│   ├── Lista_Exercicios_Console_JavaScript_Aula01_CEUB.pdf
│   ├── Material_Estudante_JavaScript_Aula01_CEUB.md
│   └── Material_Estudante_JavaScript_Aula01_CEUB.pdf
├── ProjetosWeb/
│   ├── minhaPrimeiraPagina/      # Primeira página HTML
│   ├── lab02-calculadora/        # Calculadora de operações
│   └── aula01-javascript/        # Exercício introdutório
├── FrameWorkCSS/
│   ├── index.html                # Calculadora de média
│   ├── teste-calculadora.jpg
│   ├── readme.md
│   ├── Material_Estudante_Unidade_6_CEUB.md
│   └── Unidade_6_Calculadora_de_Media_Laboratorio.pdf
├── portfolio/
│   ├── Portfolio_TI_HTML_CSS_JS.html
│   ├── Portfolio_TI_Bootstrap_Vue.html
│   └── Unidade_7_Material_Estudante_Portfolio_TI_CEUB.pdf
├── LICENSE
└── README.md
```

## 📚 Conteúdos estudados

### JavaScript

- Variáveis e tipos de dados
- Declarações com `let` e `const`
- Operadores aritméticos, de atribuição, comparação e lógicos
- Estruturas condicionais `if`, `else` e `else if`
- Conversão de valores com `Number()`
- Entrada e saída de dados
- Validação de formulários
- Seleção de elementos com `document.getElementById()` e `querySelectorAll()`
- Manipulação do DOM com `textContent` e `innerHTML`
- Eventos com `addEventListener()`
- Funções, operações matemáticas e tratamento de divisão por zero

### Framework CSS e portfólio

- Uso de frameworks CSS
- Bootstrap
- Componentes Vue em páginas web
- Construção de portfólios profissionais

## 🧪 Projetos e exercícios

### Calculadora com teclado

Localizada em [`JavaScript/aula-03-javascript/`](JavaScript/aula-03-javascript/), a calculadora possui um teclado visual e utiliza estados para controlar o número atual, o operador e o segundo número da operação.

Operações disponíveis:

- Adição
- Subtração
- Multiplicação
- Divisão
- Limpar visor

### Calculadora web

Localizada em [`ProjetosWeb/lab02-calculadora/`](ProjetosWeb/lab02-calculadora/), recebe dois números em campos de formulário e mostra simultaneamente soma, subtração, multiplicação e divisão.

### Calculadora de média

Localizada em [`FrameWorkCSS/`](FrameWorkCSS/), esta atividade apresenta uma calculadora de média desenvolvida com HTML e framework CSS.

### Portfólios

A pasta [`portfolio/`](portfolio/) reúne duas versões de um portfólio de Tecnologia da Informação:

- [`Portfolio_TI_HTML_CSS_JS.html`](portfolio/Portfolio_TI_HTML_CSS_JS.html) — desenvolvido com HTML, CSS e JavaScript
- [`Portfolio_TI_Bootstrap_Vue.html`](portfolio/Portfolio_TI_Bootstrap_Vue.html) — desenvolvido com Bootstrap e Vue

### Exercícios de condição

Os diretórios [`JavaScript/aula-02-javascript/ex-fixacao/`](JavaScript/aula-02-javascript/ex-fixacao/) reúnem práticas independentes sobre situações condicionais, incluindo:

- Saudação
- Controle de acesso
- Cálculo de desconto
- Verificação de números pares e ímpares

### Primeira página web

Localizada em [`ProjetosWeb/minhaPrimeiraPagina/`](ProjetosWeb/minhaPrimeiraPagina/), é um exercício inicial de estruturação de página com HTML.

### Laboratórios JavaScript

Os diretórios `lab01-javascript`, `lab02-javascript` e `lab03-javascript` das aulas contêm práticas sobre entrada de dados, validação, cálculo e interação com elementos da página.

## 🚀 Como executar

Não é necessário instalar dependências ou configurar um servidor.

1. Clone o repositório:

```bash
git clone https://github.com/jamenson-araujo/desenvolvimento-interface-ADS.git
```

2. Acesse o diretório:

```bash
cd desenvolvimento-interface-ADS
```

3. Abra o arquivo `index.html` desejado diretamente no navegador. Por exemplo:

```bash
# Linux
xdg-open JavaScript/aula-03-javascript/index.html

# macOS
open JavaScript/aula-03-javascript/index.html

# Windows
start JavaScript/aula-03-javascript/index.html
```

Os projetos também podem ser executados com a extensão **Live Server** do VS Code ou por um servidor HTTP local:

```bash
python -m http.server 8000
```

Em seguida, acesse `http://localhost:8000` no navegador.

## 🤝 Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a alteração:

```bash
git checkout -b minha-atividade
```

3. Faça o commit das mudanças:

```bash
git add .
git commit -m "Adiciona nova atividade"
```

4. Envie a branch e abra um Pull Request.

## 📄 Licença

Este projeto está licenciado sob a licença **CC0-1.0**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👤 Autor

Desenvolvido por [Jamenson Araujo](https://github.com/jamenson-araujo).
