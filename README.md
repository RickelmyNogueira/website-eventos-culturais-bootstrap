# Eventos Culturais
 
Página web responsiva criada com **HTML5** e **Bootstrap 5**, que apresenta uma divulgação de eventos culturais (shows, teatro e exposições) com um formulário de inscrição.
 
## Seções da página
 
| Seção | Descrição |
|---|---|
| Barra de navegação | Título "Eventos Culturais" e campo de busca |
| Destaque | Chamada principal com título e subtítulo sobre os eventos |
| Próximos Eventos | Três cards com imagem, título, descrição e botão "Quero ir" |
| Formulário de inscrição | Campos de nome completo, e-mail e seleção do evento, com botão "Inscrever-se" |
| Rodapé | Texto de direitos reservados |
 
## Responsividade
 
Os cards usam o sistema de grid do Bootstrap (`row`, `col-md-6` e `col-lg-4`):
 
- telas pequenas: um card por linha;
- telas médias: dois cards por linha;
- telas grandes: três cards por linha.
 
## Estrutura
 
| Arquivo | Descrição |
|---|---|
| `index.html` | Página completa, com o Bootstrap carregado por CDN |

## Conceitos praticados
 
- Estrutura semântica com `nav`, `header`, `section` e `footer`
- Bootstrap via CDN (CSS e JavaScript)
- Componentes: navbar, cards, botões e formulários
- Sistema de grid responsivo
- Classes utilitárias de espaçamento, cor e texto (`py-5`, `bg-success`, `text-center`, `fw-bold` etc.)
- Controles de formulário: `form-control`, `form-select` e `form-label`

## Tecnologias
 
- HTML5
- Bootstrap 5.3.3
