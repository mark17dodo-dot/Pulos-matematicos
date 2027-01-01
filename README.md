# Magia Arcana — Ascensão Celestial V1 (Render)

Extraia o ZIP e envie os arquivos à raiz de um repositório GitHub. No Render, escolha New > Web Service, conecte o repositório e selecione Node. Build Command: npm install. Start Command: npm start. Health Check Path: /healthz. Alternativamente use New > Blueprint com render.yaml. O servidor utiliza PORT fornecida pelo Render e escuta em 0.0.0.0. Não é necessário configurar PORT manualmente.

Use uma única instância: as salas ficam em memória. O plano gratuito pode suspender o serviço quando ocioso; reinícios encerram partidas. Teste com dois dispositivos antes da aula. Não há reconexão automática. A adaptação preserva a lógica da versão anterior, incluindo suas limitações.
