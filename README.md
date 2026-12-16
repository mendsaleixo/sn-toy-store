# Toy Store

Desafio do bootcamp Virada ServiceNow 1, da 4MATT (fevereiro e março de 2026). Reconstruí a aplicação em dezembro de 2026 com o PDI ligado a este repositório pelo Source Control: cada commit é uma etapa dos labs.

![Portal /toy](docs/prints/portal.jpg)

## O desafio

Uma loja de brinquedos controlava produtos, pedidos e reclamações fora de um sistema. O desafio foi levar essa operação para uma aplicação escopada no ServiceNow, do cadastro ao painel de gestão, e depois cumprir seis desafios extras.

## Como funciona

1. O cliente pede um brinquedo pelo portal `/toy`, e o endereço é preenchido pela consulta de CEP.
2. O gerente de quem abriu o pedido aprova. Se rejeitar, o pedido é encerrado e quem abriu recebe um e-mail.
3. Aprovado, o pedido vai para o time. Pedidos críticos avisam o time por e-mail, e o estado acompanha a atribuição.
4. O time atende pelo workspace, com as listas de Pedido e Ouvidoria, e a gestão acompanha tudo no dashboard.

## O que a aplicação tem

- Aplicação escopada (`x_49127_toy_store`) com papéis `toy_admin` e `toy_user`
- Tabelas de categoria e produto, com os produtos importados de uma planilha por Import Set e Transform Map
- Pedido e Ouvidoria estendendo a Task, com ACLs por papel
- Item de catálogo "Nova categoria" e Record Producer "Solicitar brinquedo", que grava direto no Pedido
- Fluxo no Flow Designer: o gerente de quem abriu o pedido aprova; se rejeitar, o pedido é encerrado e quem abriu recebe um e-mail. Pedidos críticos avisam o time por e-mail, e o estado acompanha a atribuição
- Consulta de CEP no formulário: Client Script, GlideAjax, Script Include e REST Message (ViaCEP)
- Service Portal `/toy` com tema, menu e home próprios, página de produtos e lista "Meus Pedidos"
- Dashboard no Platform Analytics e um Workspace com as listas de Pedido e Ouvidoria

## Habilidades

Aplicação escopada · Source Control · Update Sets · Import Set e Transform Map · Extensão da Task · ACLs · Service Catalog e Record Producer · Flow Designer · Client Script, GlideAjax, Script Include e REST Message · Service Portal · Platform Analytics · Workspace

## Etapas

| Lab | O que foi feito |
|---|---|
| [LAB 01](docs/prints/lab01-preferencias.png) | Plugin de tradução pt-BR e preferências do usuário (print da 2ª edição: o lab é idêntico) |
| [LAB 02](docs/prints/lab02-produtos.jpg) | Papéis, modelo de dados, importação de produtos e menu |
| [LAB 03](docs/prints/lab03-fluxo.jpg) | Catálogo, Record Producer e fluxo de pedidos críticos |
| [LAB 04](docs/prints/portal.jpg) | Service Portal |
| [LAB 05](docs/prints/dashboard.jpg) | Usuários, grupos, dados de exemplo e dashboard |
| [LAB 06](docs/prints/workspace.jpg) | Os seis extras: confirmação, lista de produtos, CEP, workspace, melhorias no portal e aprovação |

Clique no nome do lab para ver o print.

## Versão para teste

[`TOYSTORE_v1.0.0.xml`](update-sets/TOYSTORE_v1.0.0.xml): update set com a aplicação completa, pronto para importar num PDI (veja na [documentação oficial](https://www.servicenow.com/docs/r/application-development/system-update-sets/t_SaveAnUpdateSetAsAnXMLFile.html) como importar).

## Decisões

- A consulta de CEP usa a ViaCEP no lugar da API dos Correios, que exige contrato.
- A Toy Store tem portal, menu e home próprios; o portal padrão `/sp` não foi alterado.
- Usuários, grupos e registros de exemplo são dados: não entram no Source Control.
