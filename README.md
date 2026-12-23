# Nexa — projeto

A **Nexa** é o projeto que construo para organizar vendas desde a busca do contato: ela encontra os leads conforme filtros definidos, traz para um CRM em formato Kanban e faz o atendimento e a qualificação pelo WhatsApp de forma automática, até o lead estar aquecido para o fechamento.

**Página do projeto:** https://ailton7898-hue.github.io/nexa-projeto/

![Painel da Nexa](nexa-painel.png)

*Painel real da Nexa: visão do funil e das prioridades do dia logo na abertura do sistema.*

Este repositório guarda a página de apresentação do projeto. O código interno, os dados e a operação da Nexa não ficam aqui.

## Por que eu construí

Trabalho com vendas B2B há 7+ anos e a lição que mais se repete é simples: oportunidade morre por falta de processo — follow-up esquecido, conversa sem registro, lead sem dono. A Nexa nasceu para resolver isso na prática, com tecnologia como ferramenta dentro das vendas.

## Módulos

- **Painel inicial:** visão do funil e das prioridades do dia assim que o sistema abre — o que precisa de atenção primeiro, sem caçar informação.
- **CRM Kanban:** as etapas da venda em colunas, do primeiro contato ao fechamento, com cada lead avançando conforme a conversa evolui.
- **Caixa de entrada omnichannel:** as conversas reunidas num lugar só, com agentes de IA atendendo e transferência para o humano quando a conversa pede.
- **Tarefas de follow-up:** próximos passos com dono e prazo, para nenhuma oportunidade morrer por esquecimento.
- **Agentes de IA:** painel com os agentes e seus papéis na operação.
- **Mineração de leads:** busca de contatos por Google Maps e Receita Federal, com filtros para chegar no perfil certo de empresa.
- **Campanhas:** abordagens organizadas para grupos de leads, em vez de mensagem solta.
- **Relatórios:** leitura do funil e da operação para decidir onde agir.

## Resumo técnico

- **Infraestrutura:** sistema hospedado em VPS própria (Hostinger).
- **CRM:** construído pela equipe, em formato Kanban, desenhado para o nosso processo de vendas.
- **Busca de contatos:** antes da qualificação, a Nexa busca os leads conforme os filtros que o usuário define — por exemplo, empresa de porte grande, capital social acima de R$ 1 milhão, setor agropecuário, no interior de São Paulo. Dá para buscar leads bem específicos assim, com mineração por Google Maps e Receita Federal.
- **Agentes que controlam o sistema:** a Nexa é o sistema operacional e agentes de inteligência operam ela. O usuário dá o comando ao agente, que procura o lead conforme as especificações, enriquece os dados utilizando bases públicas e traz o lead para dentro do CRM.
- **Atendimento automático:** com o lead no CRM, o sistema manda mensagem no WhatsApp Business de forma automática (conectado via Evolution API) e faz a conversação e a qualificação do cliente, com a conversa registrada na ficha do lead e reunida na caixa de entrada omnichannel.
- **Fechamento:** quando o lead chega aquecido para o fechamento, o sistema transfere para o humano só finalizar; a depender do produto e da complexidade, o próprio sistema consegue finalizar a venda.
- **Agentes de IA na operação:** papéis definidos — orquestração do sistema, arquitetura e evolução, social media e análise comercial semanal.
- **Desenvolvimento:** Claude Code como ferramenta, no computador e no servidor.

## Fale comigo

- WhatsApp: [(65) 99696-2104](https://wa.me/5565996962104)
- LinkedIn: [linkedin.com/in/ailtoncouto](https://www.linkedin.com/in/ailtoncouto/)
- Lucas do Rio Verde/MT
