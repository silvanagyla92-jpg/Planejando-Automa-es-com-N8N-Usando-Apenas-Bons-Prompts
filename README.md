# Planejando-Automa-es-com-N8N-Usando-Apenas-Bons-Prompts
# Ferramentas envolvidas

- n8n: plataforma responsável por executar e gerenciar a automação.
- API de clientes e cobranças: fornecer os dados dos clientes e suas respectivas cobranças.
- HTTP Request: realizar as consultas à API.
- Google Sheets (opcional): armazenar e acompanhar os registros das notificações.
- Serviço de e-mail (Gmail ou SMTP): enviar as notificações aos clientes.

# Fluxo desejado

1. Iniciar o workflow automaticamente em horários programados.
2. Consultar a API para obter a lista de clientes e cobranças.
3. Separar os registros de clientes e cobranças para processamento individual.
4. Combinar os dados dos clientes com suas respectivas cobranças.
5. Verificar o status da cobrança e identificar aquelas próximas do vencimento.
6. Validar o endereço de e-mail do cliente.
7. Utilizar um loop para processar cada cliente individualmente.
8. Enviar um e-mail informando o valor e a data de vencimento da cobrança.
9. Registrar o envio da notificação e aguardar um intervalo entre os envios.
10. Finalizar o workflow após processar todos os registros.

# Regras importantes

- Notificar somente cobranças com status pendente (`pending`).
- Enviar notificações considerando a quantidade de dias restantes até o vencimento.
- Não enviar notificações para cobranças pagas, canceladas ou vencidas.
- Ignorar registros sem endereço de e-mail válido.
- Associar corretamente cada cobrança ao respectivo cliente.
- Evitar o envio de notificações duplicadas para a mesma cobrança.
- Respeitar intervalos entre os envios para evitar excesso de requisições e mensagens.
- Caso a API apresente erros ou dados incompletos, tratar a situação sem interromper indevidamente todo o processo.
