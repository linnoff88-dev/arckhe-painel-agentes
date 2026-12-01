ï»¿# painel-agentes

[![painel-agentes](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O painel-agentes êÂ© uma pêÂ¡gina que roda no seu computador e mostra, numa tela sêÂ³, tudo o que seus agentes de IA estêÂ£o fazendo: as sessêÂµes do Claude Code abertas (e se foi vocêÂª ou um robêÂ´ que abriu), os bots, as filas de publicaêÂ§êÂ£o, os limites da assinatura e se seus sites estêÂ£o no ar. Serve para quem deixa vêÂ¡rios agentes trabalhando e perde a conta de onde estêÂ¡ cada um. VocêÂª troca os quadros de lugar como preferir e, se quiser, conversa com um bot ou terminal ali mesmo. Precisa de Node 20+ e Linux; para sêÂ³ conhecer, o modo demonstraêÂ§êÂ£o nêÂ£o lêÂª nada seu.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo, com as telas): **https://linnoff88-dev.github.io/arckhe-/guia/**

VersêÂ£o simples em Python (um arquivo): [jarvis-painel](https://linnoff88-dev.github.io/arckhe-/guia/).

## Em detalhe

Painel de monitoramento para quem deixa **agentes de IA trabalhando numa mêÂ¡quina**
(Claude Code, Codex, bots, timers do systemd). Numa tela sêÂ³: a saêÂºde da mêÂ¡quina, os
bots, as rodadas automêÂ¡ticas, as filas de publicaêÂ§êÂ£o, os limites da assinatura, os
sites, as vagas de trabalho pesado e **todas as sessêÂµes do Claude Code abertas agora**,
com quem abriu cada uma (ê°Å¸âÂ¤ vocêÂª ou ê°Å¸Â¤â um agente).

Node 22 + TypeScript, sem framework, sem build no cliente, sem banco prêÂ³prio. SêÂ³ lêÂª o
que jêÂ¡ estêÂ¡ na mêÂ¡quina. Inspirado no painel do ARCKHÉ.

## Para quem êÂ©

- Quem roda vêÂ¡rios agentes/robêÂ´s na prêÂ³pria mêÂ¡quina ou numa VPS e quer saber, de relance,
  o que estêÂ¡ rodando, o que falhou e o que estêÂ¡ esperando por vocêÂª.
- Quem quer uma TV/monitor ligado no canto mostrando o estado de tudo, com voz avisando
  sêÂ³ os alertas novos.

## O que aparece na tela

**Painel clêÂ¡ssico (`/painel`)** ê¢â¬â 9 quadros:

| Quadro | O que mostra | De onde vem |
|---|---|---|
| Esperando vocêÂª | falhas, rodadas presas, esperas que passaram do teto, terminais interrompidos, avisos com prazo, suas pendêÂªncias | junta os outros grupos + arquivo de pendêÂªncias |
| MêÂ¡quina | memêÂ³ria (e cache de disco), disco, carga, reinêÂ­cios, GPU sem memêÂ³ria | `/proc`, `statfs`, `journalctl` |
| Bots | serviêÂ§os do systemd e, de cada banco SQLite, rodando / na fila / falhas 24 h | `systemctl --user`, bancos da config (sêÂ³ leitura) |
| ProduêÂ§êÂ£o | rodadas do dia, presas (> 90 min), falhas, esperas longas, prêÂ³ximos timers | `rodadas.jsonl`, arquivo de esperas, `systemctl --user list-timers` |
| PublicaêÂ§êÂ£o | envios de hoje e da semana por canal e **as filas item por item** | histêÂ³rico JSONL + filas da config |
| CrêÂ©ditos e logins | % dos limites do Claude e do Codex e avisos manuais com prazo | JSON da sua statusline, `~/.codex/sessions`, `avisos.json` |
| Sites | se cada site respondeu e em quanto tempo (1 GET a cada 5 min, sêÂ³ com o painel aberto) | lista da config |
| Vagas | quantos trabalhos pesados podem rodar juntos por classe (gpu, renderê¢â¬Â¦) e quem ocupa | arquivo de vagas + comando de status (opcionais) |
| Terminais | sessêÂµes do Claude Code vivas e interrompidas: projeto, modelo, contexto, êÂºltima atividade | `~/.claude/sessions` + `~/.claude/projects` |

- **Lista / êÂcones / Imagens**: trêÂªs jeitos de ver produêÂ§êÂ£o, publicaêÂ§êÂ£o e terminais.
- **Filas**: cada item com um estado sêÂ³ ê¢â¬â `pendente`, `publicando`, `feito`, `erro`,
  `retirado` ê¢â¬â nêÂ£o importa se a sua fila usa `status`, `estado`, `queued`, `done`ê¢â¬Â¦
  Arquivo de fila vazio ou corrompido vira alerta vermelho (êÂ© o sinal de que quem consome
  a fila parou).
- **SessêÂ£o**: clique numa sessêÂ£o e veja as abas **Dados** (quem abriu, processos pais,
  modelo, contexto, custo), **ConteêÂºdo** (a conversa, sêÂ³ leitura, segredos mascarados) e
  **Terminal** (tela ao vivo e digitar: sêÂ³ com o Assumir ligado e em sessêÂµes abertas no tmux do painel).
- **Organizar**: troca os quadros de lugar (toque num e depois no outro, ou arraste).
  Fica guardado no navegador (`painel.layout`).
- **Conversar** (gaveta lateral, desligada por padrêÂ£o): falar com um bot seu por HTTP ou
  com uma sessêÂ£o aberta no tmux do painel, e abrir um **Novo terminal**.
- **Voz**: com a voz ligada, o navegador fala sêÂ³ os alertas que aparecerem depois.

**Jarvis (`/jarvis`)** ê¢â¬â os mesmos dados num visual de HUD: nêÂºcleo animado, frase curta
por sistema, agenda dos timers, "Bom dia, <nome>" falado (o nome vem da config) e atalhos
de teclado (1 Bom dia êÂ· 2 Status êÂ· 3 O que espera êÂ· 4 Modo foco êÂ· 5 Trocar visêÂ£o).

## InstalaêÂ§êÂ£o

```bash
git clone https://github.com/linnoff88-dev/painel-agentes
cd painel-agentes
npm ci && npm run build
cp painel.config.exemplo.json painel.config.json   # edite os caminhos (ou apague o que nêÂ£o usa)
npm run senha                                       # define a senha (sêÂ³ o hash fica em disco)
npm start                                           # http://127.0.0.1:3143/painel
```

Requisitos: Node 20+ (testado no 22), Linux (os dados da mêÂ¡quina vêÂªm do `/proc`).
`better-sqlite3` êÂ© **opcional**: se nêÂ£o instalar (ou nêÂ£o compilar), o quadro Bots sêÂ³ mostra
os serviêÂ§os.

Para deixar rodando sozinho, um serviêÂ§o do systemd do usuêÂ¡rio basta:

```ini
# ~/.config/systemd/user/painel-agentes.service
[Service]
WorkingDirectory=%h/painel-agentes
ExecStart=/usr/bin/node dist/index.js
Restart=on-failure
[Install]
WantedBy=default.target
```

## Modo demonstraêÂ§êÂ£o

```bash
npm run build && npm run demo        # = PAINEL_DEMO=1 node dist/index.js
```

Dados **inventados** e plausêÂ­veis nos 9 grupos (filas com itens em todos os estados, 6
sessêÂµes de exemplo com ê°Å¸âÂ¤ e ê°Å¸Â¤â, alertas, crêÂ©ditos, sites, vagas). NêÂ£o lêÂª nenhum arquivo,
nêÂ£o roda nenhum comando, nêÂ£o acessa a rede. **Sem login**, por isso sêÂ³ responde no
`127.0.0.1` (bind de fora êÂ© recusado) e toda escrita devolve 403. Serve para print,
gravaêÂ§êÂ£o de vêÂ­deo e para conhecer a tela antes de configurar.

## ConfiguraêÂ§êÂ£o (`painel.config.json`)

Toda chave êÂ© opcional. Sem a chave, o quadro mostra **"nêÂ£o configurado"** ê¢â¬â nunca erro.
Arquivo configurado que nêÂ£o existe aparece como "sem dados". `~` vale para a sua pasta.
Outro caminho: `PAINEL_CONFIG=/caminho/config.json`.

| Chave | O que êÂ© | PadrêÂ£o |
|---|---|---|
| `titulo` | nome no topo: "Painel <titulo>" | `de agentes` |
| `nome_falado` | como o Jarvis chama vocêÂª | `vocêÂª` |
| `porta`, `bind` | onde ouvir (tambêÂ©m `PAINEL_PORT`, `PAINEL_BIND`) | `3143`, `127.0.0.1` |
| `pasta_dados` | senha (hash), sessêÂµes de login e logs | `~/.config/painel-agentes` |
| `maquina.memoria_min_gb` / `disco_max_pct` / `gpu` | limites dos alertas; `gpu:false` desliga a leitura do kernel | `1` / `90` / `true` |
| `servicos` | unidades do systemd do usuêÂ¡rio a vigiar | `[]` |
| `bots` | lista de `{nome, banco, tabela}`: SQLite aberto sêÂ³ para leitura; sêÂ³ `id` e `status` sêÂ£o obrigatêÂ³rios (`tarefa`, `fila`, `erro`, `resultado`, `criado_em`, `terminado_em` entram se existirem) | `[]` |
| `producao.rodadas` | JSONL com `{ts, unidade, fase: inicio\|fim, resultado, motivo, dur_s}` | ê¢â¬â |
| `producao.esperas` | JSON `{chave: {estado, desde, teto_h}}` de trabalhos longos | ê¢â¬â |
| `producao.timers` / `timers_ignorar` | mostra `systemctl --user list-timers` / regex de timers a esconder | `false` / ê¢â¬â |
| `publicacao.historico` | JSONL de envios `{data, canal, titulo, url, video_id}` | ê¢â¬â |
| `publicacao.filas` | lista de `{chave, nome, arquivo, formato: json\|txt\|esperas, quem}` (`quem` = quem consome a fila, sêÂ³ para leitura humana) | `[]` |
| `creditos.limites_claude` | JSON que a sua statusline grava com `rate_limits` | ê¢â¬â |
| `creditos.sessoes_codex` | pasta das sessêÂµes do Codex | `~/.codex/sessions` |
| `creditos.avisos` | lista `[{titulo, ate: "AAAA-MM-DD", nivel: aviso\|erro\|info}]` | `~/.config/arckhe-painel-agentes/avisos.json` |
| `sites` | URLs a checar | `[]` |
| `vagas.arquivo` | `{"gpu": 1, "_teto": {"gpu": 2}}` | ê¢â¬â |
| `vagas.status_comando` | comando que imprime o status em JSON (lista de argumentos) | ê¢â¬â |
| `vagas.mudar_comando` | comando chamado como `<cmd> <classe> <n>` pelos botêÂµes ê¢Ëâ / + | ê¢â¬â (sêÂ³ leitura) |
| `vagas.internas` | concorrêÂªncia interna de cada bot, sêÂ³ para mostrar | `{}` |
| `terminais.sessoes_claude` / `projetos_claude` | onde o Claude Code grava sessêÂµes e conversas | `~/.claude/sessions` / `~/.claude/projects` |
| `terminais.retratos` | pasta com `<id>.json` que a sua statusline grava (modelo, contexto, custo) | ê¢â¬â |
| `terminais.comando` | alternativa: um comando seu que lista as sessêÂµes em JSON | ê¢â¬â |
| `terminais.unidades` | nome amigêÂ¡vel por unidade: `{"robo.service": "robêÂ´ diêÂ¡rio"}` | `{}` |
| `assumir.tmux_servidor` | servidor tmux do Assumir (`tmux -L <nome>`) | `painel` |
| `novo_terminal.raiz` / `lancador` | onde o "Novo terminal" pode abrir e o que roda | `~/projetos` / `claude` |
| `chat.bot.nome` / `url` | bot da gaveta Conversar: `POST {texto}` ê¢â â `{respostas: [...]}` | `Bot` / ê¢â¬â (desligado) |
| `pendencias` | Markdown cujos `- **têÂ­tulo**` e `### têÂ­tulo` (antes de `## Resolvidas`) viram itens | ê¢â¬â |

O exemplo completo estêÂ¡ em [`painel.config.exemplo.json`](painel.config.exemplo.json).

## SeguranêÂ§a

- **Loopback por padrêÂ£o.** Sobe em `127.0.0.1`. Para abrir na rede, `bind: "0.0.0.0"` ê¢â¬â
  e aêÂ­ **a senha êÂ© obrigatêÂ³ria**: sem senha definida o painel recusa o bind e fica no
  loopback.
- **Senha**: `npm run senha` guarda sêÂ³ o hash scrypt (arquivo 600). SessêÂ£o em cookie
  HttpOnly + SameSite, aparelho lembrado por 365 dias deslizantes, 5 erros por IP = 15 min
  bloqueado, "Sair de todos os aparelhos". Todo POST exige o cabeêÂ§alho `X-Painel: 1` e a
  mesma origem (CSRF).
- **SêÂ³ leitura**: o painel nêÂ£o chama modelo nem API; os bancos abrem `readonly`; segredos
  que aparecem em conversa e terminal (chaves `sk-ê¢â¬Â¦`, tokens do GitHub, JWT, `senha=`ê¢â¬Â¦) sêÂ£o
  mascarados antes de sair.
- **Assumir e Novo terminal: desligados por padrêÂ£o** (`PAINEL_ASSUMIR=1` liga).
  ê¢Å¡Â ê¯Â¸Â **Risco**: Assumir **digita no terminal do agente**. Se o Claude ali roda sem pedir
  permissêÂ£o, quem entrar no painel manda na mêÂ¡quina. SêÂ³ funciona em sessêÂµes abertas no tmux
  do painel (`tmux -L painel new -s nome claude`), "Novo terminal" sêÂ³ abre dentro da raiz
  configurada e cada envio vai para `<pasta_dados>/assumir.log` (sêÂ³ o inêÂ­cio, mascarado).
- **Conversa com bot: desligada por padrêÂ£o** (`PAINEL_CHAT=1` **e** `chat.bot.url`).
  ê¢Å¡Â ê¯Â¸Â Mesmo risco: o texto vai direto para o seu bot.
- RecomendaêÂ§êÂ£o: com Assumir ou Conversa ligados, use **sêÂ³ em rede local ou numa VPN**;
  nunca exponha direto na internet. Login opcional pelo Cloudflare Access
  (`PAINEL_CF_ACCESS_AUD`, `PAINEL_CF_ACCESS_TEAM`, `PAINEL_EMAILS`) se vocêÂª publicar o
  painel por um têÂºnel.

## O processo, do inêÂ­cio ao fim

Legenda: ê°Å¸Â§Â  vocêÂª êÂ· ê¢Å¡â¢ê¯Â¸Â script/serviêÂ§o êÂ· ê°Å¸Â¤â agente

1. ê°Å¸Â§Â  **Instalar** ê¢â¬â `npm ci && npm run build`.
2. ê°Å¸Â§Â  **Conhecer a tela** ê¢â¬â `npm run demo` e abrir `http://127.0.0.1:3143/painel` (e `/jarvis`).
3. ê°Å¸Â§Â  **Configurar** ê¢â¬â `cp painel.config.exemplo.json painel.config.json`; apagar o que nêÂ£o usa, apontar os caminhos.
4. ê°Å¸Â§Â  **Definir a senha** ê¢â¬â `npm run senha` (ou `npm run senha -- --gerar`).
5. ê¢Å¡â¢ê¯Â¸Â **Subir** ê¢â¬â `npm start` (ou o serviêÂ§o do systemd acima).
6. ê°Å¸Â¤â **Os agentes trabalham** ê¢â¬â seus timers, bots e sessêÂµes do Claude Code escrevem nos arquivos de rodadas, filas e esperas; o Claude Code grava as sessêÂµes em `~/.claude`.
7. ê¢Å¡â¢ê¯Â¸Â **O painel lêÂª** ê¢â¬â a cada 15 s a tela pede `/api/painel`; a coleta tem cache de 5 s e nunca escreve nada.
8. ê¢Å¡â¢ê¯Â¸Â **Alertas** ê¢â¬â as regras marcam o que pede atenêÂ§êÂ£o; a voz fala sêÂ³ o que for novo.
9. ê°Å¸Â§Â  **Agir** ê¢â¬â abrir o quadro, ver a falha completa, a conversa da sessêÂ£o, mudar vagas (se `mudar_comando` estiver configurado).
10. ê°Å¸Â§Â  **(Opcional) Assumir / Conversar** ê¢â¬â `PAINEL_ASSUMIR=1` e/ou `PAINEL_CHAT=1`, sêÂ³ em rede de confianêÂ§a.

## Desenvolvimento

```bash
npm test                 # vitest (65 testes, inclusive modo demo e config vazia)
npx tsc --noEmit
```

Regra da tela: o JS do cliente vive dentro de `String.raw` em `src/tela/*.ts` ê¢â¬â **nada de
crase nem `${` dentro dele**, sêÂ³ concatenaêÂ§êÂ£o (ES5). Os testes conferem.

## LicenêÂ§a

MIT êÂ© ARCKHÉ

---

Projeto  - ARCKHÉe