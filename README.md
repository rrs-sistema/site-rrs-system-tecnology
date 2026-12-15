# RRS System Technology

Site institucional da **RRS System Technology**, desenvolvido para apresentar soluções, produtos e serviços de desenvolvimento de software.

Construído com **HTML, CSS e JavaScript**, com foco em identidade própria, responsividade, desempenho e conversão comercial.

## Principais funcionalidades

- Apresentação dos produtos Reobote (PDV, Pedido Digital e Ordem de Serviços), RRS Gabarito e Faça a Festa
- Páginas de detalhe por produto, com download Windows (portais oficiais) e/ou acesso web
- Divulgação de desenvolvimento sob medida, integrações e consultoria
- Formulário de contato com validação e suporte a Formspree
- Páginas de Política de Privacidade e Exclusão de Dados
- Página de licenças e políticas específicas por sistema/aplicativo
- Termos de Uso, Política de Suporte e Central de Ajuda
- Layout responsivo com assets otimizados (WebP + favicon)

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Font Awesome
- Google Fonts (Sora + Manrope)

## Formulário de contato

O formulário envia as solicitações pelo **Formspree** para `rrs.system.technology@gmail.com`.

Endpoint configurado em `index.html`:

```html
data-formspree-endpoint="https://formspree.io/f/xpqvqapz"
```

## WhatsApp

O botão de WhatsApp na seção de contato usa o número **(41) 99208-8544**:

```html
<body data-whatsapp="5541992088544">
```

## Telas dos produtos

Capturas reais em `assets/images/`:

**Pedido Digital:** `cardapio-mesas`, `cardapio-pedidos`, `cardapio-entregadores`  
**Reobote PDV:** `tela-pdv`, `monitor-venda`, `desempenho-venda-diaria` (visão gerencial), `pdv-estoque`, `pdv-financeiro`, `pdv-resumo`  
**Ordem de Serviços:** `dashboard-de-ordem-servicos`, `os-ordens`, `os-orcamentos`, `os-agenda`, `os-financeiro`  
**RRS Gabarito:** `gabarito-painel`, `gabarito-estrutura`, `gabarito-resultados`, `gabarito-mobile`, `gabarito-scan`  
**Faça a Festa:** `festa-persona`, `festa-dashboard`, `festa-convites`, `festa-status`, `festa-tarefas`, `festa-orcamento`, `festa-calculadora`, `festa-convidado`

Cada produto tem galeria com abas no card e uma vitrine abaixo da seção de produtos.

## Páginas de produto

- `produto-reobote-pdv.html`
- `produto-cardapio-digital.html`
- `produto-ordem-de-servicos.html`
- `produto-rrs-gabarito.html`
- `produto-faca-a-festa.html`

## Páginas legais

- `licencas.html`
- `termos-de-uso.html`
- `politica-de-suporte.html`
- `central-de-ajuda.html`
- `politica-de-privacidade.html`
- `politica-reobote-pdv.html`
- `politica-cardapio-digital.html`
- `politica-ordem-servicos.html`
- `politica-rrs-gabarito.html`
- `politica-faca-a-festa.html`
- `exclusao-de-dados.html`

As páginas de produto apontam aos portais oficiais de instalador (Firebase Hosting dos próprios apps), sem versionar `.exe` neste repositório:

| Produto | Windows | Web |
| --- | --- | --- |
| Reobote PDV | https://reobote-pdv-updates.web.app/ | — (somente desktop) |
| Pedido Digital | https://reobote-cardapio-updates.web.app/ | https://reobote-cardapio-digital-9260f.web.app |
| Ordem de Serviços | sob solicitação (portal desktop ainda não público) | https://os-oficinas.web.app |
| RRS Gabarito | sob solicitação (sem portal público) | https://gabarito-c0b19.web.app |
| Faça a Festa | https://faca-a-festa.web.app/desktop/ | https://faca-a-festa.web.app/ |

Detalhes em `assets/downloads/README.md`.

## Acesse o projeto

[Visualizar o site publicado](https://rrs-sistema.github.io/site-rrs-system-tecnology/)

## Desenvolvedor

Desenvolvido por **Rivaldo Roberto da Silva**.

---

© RRS System Technology. Todos os direitos reservados.
