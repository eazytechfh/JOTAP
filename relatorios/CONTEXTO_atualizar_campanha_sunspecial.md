# Contexto: atualizar o relatório da campanha amerciaspark_sunspecial 01/12/26

Cole este arquivo em um novo chat e envie junto o **novo token** do GHL.
(Não coloquei o token antigo aqui: ele foi revogado, e as consultas voltaram 401/403.)

## Pedido
Puxar de novo as conversas dos leads que receberam o disparo
**DISPARO amerciaspark_sunspecial 01/12/26** e gerar o PDF atualizado
`campanha_amerciaspark_sunspecial_01-12-26.pdf`, para ver se houve alguma
atualização dos leads interessados. A automação aguarda 2 dias pelo clique no
botão de interesse ou desinteresse do lead, para segmentar melhor.

## Acesso (GHL / Eazy Sales — Podium Imóveis)
- Location ID: `YNvDIT1HIcNH8eCx8Ph4`
- Base da API: `https://services.leadconnectorhq.com`
- Cabeçalhos: `Authorization: Bearer <TOKEN NOVO>`, `Version: 2021-04-15` (conversas) ou `2021-07-28` (contatos, oportunidades), `User-Agent: curl/8.0` (sem User-Agent o Python recebe bloqueio).
- Permissões necessárias: leitura de conversas/mensagens, contatos (com campos personalizados) e oportunidades.

## Como identificar os leads da campanha
- Tag do contato: `amerciaspark_sunspecial 01/12` (218 contatos em 02/12).
- Campo personalizado "Disparo recebido" (id `wOQPPfqt8IphHTJvVBJW`) = `amerciaspark_sunspecial 01/12/26` (22 contatos, todos já com a tag).
- Workflow publicado: `DISPARO amerciaspark_sunspecial 01/12/26` (id `1cf3ce2a-7376-4f35-a1e3-e4aeff42fdee`), criado em 01/12/2026. O usuário informou que o disparo foi para **224** contatos; só foram identificados 218 pela tag e 217 pela mensagem na conversa.
- Contatos: `POST /contacts/search` com `{"locationId":..., "pageLimit":100}` e paginar com `searchAfter` (o último contato da página traz `searchAfter`). O limite de 10 mil por `page` não vale com `searchAfter`. Os campos personalizados vêm no resultado.
- Conversa do contato: `GET /conversations/search?locationId=...&limit=100` (paginar com `startAfterDate`) e mapear `contactId -> id`.
- Mensagens: `GET /conversations/{id}/messages?limit=100` (paginar com `lastMessageId` enquanto `nextPage` for verdadeiro). Cada mensagem tem `direction`, `dateAdded`, `body`, `status` (`read`, `delivered`, `failed`), `source` (`workflow` para o disparo).

## Texto do disparo (WhatsApp, 01/12/2026 às 16:30, assinado pela Marcela)
"Oi, [nome]! Oportunidade especial no Americas Park Sunspecial, Barra da Tijuca!
Acabou de entrar um apartamento de 170 m², 3 suítes e varandão.
Lembrei de você pelo seu interesse nesse perfil de imóvel. Quer receber fotos e todos os detalhes?
Se não quiser receber novidades sobre imóveis, é só me avisar. Marcela | Podium Imóveis"
Botões de resposta: "Sim! Quero saber mais!" e "Não quero mais novidades."
Para achar a mensagem enviada: `direction=outbound`, texto contendo "Americas Park Sunspecial", `dateAdded >= 2026-12-01`.

## Critério de classificação
- **Quente**: respondeu com interesse (clicou em "Sim! Quero saber mais!" e/ou pediu fotos, valor ou detalhes) e não desistiu depois.
- **Frio**: respondeu com desinteresse ("Não quero mais novidades", "não me interessou") ou desistiu depois de pedir informações. Vale a resposta final.
- **Neutro**: recebeu e não respondeu (inclui uma resposta automática de comércio, a "Leila Maria").
- **Não entregue**: status `failed` (34) ou sem mensagem (1). Lista separada.
- Considerar só mensagens `inbound` com `dateAdded` depois do disparo.

## Resultado do relatório de 02/12/2026 (para comparar)
- 183 receberam (97 lidas, 86 entregues), 34 falharam, 1 sem mensagem. Respostas: 28 de 183 (15,3%).
- **Quentes (13):** Fernando Oferta (diz que vai repassar), Nélio, Cris Disparador, Pedro Alex, Maldonado, Waldemar Paschoarelli Filho, Márcia, Caroline Souza, Elizabeth Botelho (só compra após vender casa em Búzios), Izabel Rodrigues, Akico, Anna Helena Dutra, Thiago de.
- **Frios (15):** Renan Laviola, Mirian Oferta, Murilo Silveira, Kris Kristy, Patrizia, Andrea, Diamantino, Alexandre Capote, Lais, Bruna Parceria, Amelia Cristina, Heloiza, Otavio Ugá, Tereza Vitória, Bruna.
- **Neutros:** 155 (77 leram e não responderam).

## O que entregar no novo relatório
1. As mesmas seções do PDF anterior: conteúdo enviado, resultado, critério (em tabela), Quentes, Frios, Neutros, Não receberam.
2. Texto: "Campanha enviada para 224 contatos" e, no resultado, quantos foram identificados.
3. Uma seção nova **"Atualizações desde 02/12"**: quem era neutro e agora é quente ou frio, quem mudou de quente para frio (ou o contrário) e quem respondeu pela primeira vez, com a data e o resumo da resposta.
4. Colunas das tabelas: Lead, Telefone, Proprietário atual, Mensagem (Lida/Entregue/Falhou), Resposta do lead.
5. PDF em paisagem (A4), fonte DejaVu, cores: Quente `#d9534f`, Frio `#5b9bd5`, Neutro `#888888`.

## Estilo e preferências do usuário
- Tirar menções à IA nas críticas aos corretores; não comentar que "a API não abre o conteúdo da automação".
- Mensagens quando o usuário só pede um ajuste: responda curto e envie o PDF.
- O usuário pede o PDF em `relatorios/` do repositório `eazytechfh/JOTAP` (branch `claude/hopeful-noether-2bmfzn`); fazer commit e push depois de gerar.
