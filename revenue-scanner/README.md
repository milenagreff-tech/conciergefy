# Conciergefy Revenue Scanner

Primeira versão demonstrativa de uma calculadora comercial para hotéis e pousadas.

## Como abrir
Abra `index.html` em um navegador. Não requer instalação, build ou banco de dados.

## O que calcula
- Receita bruta mensal estimada a partir de unidades, dias, diária média e ocupação.
- Receita atribuída a OTAs e canais diretos com base no mix informado.
- Custo estimado de comissão das OTAs.
- Cenário de economia por migração de parte das reservas OTA para canais diretos.
- Cenário separado de receita incremental hipotética por aumento de ocupação.
- Diagnóstico inicial e impressão / salvar como PDF.

## Limitações
É uma ferramenta de simulação, não uma previsão. Não inclui impostos, taxas de pagamento, custos de aquisição, sazonalidade, cancelamentos, diferenças tarifárias ou restrições de inventário. A receita incremental assume que as novas diárias podem ser vendidas ao ADR informado. Os valores são processados localmente no navegador; não há persistência nem envio de dados.

## Próximas etapas sugeridas
1. Validar fórmulas e linguagem com profissionais de revenue management.
2. Testar com dados anonimizados de 2–3 hospedagens.
3. Definir modelo de coleta de leads e consentimento antes de qualquer armazenamento.
4. Integrar CRM apenas depois de validar a ferramenta e seu processo comercial.
