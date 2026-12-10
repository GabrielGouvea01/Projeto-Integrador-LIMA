# Portfólio de Gabriel Gouvea Fernandes

Projeto de portfólio pessoal desenvolvido com HTML5 e CSS3. O site apresenta a trajetória de Gabriel, seus projetos, cursos, habilidades, certificados e formas de contato em uma interface moderna, responsiva e organizada em seções.

## Sobre o projeto

Este projeto foi criado como parte do aprendizado em desenvolvimento web e funciona como uma página de apresentação profissional. Ele reúne informações sobre a formação em Desenvolvimento de Sistemas no SENAI, a experiência com tecnologias e os projetos já realizados.

A página contém:

- Apresentação pessoal e foto de perfil;
- Trajetória acadêmica e profissional;
- Indicadores com idade, ano escolar e curso;
- Cards de projetos com imagens e links para o GitHub;
- Lista de habilidades técnicas;
- Certificados disponíveis para download;
- Informações de contato.

## Tecnologias utilizadas

- **HTML5**: estruturação e organização do conteúdo;
- **CSS3**: estilização, responsividade e animações;
- **Devicon**: ícones das tecnologias apresentadas.

## Estrutura do projeto

```text
Projeto-Integrador-LIMA/
├── css/
│   └── style.css
├── fonts/
│   └── certificados em PDF
├── images/
│   ├── minha_foto.jpeg
│   ├── concessionaria.png
│   ├── fernantravels.png
│   ├── r3m.png
│   └── imagens dos certificados
├── index.html
└── README.md
```

## Como executar o projeto

Não é necessária a instalação de dependências.

1. Faça o download ou clone este repositório.
2. Abra a pasta do projeto.
3. Abra o arquivo `index.html` em um navegador.

OU

Use esse link para acessar: https://gabrielgouvea01.github.io/Projeto-Integrador-LIMA/


Também é possível usar a extensão **Live Server** no VS Code para visualizar a página e atualizar as alterações automaticamente.

## Conceitos utilizados

### HTML

O HTML fornece a estrutura da página por meio de elementos organizados em uma hierarquia. Cada elemento possui uma função específica.

- `header`: define o cabeçalho principal da página.
- `nav`: representa a área de navegação.
- `main`: contém o conteúdo principal.
- `section`: separa o conteúdo em seções temáticas.
- `article`: representa um conteúdo independente, como um projeto ou certificado.
- `footer`: representa o rodapé da página.
- `h1`, `h2` e `h3`: títulos de diferentes níveis de importância.
- `p`: define um parágrafo de texto.
- `a`: cria links para outras seções ou páginas externas.
- `img`: adiciona imagens à página.
- `span`: agrupa partes menores de texto para aplicação de estilo.
- `i`: usado neste projeto para apresentar os ícones das tecnologias.

### Estrutura semântica

A semântica significa usar tags que descrevem a função do conteúdo. Por exemplo, `nav` indica navegação, `main` indica o conteúdo principal e `article` identifica um conteúdo independente.

O uso de HTML semântico melhora:

- A organização do código;
- A acessibilidade;
- A compreensão do conteúdo por tecnologias assistivas;
- A leitura da página por mecanismos de busca.

### CSS

O CSS é responsável pela aparência dos elementos. Neste projeto, ele define cores, espaçamentos, tipografia, grades, bordas e efeitos visuais.

Exemplo:

```css
.cartao-projeto {
    border: 1px solid var(--ink);
    background: var(--paper);
    transition: transform 220ms ease;
}
```

Neste exemplo:

- `.cartao-projeto` é um seletor de classe;
- `border` define uma borda;
- `background` define o fundo;
- `transition` cria uma transição suave para alterações visuais.

### Variáveis CSS

O projeto usa variáveis para guardar valores reutilizáveis:

```css
:root {
    --ink: #151713;
    --paper: #e8e4d8;
    --orange: #c85b32;
}
```

As variáveis são utilizadas com `var()`, como em:

```css
body {
    background: var(--paper);
    color: var(--ink);
}
```

Isso facilita a manutenção das cores e evita repetição de valores.

### Box-sizing

Esta regra faz com que largura e altura considerem o conteúdo, o padding e a borda:

```css
* {
    box-sizing: border-box;
}
```

Assim, os elementos respeitam melhor o tamanho definido e os espaçamentos.

### Flexbox

O Flexbox organiza elementos em linha ou coluna. O projeto utiliza `display: flex` no cabeçalho, no menu e em vários componentes.

```css
.menu-principal {
    display: flex;
    gap: 30px;
}
```

### CSS Grid

O CSS Grid cria layouts em duas dimensões, com linhas e colunas. Ele é usado nas grades de projetos, habilidades e certificados.

```css
.grade-projetos {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

Neste caso, são criadas três colunas com larguras iguais.

### Links internos

Os links do menu usam identificadores das seções da página:

```html
<a href="#projetos">Projetos</a>
<section id="projetos">
```

Ao clicar no link, o navegador é direcionado para o elemento com o mesmo `id`. A propriedade `scroll-behavior: smooth` deixa essa navegação suave.

### Responsividade

Responsividade permite que o layout se adapte a diferentes tamanhos de tela.

No projeto, as regras são aplicadas com `@media`:

```css
@media (max-width: 620px) {
    .grade-projetos {
        grid-template-columns: 1fr;
    }
}
```

Essa regra altera os cards de projetos para uma única coluna em telas pequenas.

Também foi utilizada a propriedade `meta name="viewport"` no HTML para controlar a escala da página em dispositivos móveis.

### Acessibilidade

A página aplica alguns cuidados de acessibilidade:

- Uso da propriedade `lang="pt-BR"` no elemento `html`;
- Textos alternativos em todas as imagens;
- Rótulo no menu por meio de `aria-label`;
- Navegação clara entre as seções;
- Links externos configurados com `target="_blank"` e `rel="noopener noreferrer"`;
- Estilo de movimento reduzido para usuários que preferirem menos animações.

## Principais tags HTML utilizadas

| Tag | Função |
| --- | --- |
| `<!DOCTYPE html>` | Indica ao navegador que o documento usa HTML5 |
| `<html>` | Elemento raiz da página |
| `<head>` | Contém metadados, título e arquivos externos |
| `<meta>` | Define informações como codificação e responsividade |
| `<title>` | Define o título mostrado na aba do navegador |
| `<link>` | Conecta folhas de estilo ou recursos externos |
| `<body>` | Contém todo o conteúdo visível |
| `<header>` | Define o cabeçalho |
| `<nav>` | Contém os links de navegação |
| `<main>` | Agrupa o conteúdo principal |
| `<section>` | Divide o conteúdo em seções |
| `<article>` | Agrupa projetos, habilidades ou certificados |
| `<h1>` a `<h3>` | Organizam títulos por importância |
| `<p>` | Exibe parágrafos |
| `<a>` | Cria links |
| `<img>` | Exibe imagens |
| `<div>` | Agrupa elementos para organização e estilo |
| `<span>` | Estiliza trechos específicos de texto |
| `<i>` | Exibe ícones externos |
| `<footer>` | Define o rodapé |

## Possíveis melhorias futuras

- Adicionar JavaScript para animações e interações;
- Criar um formulário funcional de contato;
- Separar o CSS em arquivos menores;
- Publicar o projeto no GitHub Pages;
- Adicionar modo claro e escuro;
- Melhorar ainda mais os resultados de SEO e acessibilidade.

## Autor

**Gabriel Gouvea Fernandes**

- GitHub: [github.com/GabrielGouvea01](https://github.com/GabrielGouvea01)
- E-mail: gabriel511gf@gmail.com
