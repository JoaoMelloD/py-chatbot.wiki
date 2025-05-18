# Histórias de Usuário

- **História de Usuário 01:** Obter Respostas Rápidas sobre Pedidos.

  **SENDO** um cliente  
  **POSSO** obter respostas rápidas sobre meus pedidos  
  **PARA** para não precisar ligar para o canal de atendimento, economizando tempo e melhorando a experiência do serviço.

  - **Cenário 1:** Pedido rastreado com sucesso.  

    **Dado que** o cliente informa o número do pedido corretamente  
    **Quando** solicitar o status do pedido ao chatbot  
    **Então** o chatbot deve retornar o status atualizado do pedido . 

  - **Cenário 2: Número de pedido inválido**  

    **Dado** que o cliente fornece um número de pedido inválido  
    **Quando** tentar rastrear o pedido  
    **Então** o chatbot deve pedir que o cliente verifique e informe o número correto.

  - **Cenário 3: Cliente não lembra o número do pedido**  

    **Dado** que o cliente não lembra o número do pedido  
    **Quando** perguntar sobre o status do pedido sem fornecer o número  
    **Então** o chatbot deve orientar o cliente a encontrar o número do pedido (por exemplo, no e-mail de confirmação) ou oferecer assistência adicional.

---

- **História de Usuário 02:** Transferência para Atendimento Humano

  **SENDO** um Cliente  
  **POSSO** ser transferido para um atendente humano  
  **PARA** resolver meu problema rapidamente caso o chatbot não consiga, garantindo uma solução eficaz e aumentando minha satisfação  

  - **Cenário 1:** Chatbot identifica dificuldade   

    **Dado** que o cliente já fez 3 tentativas sem solução  
    **Quando** o chatbot detectar que não consegue resolver  
    **Então** o cliente deve ser transferido automaticamente para atendimento humano.  

  - **Cenário 2:** Cliente solicita diretamente o atendimento humano

    **Dado** que o cliente escreve "falar com atendente" ou similar  
    **Quando** o chatbot interpretar essa intenção  
    **Então** deve iniciar o redirecionamento para o suporte humano.  

  - **Cenário 3:** Chatbot não consegue responder a uma pergunta específica  

    **Dado** que o chatbot não possui a resposta para uma pergunta específica do cliente  
    **Quando** o cliente faz a pergunta  
    **Então** o chatbot deve informar que não possui a resposta e oferecer a opção de ser transferido para um atendente humano.  

---

- **História de Usuário 03:** Saber os Horários de Atendimento da Loja

  **SENDO** um Cliente  
  **POSSO** saber os horários de atendimento da loja  
  **PARA** planejar minha visita ou contato com a loja, evitando transtornos e otimizando meu tempo.  

  - **Cenário 1:** Cliente pergunta o horário 

    **Dado** que o cliente pergunta "Qual o horário de funcionamento?"  
    **Quando** o chatbot identificar essa pergunta  
    **Então** deve responder com os horários atualizados.  

  - **Cenário 2:** Cliente pergunta sobre horários em feriados  

    **Dado** que o cliente pergunta sobre horários de atendimento em um feriado específico  
    **Quando** o chatbot recebe a pergunta "Vocês estarão abertos no Natal?"  
    **Então** o chatbot deve responder com os horários de atendimento para o feriado mencionado, se disponível, ou informar que a informação não está disponível e oferecer assistência adicional.  

---

- **História de Usuário 04:** Responder Dúvidas Frequentes

  **SENDO** um Cliente  
  **POSSO** obter respostas para minhas dúvidas frequentes rapidamente através do chatbot  
  **PARA** evitar a necessidade de contato com o suporte humano, reduzindo o tempo de espera e aumentando a eficiência do atendimento.  

  - **Cenário 1:** Dúvida sobre o status de um pedido (pedido existente)
  
    **Dado** que o cliente pergunta sobre o status do pedido com número "12345"  
    **E** que o pedido "12345" está com o status "Em trânsito"  
    **Quando** o chatbot recebe a pergunta "Qual o status do meu pedido 12345?"  
    **Então** o chatbot deve responder que o pedido "12345" está "Em trânsito".  

  - **Cenário 2:** Dúvida sobre formas de pagamento aceitas  

    **Dado** que o cliente pergunta sobre as formas de pagamento  
    **Quando** o chatbot recebe a pergunta "Quais formas de pagamento vocês aceitam?"  
    **Então** o chatbot deve listar as formas de pagamento aceitas (ex: cartão de crédito, boleto bancário).  

  - **Cenário 3:** Dúvida não reconhecida pelo chatbot
  
    **Dado** que o cliente faz uma pergunta que não está na base de conhecimento do chatbot  
    **Quando** o chatbot recebe a pergunta "Como faço para trocar um produto que comprei há 3 meses?"  
    **Então** o chatbot deve informar que não possui a resposta para essa pergunta  
    **E** deve oferecer a opção de ser redirecionado para o atendimento humano.  

  - **Cenário 4:** Dúvida sobre política de devolução
  
    **Dado** que o cliente pergunta sobre a política de devolução  
    **Quando** o chatbot recebe a pergunta "Qual é a política de devolução da empresa?"  
    **Então** o chatbot deve responder com a política de devolução da empresa.  

---

- **História de Usuário 05:** Redirecionar para o Atendimento Humano

  **SENDO** um Cliente  
  **POSSO**: Ser facilmente transferido para um atendente humano  
  **PARA** resolver meu problema quando o chatbot não conseguir, garantindo uma solução eficiente e mantendo minha confiança no serviço.  

  - **Cenário 1:** Solicitação explícita de atendimento humano
  
    **Dado** que o cliente deseja falar com um atendente  
    **Quando** o chatbot recebe a mensagem "Quero falar com um atendente" ou "Preciso de ajuda humana"  
    **Então** o chatbot deve confirmar que irá redirecionar o cliente  
    **E** deve iniciar o processo de transferência para um atendente humano.  

  - **Cenário 2:** Chatbot não consegue entender após várias tentativas  

    **Dado** que o chatbot não conseguiu entender a pergunta do cliente após 3 tentativas  
    **Quando** o cliente faz a quarta pergunta  
    **Então** o chatbot deve informar que não está conseguindo entender  
    **E** deve oferecer a opção de ser redirecionado para o atendimento humano.  

  - **Cenário 3:** Dúvida complexa identificada pelo chatbot
  
    **Dado** que o cliente faz uma pergunta complexa sobre um problema específico  
    **E** que o chatbot identifica que essa questão requer a intervenção de um especialista  
    **Quando** o chatbot recebe a pergunta "Meu produto chegou com defeito, o que eu faço?"  
    **Então** o chatbot deve informar que irá transferir o cliente para um atendente especializado em problemas de entrega.  

  - **Cenário 4:** Cliente insatisfeito com as respostas do chatbot
  
    **Dado** que o cliente expressa insatisfação com as respostas do chatbot (por exemplo, "Isso não ajuda", "Não é o que eu preciso")  
    **Quando** o chatbot detecta a insatisfação  
    **Então** o chatbot deve oferecer a opção de ser transferido para um atendente humano.  

---

- **História de Usuário 06:** Receber Notificações sobre Pedidos
 
  **SENDO** um Cliente  
  **POSSO** receber notificações sobre o status do meu pedido através do chatbot  
  **PARA** me manter informado sobre o progresso do meu pedido em tempo real, aumentando minha confiança e satisfação com a compra.  

  - **Cenário 1:** Notificação de pedido enviado
  
    **Dado** que o pedido do cliente foi enviado  
    **Quando** o status do pedido é atualizado para "Enviado"  
    **Então** o chatbot deve enviar uma notificação ao cliente informando que o pedido foi enviado.  

  - **Cenário 2:** Notificação de atraso no pedido
  
    **Dado** que o pedido do cliente está atrasado  
    **Quando** o status do pedido é atualizado para "Atrasado"  
    **Então** o chatbot deve enviar uma notificação ao cliente informando sobre o atraso e oferecendo assistência adicional.