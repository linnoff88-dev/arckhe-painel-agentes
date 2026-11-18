# painel-agentes

[![painel-agentes](guia/assets/banner.jpg)](https://inematds.github.io/painel-agentes/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O painel-agentes Ã© uma pÃ¡gina que roda no seu computador e mostra, numa tela sÃ³, tudo o que seus agentes de IA estÃ£o fazendo: as sessÃµes do Claude Code abertas (e se foi vocÃª ou um robÃ´ que abriu), os bots, as filas de publicaÃ§Ã£o, os limites da assinatura e se seus sites estÃ£o no ar. Serve para quem deixa vÃ¡rios agentes trabalhando e perde a conta de onde estÃ¡ cada um. VocÃª troca os quadros de lugar como preferir e, se quiser, conversa com um bot ou terminal ali mesmo. Precisa de Node 20+ e Linux; para sÃ³ conhecer, o modo demonstraÃ§Ã£o nÃ£o lÃª nada seu.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo, com as telas): **https://inematds.github.io/painel-agentes/guia/**

VersÃ£o simples em Python (um arquivo): [jarvis-painel](https://inematds.github.io/jarvis-painel/guia/).

## Em detalhe

Painel de monitoramento para quem deixa **agentes de IA trabalhando numa mÃ¡quina**
(Claude Code, Codex, bots, timers do systemd). Numa tela sÃ³: a saÃºde da mÃ¡quina, os
bots, as rodadas automÃ¡ticas, as filas de publicaÃ§Ã£o, os limites da assinatura, os
sites, as vagas de trabalho pesado e **todas as sessÃµes do Claude Code abertas agora**,
com quem abriu cada uma (ðŸ‘¤ vocÃª ou ðŸ¤– um agente).

Node 22 + TypeScript, sem framework, sem build no cliente, sem banco prÃ³prio. SÃ³ lÃª o
que jÃ¡ estÃ¡ na mÃ¡quina. Inspirado no painel do INEMA.

## Para quem Ã©

- Quem roda vÃ¡rios agentes/robÃ´s na prÃ³pria mÃ¡quina ou numa VPS e quer saber, de relance,
  o que estÃ¡ rodando, o que falhou e o que estÃ¡ esperando por vocÃª.
- Quem quer uma TV/monitor ligado no canto mostrando o estado de tudo, com voz avisando
  sÃ³ os alertas novos.

## O que aparece na tela

**Painel clÃ¡ssico (`/painel`)** â€” 9 quadros:

| Quadro | O que mostra | De onde vem |
|---|---|---|
| Esperando vocÃª | falhas, rodadas presas, esperas que passaram do teto, terminais interrompidos, avisos com prazo, suas pendÃªncias | junta os outros grupos + arquivo de pendÃªncias |
| MÃ¡quina | memÃ³ria (e cache de disco), disco, carga, reinÃ­cios, GPU sem memÃ³ria | `/proc`, `statfs`, `journalctl` |
| Bots | serviÃ§os do systemd e, de cada banco SQLite, rodando / na fila / falhas 24 h | `systemctl --user`, bancos da config (sÃ³ leitura) |
| ProduÃ§Ã£o | rodadas do dia, presas (> 90 min), falhas, esperas longas, prÃ³ximos timers | `rodadas.jsonl`, arquivo de esperas, `systemctl --user list-timers` |
| PublicaÃ§Ã£o | envios de hoje e da semana por canal e **as filas item por item** | histÃ³rico JSONL + filas da config |
| CrÃ©ditos e logins | % dos limites do Claude e do Codex e avisos manuais com prazo | JSON da sua statusline, `~/.codex/sessions`, `avisos.json` |
| Sites | se cada site respondeu e em quanto tempo (1 GET a cada 5 min, sÃ³ com o painel aberto) | lista da config |
| Vagas | quantos trabalhos pesados podem rodar juntos por classe (gpu, renderâ€¦) e quem ocupa | arquivo de vagas + comando de status (opcionais) |
| Terminais | sessÃµes do Claude Code vivas e interrompidas: projeto, modelo, contexto, Ãºltima atividade | `~/.claude/sessions` + `~/.claude/projects` |

- **Lista / Ãcones / Imagens**: trÃªs jeitos de ver produÃ§Ã£o, publicaÃ§Ã£o e terminais.
- **Filas**: cada item com um estado sÃ³ â€” `pendente`, `publicando`, `feito`, `erro`,
  `retirado` â€” nÃ£o importa se a sua fila usa `status`, `estado`, `queued`, `done`â€¦
  Arquivo de fila vazio ou corrompido vira alerta vermelho (Ã© o sinal de que quem consome
  a fila parou).
- **SessÃ£o**: clique numa sessÃ£o e veja as abas **Dados** (quem abriu, processos pais,
  modelo, contexto, custo), **ConteÃºdo** (a conversa, sÃ³ leitura, segredos mascarados) e
  **Terminal** (tela ao vivo e digitar: sÃ³ com o Assumir ligado e em sessÃµes abertas no tmux do painel).
- **Organizar**: troca os quadros de lugar (toque num e depois no outro, ou arraste).
  Fica guardado no navegador (`painel.layout`).
- **Conversar** (gaveta lateral, desligada por padrÃ£o): falar com um bot seu por HTTP ou
  com uma sessÃ£o aberta no tmux do painel, e abrir um **Novo terminal**.
- **Voz**: com a voz ligada, o navegador fala sÃ³ os alertas que aparecerem depois.

**Jarvis (`/jarvis`)** â€” os mesmos dados num visual de HUD: nÃºcleo animado, frase curta
por sistema, agenda dos timers, "Bom dia, <nome>" falado (o nome vem da config) e atalhos
de teclado (1 Bom dia Â· 2 Status Â· 3 O que espera Â· 4 Modo foco Â· 5 Trocar visÃ£o).

## InstalaÃ§Ã£o

```bash
git clone https://github.com/inematds/painel-agentes
cd painel-agentes
npm ci && npm run build
cp painel.config.exemplo.json painel.config.json   # edite os caminhos (ou apague o que nÃ£o usa)
npm run senha                                       # define a senha (sÃ³ o hash fica em disco)
npm start                                           # http://127.0.0.1:3143/painel
```

Requisitos: Node 20+ (testado no 22), Linux (os dados da mÃ¡quina vÃªm do `/proc`).
`better-sqlite3` Ã© **opcional**: se nÃ£o instalar (ou nÃ£o compilar), o quadro Bots sÃ³ mostra
os serviÃ§os.

Para deixar rodando sozinho, um serviÃ§o do systemd do usuÃ¡rio basta:

```ini
# ~/.config/systemd/user/painel-agentes.service
[Service]
WorkingDirectory=%h/painel-agentes
ExecStart=/usr/bin/node dist/index.js
Restart=on-failure
[Install]
WantedBy=default.target
```

## Modo demonstraÃ§Ã£o

```bash
npm run build && npm run demo        # = PAINEL_DEMO=1 node dist/index.js
```

Dados **inventados** e plausÃ­veis nos 9 grupos (filas com itens em todos os estados, 6
sessÃµes de exemplo com ðŸ‘¤ e ðŸ¤–, alertas, crÃ©ditos, sites, vagas). NÃ£o lÃª nenhum arquivo,
nÃ£o roda nenhum comando, nÃ£o acessa a rede. **Sem login**, por isso sÃ³ responde no
`127.0.0.1` (bind de fora Ã© recusado) e toda escrita devolve 403. Serve para print,
gravaÃ§Ã£o de vÃ­deo e para conhecer a tela antes de configurar.

## ConfiguraÃ§Ã£o (`painel.config.json`)

Toda chave Ã© opcional. Sem a chave, o quadro mostra **"nÃ£o configurado"** â€” nunca erro.
Arquivo configurado que nÃ£o existe aparece como "sem dados". `~` vale para a sua pasta.
Outro caminho: `PAINEL_CONFIG=/caminho/config.json`.

| Chave | O que Ã© | PadrÃ£o |
|---|---|---|
| `titulo` | nome no topo: "Painel <titulo>" | `de agentes` |
| `nome_falado` | como o Jarvis chama vocÃª | `vocÃª` |
| `porta`, `bind` | onde ouvir (tambÃ©m `PAINEL_PORT`, `PAINEL_BIND`) | `3143`, `127.0.0.1` |
| `pasta_dados` | senha (hash), sessÃµes de login e logs | `~/.config/painel-agentes` |
| `maquina.memoria_min_gb` / `disco_max_pct` / `gpu` | limites dos alertas; `gpu:false` desliga a leitura do kernel | `1` / `90` / `true` |
| `servicos` | unidades do systemd do usuÃ¡rio a vigiar | `[]` |
| `bots` | lista de `{nome, banco, tabela}`: SQLite aberto sÃ³ para leitura; sÃ³ `id` e `status` sÃ£o obrigatÃ³rios (`tarefa`, `fila`, `erro`, `resultado`, `criado_em`, `terminado_em` entram se existirem) | `[]` |
| `producao.rodadas` | JSONL com `{ts, unidade, fase: inicio\|fim, resultado, motivo, dur_s}` | â€” |
| `producao.esperas` | JSON `{chave: {estado, desde, teto_h}}` de trabalhos longos | â€” |
| `producao.timers` / `timers_ignorar` | mostra `systemctl --user list-timers` / regex de timers a esconder | `false` / â€” |
| `publicacao.historico` | JSONL de envios `{data, canal, titulo, url, video_id}` | â€” |
| `publicacao.filas` | lista de `{chave, nome, arquivo, formato: json\|txt\|esperas, quem}` (`quem` = quem consome a fila, sÃ³ para leitura humana) | `[]` |
| `creditos.limites_claude` | JSON que a sua statusline grava com `rate_limits` | â€” |
| `creditos.sessoes_codex` | pasta das sessÃµes do Codex | `~/.codex/sessions` |
| `creditos.avisos` | lista `[{titulo, ate: "AAAA-MM-DD", nivel: aviso\|erro\|info}]` | `~/.config/painel-agentes/avisos.json` |
| `sites` | URLs a checar | `[]` |
| `vagas.arquivo` | `{"gpu": 1, "_teto": {"gpu": 2}}` | â€” |
| `vagas.status_comando` | comando que imprime o status em JSON (lista de argumentos) | â€” |
| `vagas.mudar_comando` | comando chamado como `<cmd> <classe> <n>` pelos botÃµes âˆ’ / + | â€” (sÃ³ leitura) |
| `vagas.internas` | concorrÃªncia interna de cada bot, sÃ³ para mostrar | `{}` |
| `terminais.sessoes_claude` / `projetos_claude` | onde o Claude Code grava sessÃµes e conversas | `~/.claude/sessions` / `~/.claude/projects` |
| `terminais.retratos` | pasta com `<id>.json` que a sua statusline grava (modelo, contexto, custo) | â€” |
| `terminais.comando` | alternativa: um comando seu que lista as sessÃµes em JSON | â€” |
| `terminais.unidades` | nome amigÃ¡vel por unidade: `{"robo.service": "robÃ´ diÃ¡rio"}` | `{}` |
| `assumir.tmux_servidor` | servidor tmux do Assumir (`tmux -L <nome>`) | `painel` |
| `novo_terminal.raiz` / `lancador` | onde o "Novo terminal" pode abrir e o que roda | `~/projetos` / `claude` |
| `chat.bot.nome` / `url` | bot da gaveta Conversar: `POST {texto}` â†’ `{respostas: [...]}` | `Bot` / â€” (desligado) |
| `pendencias` | Markdown cujos `- **tÃ­tulo**` e `### tÃ­tulo` (antes de `## Resolvidas`) viram itens | â€” |

O exemplo completo estÃ¡ em [`painel.config.exemplo.json`](painel.config.exemplo.json).

## SeguranÃ§a

- **Loopback por padrÃ£o.** Sobe em `127.0.0.1`. Para abrir na rede, `bind: "0.0.0.0"` â€”
  e aÃ­ **a senha Ã© obrigatÃ³ria**: sem senha definida o painel recusa o bind e fica no
  loopback.
- **Senha**: `npm run senha` guarda sÃ³ o hash scrypt (arquivo 600). SessÃ£o em cookie
  HttpOnly + SameSite, aparelho lembrado por 365 dias deslizantes, 5 erros por IP = 15 min
  bloqueado, "Sair de todos os aparelhos". Todo POST exige o cabeÃ§alho `X-Painel: 1` e a
  mesma origem (CSRF).
- **SÃ³ leitura**: o painel nÃ£o chama modelo nem API; os bancos abrem `readonly`; segredos
  que aparecem em conversa e terminal (chaves `sk-â€¦`, tokens do GitHub, JWT, `senha=`â€¦) sÃ£o
  mascarados antes de sair.
- **Assumir e Novo terminal: desligados por padrÃ£o** (`PAINEL_ASSUMIR=1` liga).
  âš ï¸ **Risco**: Assumir **digita no terminal do agente**. Se o Claude ali roda sem pedir
  permissÃ£o, quem entrar no painel manda na mÃ¡quina. SÃ³ funciona em sessÃµes abertas no tmux
  do painel (`tmux -L painel new -s nome claude`), "Novo terminal" sÃ³ abre dentro da raiz
  configurada e cada envio vai para `<pasta_dados>/assumir.log` (sÃ³ o inÃ­cio, mascarado).
- **Conversa com bot: desligada por padrÃ£o** (`PAINEL_CHAT=1` **e** `chat.bot.url`).
  âš ï¸ Mesmo risco: o texto vai direto para o seu bot.
- RecomendaÃ§Ã£o: com Assumir ou Conversa ligados, use **sÃ³ em rede local ou numa VPN**;
  nunca exponha direto na internet. Login opcional pelo Cloudflare Access
  (`PAINEL_CF_ACCESS_AUD`, `PAINEL_CF_ACCESS_TEAM`, `PAINEL_EMAILS`) se vocÃª publicar o
  painel por um tÃºnel.

## O processo, do inÃ­cio ao fim

Legenda: ðŸ§  vocÃª Â· âš™ï¸ script/serviÃ§o Â· ðŸ¤– agente

1. ðŸ§  **Instalar** â€” `npm ci && npm run build`.
2. ðŸ§  **Conhecer a tela** â€” `npm run demo` e abrir `http://127.0.0.1:3143/painel` (e `/jarvis`).
3. ðŸ§  **Configurar** â€” `cp painel.config.exemplo.json painel.config.json`; apagar o que nÃ£o usa, apontar os caminhos.
4. ðŸ§  **Definir a senha** â€” `npm run senha` (ou `npm run senha -- --gerar`).
5. âš™ï¸ **Subir** â€” `npm start` (ou o serviÃ§o do systemd acima).
6. ðŸ¤– **Os agentes trabalham** â€” seus timers, bots e sessÃµes do Claude Code escrevem nos arquivos de rodadas, filas e esperas; o Claude Code grava as sessÃµes em `~/.claude`.
7. âš™ï¸ **O painel lÃª** â€” a cada 15 s a tela pede `/api/painel`; a coleta tem cache de 5 s e nunca escreve nada.
8. âš™ï¸ **Alertas** â€” as regras marcam o que pede atenÃ§Ã£o; a voz fala sÃ³ o que for novo.
9. ðŸ§  **Agir** â€” abrir o quadro, ver a falha completa, a conversa da sessÃ£o, mudar vagas (se `mudar_comando` estiver configurado).
10. ðŸ§  **(Opcional) Assumir / Conversar** â€” `PAINEL_ASSUMIR=1` e/ou `PAINEL_CHAT=1`, sÃ³ em rede de confianÃ§a.

## Desenvolvimento

```bash
npm test                 # vitest (65 testes, inclusive modo demo e config vazia)
npx tsc --noEmit
```

Regra da tela: o JS do cliente vive dentro de `String.raw` em `src/tela/*.ts` â€” **nada de
crase nem `${` dentro dele**, sÃ³ concatenaÃ§Ã£o (ES5). Os testes conferem.

## LicenÃ§a

MIT Â© INEMA

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe