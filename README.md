# Toy Store

Desafio do bootcamp Virada ServiceNow 1, da 4MATT (fevereiro e março de 2026). Reconstruí a aplicação em dezembro de 2026 com o PDI ligado a este repositório pelo Source Control: cada commit é uma etapa dos labs.

![Portal /toy](docs/prints/portal.jpg)

## O desafio

Uma loja de brinquedos controlava produtos, pedidos e reclamações fora de um sistema. O desafio foi levar essa operação para uma aplicação escopada no ServiceNow, do cadastro ao painel de gestão, e depois cumprir seis desafios extras.

## O que a aplicação tem

- Aplicação escopada (`x_49127_toy_store`) com papéis `toy_admin` e `toy_user`
- Tabelas de categoria e produto, com os produtos importados de uma planilha por Import Set e Transform Map
- Pedido e Ouvidoria estendendo a Task, com ACLs por papel
- Item de catálogo "Nova categoria" e Record Producer "Solicitar brinquedo", que grava direto no Pedido
- Fluxo no Flow Designer: o gerente de quem abriu o pedido aprova; se rejeitar, o pedido é encerrado e quem abriu recebe um e-mail. Pedidos críticos avisam o time por e-mail, e o estado acompanha a atribuição
- Consulta de CEP no formulário: Client Script, GlideAjax, Script Include e REST Message (ViaCEP)
- Service Portal `/toy` com tema, menu e home próprios, página de produtos e lista "Meus Pedidos"
- Dashboard no Platform Analytics e um Workspace com as listas de Pedido e Ouvidoria

## Etapas

| Lab | O que foi feito | Commits |
|---|---|---|
| LAB 01 | Plugin de tradução pt-BR e preferências do usuário | Configuração da instância, fora do Source Control |
| LAB 02 | Papéis, modelo de dados, importação de produtos e menu | `ba845c6` a `d663d42` |
| LAB 03 | Catálogo, Record Producer e fluxo de pedidos críticos | `caf2d7c` a `95bf313` |
| LAB 04 | Service Portal | `b6f9121` |
| LAB 05 | Usuários, grupos, dados de exemplo e dashboard | `f615238` |
| LAB 06 | Os seis extras: confirmação, lista de produtos, CEP, workspace, melhorias no portal e aprovação | `aa1ee0f` a `f9757cd` |

## Decisões

- A consulta de CEP usa a ViaCEP no lugar da API dos Correios, que exige contrato.
- A Toy Store tem portal, menu e home próprios; o portal padrão `/sp` não foi alterado.
- Usuários, grupos e registros de exemplo são dados: não entram no Source Control.

Prints: [dashboard](docs/prints/dashboard.jpg) · [workspace](docs/prints/workspace.jpg)
