# Community Incident Notification

Projeto demonstrativo de automação de comunicação e acompanhamento de incidentes com Microsoft Power Automate, Microsoft Forms, SharePoint e Microsoft Teams.

O fluxo recebe uma solicitação de incidente, consulta os detalhes da resposta, aplica condições para direcionar a tratativa e publica cartões ou mensagens no Teams para acompanhamento. A exportação inclui etapas de interação e aprovação. As conexões são referências do Power Automate: credenciais não são incluídas e cada pessoa deve configurar suas próprias conexões.

## Conteúdo

- `Community-IncidentNotification.zip`: pacote de exemplo sanitizado para servir como ponto de partida.

## Importar e configurar

1. No Power Automate, abra **Soluções** e escolha **Importar solução** (ou a opção de importação de pacote disponível no seu ambiente).
2. Selecione o ZIP e conclua a importação criando ou selecionando as conexões necessárias para Microsoft Forms, SharePoint e Microsoft Teams.
3. Revise os gatilhos e ações do fluxo. Aponte o Forms para um formulário de teste e substitua referências de exemplo pelos recursos do seu ambiente.
4. Configure equipes, canais, destinatários e permissões do SharePoint usando valores próprios. Exemplo: formulário `Solicitação de incidente - Demo`, equipe `Operações - Demo`, canal `incidentes-demo` e caixa `operacoes@example.com`.
5. Salve, habilite o fluxo e envie uma resposta fictícia de teste. Confirme o roteamento e as mensagens antes de usar em qualquer operação real.

Os nomes das telas e a disponibilidade das opções podem variar conforme a experiência do Power Automate e o tipo de pacote. A exportação pode pedir ajustes de dependências, referências ou conexões durante a importação.

## Segurança e privacidade

O pacote foi preparado como exemplo: identificadores, endereços, referências de recursos e textos estáticos foram substituídos ou generalizados. Revise o conteúdo no seu ambiente antes de importar. Não inclua dados reais de incidentes, pessoas, empresas, URLs internas, tokens ou credenciais em issues, commits ou demonstrações públicas.

## Limitações

Este repositório documenta uma automação de exemplo e não fornece um serviço hospedado. Os conectores e as permissões do Microsoft 365 são requisitos do ambiente de quem importar o fluxo.
