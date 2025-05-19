### Visão Geral
Um “robô de conversa” – ou chatbot – que responde automaticamente às dúvidas mais comuns dos clientes. Quando a pergunta foge do script ou exige atenção especial, ele chama um atendente humano e entrega toda a conversa já ocorrida para que o atendente continue sem perda de contexto.
- Quem se beneficia?

  - O cliente se beneficia pois recebe respostas instantâneas 24 h por dia, sem esperar em uma fila por atendimento.
  - A equipe de suporte ao cliente fica livre das perguntas repetitivas e pode focar nos casos realmente complexos.
  - A empresa ganha eficiência, reduz tempo de espera, mantém o mesmo padrão de atendimento em site, app, WhatsApp e redes sociais. 

### Como funciona?
1. Cliente inicia o chat
   - Pode ser no site, aplicativo, WhatsApp ou rede social.

2. Chatbot analisa a mensagem
   - Ele compara a dúvida com uma base de perguntas frequentes (FAQ) alimentada pela equipe.

3. Dá a resposta automática
   - Se encontrar resposta, envia na hora.

4. Detecta casos mais complexos
   - Se a pergunta é diferente do que ele conhece, ou o cliente insiste, o bot sinaliza que precisa de um humano.

5. Transfere para atendente
   - Envia o histórico completo da conversa; o atendente assume sem o cliente precisar repetir tudo.

6. Aprendizado contínuo
   - Perguntas que o bot não soube responder viram sugestões para ampliar o FAQ, tornando‑o cada vez mais esperto.

![fluxograma do chatbot](https://github.com/JoaoMelloD/py-chatbot/blob/main/imagens/fluxograma-chatbot.jpeg)

### Principais tecnologias utilizadas:
- **Python 3.12**
  - **Motivos para adoção:**
Python concentra o principal ecossistema de NLP — Rasa, spaCy e transformers — eliminando sobrecargas de integração. Sua sintaxe concisa, somada ao FastAPI assíncrono, viabiliza entregas rápidas com desempenho aceitável. A linguagem dispõe de SDKs oficiais para WhatsApp Cloud API, Zendesk, RabbitMQ, PostgreSQL e Prometheus, reduzindo esforço de integração.

- **Github Wiki**
  - **Motivos para adoção:**
Fácil documentação e profissionalidade da plataforma.

- **Github Projects**
  - **Motivos para adoção:**
Organização do Kambam do projeto e Cronograma sequencial.

- **Figma**
  - **Motivos para adoção:**
Criação do protótipo.