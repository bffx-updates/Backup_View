# Backup View — visualizador de backup da BFMiDi

Página **standalone** (abre por duplo-clique, `file://`, sem servidor e sem
internet) que lê um backup do editor (`bfmidi-backup-*.json`, v2 ou v3) ou o
texto do `/log` / `/diag` salvo da controladora (`.txt`). Nada sai do navegador.
**Só leitura**: quem edita é o editor.

## Uso (remodelagem de 12/dez/2026)

Abra `index.html`, clique em **ABRIR BACKUP** (ou arraste o arquivo). A página
abre no **Painel**. À esquerda (no celular, na barra de baixo) ficam as 5 áreas:

| Área | O que mostra |
|---|---|
| **Painel** (título "Visão geral") | Foto do modelo, anel do diagnóstico dos presets, mapa com filtro Todos / Com conflito, lista "Para revisar", saúde, canais MIDI, atividade recente, imagens e ícones e footswitches. Sem arquivo aberto, a tela inicial tem VER DEMONSTRAÇÃO. Versão anterior desta linha: o veredito (quantos problemas e pontos de atenção, cada um abre o lugar certo), a controladora (modelo, firmware, modo amigável por perfil, data do backup), 4 indicadores (presets, presets com conflito, footswitches em uso, imagens e ícones), o **mapa de presets** (um botão por preset, com a cor do LED e o selo de gravidade), a saúde, os footswitches por modo, os canais MIDI em uso e os últimos movimentos. **COPIAR RESUMO** leva o texto para o suporte. |
| **Presets** | Um seletor só (bancos, presets 1..6, com um ponto na cor da gravidade onde há conflito; layer 1/2 no cabeçalho) e três abas: **Visão geral** (o que sai na chamada — PC, canal com o aparelho e os extras à vista — e os footswitches; tocar num FS abre tudo o que ele manda em cada gesto), **MIDI** (a tabela do que sai na chamada, na ordem, e os gestos de cada FS — o antigo MONITOR) e **Conflitos** (o assistente de conflitos, ver abaixo). |
| **Controladora** | A config global, só leitura, nos grupos do menu do editor: Hardware, Modo amigável (canais, perfis, aparelhos personalizados), Footswitches (FS GLOBAL, externos, pedal de expressão), Bancos (ligados, início automático, chamada de presets, combos), LEDs, Tela, Tempos e MIDI, Imagens e ícones (galeria com os presets que usam cada uma) e Todas as chaves. Substituiu o `index_completo.html`. |
| **Saúde** | Um veredito só, juntando a chave `status` (na hora do backup) e a BLACKBOX do log (desde que ligou): a causa mais provável primeiro (o motivo do último reinício, lido do log de boot, e os diagnósticos graves), as perguntas (memória, Wi-Fi, travou, footswitches, sinal, memória de presets, erros) e, recolhidos, **Detalhes técnicos** (o antigo LOG VIEW avançado), o log de boot e os relatórios de aparelho USB. |
| **Histórico** | Os últimos movimentos, do mais novo ao mais antigo, com filtro por tipo e origem; tocar num movimento de preset abre o preset. |

Arquivo só de log (`.txt`) deixa ativas só Painel e Saúde.

Com **PERFIS** do modo amigável ligados, o aparelho de cada canal é o do perfil do
banco (o banco B pode ser de outro aparelho que o banco A).

**Rotas** no `#` da URL, para o suporte mandar um link: `#resumo` (o Painel),
`#presets/A3/midi`, `#presets/B1/conflitos`, `#controladora/bancos`, `#saude`,
`#historico`. Uma rota aberta antes do arquivo vale assim que ele é carregado.

**Teclado**: `←` `→` banco, `1`..`6` preset, `V` `M` `C` abas, `Alt`+`1`..`5`
áreas, `?` a janela de atalhos.

**Gravidade** — uma escala só na página toda: **OK** (verde), **CONFERIR**
(azul; pode ser de propósito), **ATENÇÃO** (âmbar) e **PROBLEMA** (vermelho).

Os nomes de CC/PC seguem o MODO AMIGÁVEL do backup (global ou por canal),
inclusive USER 1/2/3, comandos especiais (128+), NRPN do Kemper (200–321) e
parâmetros internos da GP-5 (400+).

`demos/` tem dois backups reais pra testar (nunca publicar).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | A página inteira (HTML + CSS + JS). Tabelas do firmware/editor copiadas à mão: paleta de display, modelos, `SW_MODE_IDS`, `MATCH_MODE_OPTIONS` (nomes) e `MATCH_MODE_PEDAL`, e as ações da chamada de presets (`PC_ACTIONS`, append-only como no firmware). |
| `data.js` | **GERADO** por `build.mjs`: os ícones compilados (`webApp/icons/sw/`) em base64 + `PC_LABELS`/`CC_LABELS` (`webApp/pedal_labels.js`) + Kemper NRPN + GP-5. |
| `build.mjs` | Regenera `data.js`. Rodar na raiz do repo: `node "Backup View/build.mjs"`. |

A versão antiga com edição e EXPORTAR do `global_config` (`index_completo.html`)
saiu da pasta e do repo publicado em 12/dez/2026: está em `output/backup_view_backup/2026-12-12/`,
junto com a página de antes da remodelagem.

## Quando regenerar / atualizar

- Mudou ícone (`py tools/build_icons.py`) ou pedal do modo amigável
  (`pedal_labels.js`) → `node "Backup View/build.mjs"`.
- Entrou **placa**, **modo de SW** ou **pedal** novo no `app.jsx` → copie a
  linha correspondente pras tabelas no topo do `<script>` do `index.html` (são
  espelhos posicionais, append-only, como no editor).
- Mudou a `DISPLAY_PALETTE` → refaça `BASE_COLORS`/`MISC` no `index.html`.

A composição do tile é um porte simplificado do `icon_tile_render`.

## Visual (remodelagem de 12/dez/2026)

A pele é a do **DESIGN_SYSTEM** (`DESIGN_SYSTEM/DESIGN_SYSTEM.md`, tema escuro):
os tokens `--bfx-*` estão **copiados** no topo do `<style>` (a página abre por
`file://`, sem internet, então não liga no `bfx.css`) — mudou um token lá,
atualize aqui. Fundo quase preto com o refletor azul e o grão, cartões de vidro
com a aresta clara em cima, item escolhido **aceso** (aro de 1 px + banho
azul), azul **cheio** só no ABRIR BACKUP. Escadas fixas: raio 28/20/16/12/999,
letra 12/14/16/20. Peças: cartão (`card()`), seção recolhível (`fold()`, a
escolha vale até abrir outro arquivo), ficha, selo de gravidade (`sevPill`),
segmentado, abas, chave/valor (`kvList`), tabela, item de diagnóstico (o
mesmo em Saúde e Conflitos) e número grande. Cor de dado (LED, paleta do
display, fases do loop) continua colorida; cor de estado só na escala de
gravidade.

Layout: menu à esquerda a partir de 900 px; abaixo disso, barra fixa embaixo
com as 5 áreas e o seletor de preset preso no alto (os bancos fora do backup
somem). Conferido a 1440, 1024, 768 e 390 px com os dois backups de `demos/`
e um backup real com log: nenhuma área passa da largura da tela.

> As seções LOG VIEW, MONITOR e CONFLITOS abaixo são o registro de quando cada um
> era um botão no topo. Desde a remodelagem de 12/dez/2026 eles são, nessa ordem,
> Saúde › Detalhes técnicos, Presets › MIDI e Presets › Conflitos; a lógica não mudou.

## LOG VIEW (06/nov/2026)

Botão **LOG VIEW** no topo: troca a página pela telemetria da **blackbox** do
firmware (`BLACKBOX.h`, a partir da 15.6 republicada em 06/nov/2026). A página
lê a linha `DIAG-JSON {...}` que o firmware põe no fim do `GET /log` — o editor já
guarda esse texto no backup, chave `boot_log`. Também abre o **texto puro** do
`/log` ou do `/diag` salvo da controladora (`.txt`), que entra direto no LOG VIEW.

**Tela principal simples (07/nov/2026, depois do painel abaixo)**: o dono achou o
painel com informação demais — o que ele quer é saber se algo está errado. O LOG VIEW
abre agora num veredito (TUDO CERTO / ATENÇÃO / TEM PROBLEMA) e numa lista de 5–6
perguntas com resposta direta (`lvChecks` / `lvSimple`): memória interna (heap, com o
medidor), Wi-Fi travando a controladora, travou ou reiniciou sozinha, footswitches,
sinal do Wi-Fi e memória de presets. O painel descrito a seguir foi para dentro do
AVANÇADOS, antes do detalhado.

**Painel por área (no AVANÇADOS)**: o LOG VIEW abria num painel de saúde — selo
geral (SAUDÁVEL / ATENÇÃO / CUIDADO / PROBLEMA, com um anel de um gomo por área),
seis áreas com estado e medidor de faixas verde/amarela/vermelha (Estabilidade,
Resposta, Footswitches, Wi-Fi, Memória e, com a F1, Armazenamento), **O que fazer**
com até 3 itens do diagnóstico e a faixa **Minuto a minuto** (um quadrado por
minuto e por área). Tudo o que segue abaixo fica atrás do botão **AVANÇADOS**
(estado lembrado no `localStorage`, chave `bv_lv_adv`). As regras de estado moram
em `lvHealth` (por área) e `LV_STRIP` (por minuto): limiar novo entra ali.

**Demora normal não é falha (07/nov/2026)**: volta lenta explicada por uma
operação com tempo conhecido — carregar o editor, ler a imagem de fundo, gravar
preset ou config, fazer backup, ligar a controladora, atender o editor pelo cabo,
trocar de preset — dentro do tempo esperado sai da conta (`e.exp` em cada período
lento, `lvEpExpect`). As tabelas são `LV_EXPECT_ROUTES` (começo da rota HTTP →
tempo normal máximo) e `LV_EXPECT_SUB` (sub-fase dominante → tempo normal). Acima
do tempo, ou parada de 3 s ou mais, continua sendo problema. No AVANÇADOS os
períodos normais aparecem com o selo NORMAL e em azul na linha do tempo.

No AVANÇADOS, de cima pra baixo: diagnóstico automático (o que aconteceu, por que e o
que fazer), resumo em números, linha do tempo por boot, gráficos minuto a minuto,
histogramas do tempo de volta do loop e do atraso das pisadas, tempo por fase nas
voltas lentas, períodos de lentidão, travamentos gravados na NVS, eventos e o
relatório em texto.

- **Contrato**: a ordem dos arrays (`ev`, `ep`, `min`, `stalls`) é a do
  `diag_report_json` (`"v":1`). Mudou lá, mude o `lvParse` aqui; arquivo com `v`
  maior mostra o aviso de página desatualizada.
- **Diagnósticos**: `lvDiagnose`, uma regra por bloco (`add(sev, título, texto,
  o que fazer)`), em ordem de gravidade.
- **Cores**: fases com a paleta categórica do modo escuro, girada em 3 posições
  (validada pelo validador de paleta); estados (OK/ATENÇÃO/IMPORTANTE/CRÍTICO)
  sempre com ícone e rótulo.
- A cópia em `Site/backup-view/index.html` é idêntica: mudou aqui, copie lá.

## MONITOR (26/nov/2026)

Botão **MONITOR** no topo, ao lado do LOG VIEW. Abre uma tela com os presets do banco
(seletor A..J) e, ao tocar num preset, mostra todo o MIDI que ele manda:

- **Ao chamar o preset**, na ordem em que sai do pedal: o HEADER (PC principal e extras;
  extra com valor EXP aparece como destino do pedal de expressão, sem sair na hora), a pausa
  dos TEMPOS DE DISPARO quando houver, e o que cada footswitch dispara sozinho
  (DISPARA / COMEÇA), no layer 1 e, com dual layer, no layer 2.
- **Nos footswitches**: o que cada FS manda em cada gesto (TOQUE, SEGURAR, PISAR DE NOVO,
  PISAR/SOLTAR), com os valores de liga e desliga.

É só leitura do backup (`monSw`, `monTimeline`, `renderMonitor`). As regras do disparo inicial
copiam o `swActiveSendInitialMidi` do `SW_BANK.h`: mudou lá, mude aqui. Todo PC aparece como
o `swBankSendPcLogical` o manda (`monPcSeq`): CC0 = banco e PC; no Kemper CC0 = 0, CC32 = banco
e PC; na GP-5/GP-50 só o CC0 com o número. Fora do mapa: LIVE CC dos perfis e a pausa por canal.
Um slot/seção em PC(NB) (tipo 2, 26/nov/2026) sai só com o PC cru, sem Bank Select. No SINGLE
o programa de um slot em PC é o `val` (o `num` não é usado).

## CONFLITOS (12/dez/2026)

Botão **CONFLITOS** no topo, ao lado do MONITOR: um assistente que lê cada preset e aponta o
que provavelmente está errado. No alto, o resumo do backup inteiro (quantos presets têm
provável erro ou atenção, com um botão por preset); embaixo, os presets do banco (seletor
A..J, com um ponto colorido nos bancos que têm problema) e, ao tocar num preset, a lista de
itens do mais grave ao mais leve e a tabela do que sai ao chamar o preset, com as linhas de
cada item marcadas (#n).

Três níveis: **PROVÁVEL ERRO** (vermelho), **ATENÇÃO** (amarelo) e **CONFERIR** (azul, pode ser
de propósito). As regras, todas em `conAnalyze`:

1. O mesmo aparelho troca de preset mais de uma vez na chamada (PC principal + PC extra +
   DISPARA de footswitch). Números diferentes = provável erro; o mesmo número repetido = atenção.
   Na GP-5/GP-50 o CC 0 conta como troca de preset.
2. Um CC de efeito recebe valores diferentes na chamada (vale o último); repetido igual = conferir.
3. O aparelho troca de preset DEPOIS de receber CCs (o preset novo desfaz os CCs).
4. Comando da controladora disparado sozinho na chamada (navegação = provável erro).
   SysEx (152) não entra: é mensagem para o aparelho.
5. Pedal de expressão (extra EXP) e footswitch no mesmo CC.
6. Dois footswitches do mesmo layer mandam o mesmo CC (os LEDs ficam trocados).
7. Footswitch troca o preset do aparelho dentro do LIVE enquanto outros ligam efeitos dele,
   ou chama de novo o preset do PC principal (conferir).
8. Liga e desliga mandam a mesma coisa (STOMP), FX 1 = FX 2 (CONTROL), SPIN com as 3 posições iguais.
   SysEx não entra: a mesma mensagem nos dois lados chama um tipo ou um slot.
   O CC que só alterna (`CC_TOGGLES` do `data.js`, 127 nos dois lados) também não.
9. Preset fora do que o aparelho aceita (Valeton acima de 99, ou além da lista de PCs do modelo).
10. CC 0 / CC 32 mandado à mão (Bank Select solto) — quase sempre footswitch que ficou com o
    CC 0 de fábrica. Os dois backups de `demos/` têm isso em todos os presets.
11. Envio para um canal sem aparelho no MODO AMIGÁVEL quando outros canais têm (conferir).
12. CC que não está na lista de CCs do aparelho (conferir).

Usa as MESMAS mensagens do MONITOR (`monTimeline`, `monSw`, `monPcSeq`): mudou o disparo de um
modo lá, a análise acompanha. Para isso o `monPcSeq` marca `lg` (número lógico do preset) no
PC e no CC 0 da Valeton e `bs` no Bank Select gerado, e as linhas do `monTimeline` levam
`kind` (`hdr`/`extra`/`fs`), `L` e `fs`. Regra nova = um `add(sev, título, texto, o que fazer,
itens, linhas)` dentro do `conAnalyze`. A análise do backup inteiro fica guardada em
`S.conCache` até abrir outro arquivo. Entre 721 e 1179 px os três botões de vista do topo ficam
só com o ícone (senão o nome do arquivo passa por cima deles).

## Diagnóstico de conexão (23/dez/2026)

Backup com a chave `connection_log` (editor de 23/dez/2026 em diante) ganha em Saúde o bloco
**Diagnóstico de conexão**: o texto do COPIAR DIAGNÓSTICO do app, como veio.
