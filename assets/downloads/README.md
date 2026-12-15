# Downloads de instaladores

Os botões **Baixar para Windows** nas páginas de produto apontam aos **portais oficiais** de cada sistema (Firebase Hosting + Storage). O site institucional **não** versiona os `.exe` nesta pasta.

| Produto | Página | Portal Windows |
| --- | --- | --- |
| Reobote PDV | `produto-reobote-pdv.html` | https://reobote-pdv-updates.web.app/ |
| Pedido Digital | `produto-cardapio-digital.html` | https://reobote-cardapio-updates.web.app/ |
| Faça a Festa | `produto-faca-a-festa.html` | https://faca-a-festa.web.app/desktop/ |

Ordem de Serviços e RRS Gabarito ainda não têm portal Windows público: o visitante solicita o instalador pelo contato. Quando os portais existirem, atualize os `href` nas páginas de produto.

## Legado (opcional)

Se for necessário hospedar um instalador estático neste repositório (ex.: espelho pontual), use nomes estáveis e atualize o `href` da página correspondente:

| Arquivo | Página |
| --- | --- |
| `Reobote-PDV-Setup.exe` | `produto-reobote-pdv.html` |
| `Reobote-Cardapio-Digital-Setup.exe` | `produto-cardapio-digital.html` |

Preferência: manter o link no portal oficial, que sempre resolve a build **stable** via feed JSON.
