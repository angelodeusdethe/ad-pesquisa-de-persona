---
name: ad-pesquisa-de-persona
description: Pesquisa profunda de persona e público-alvo a partir de UMA descrição do público. Roda os 9 prompts de persona (persona, dores/JTBD, medos, insônia, crenças limitantes, crenças científicas, 2 histórias, apelos emocionais) e garimpa Reddit, TikTok (top 50 do último ano), YouTube (top 50 do último ano), Instagram (10 maiores perfis do tema e Reels virais), comentários reais e palavras-chave, entregando uma pasta organizada de arquivos .md com matriz de temas virais x relatos do público. Use quando o usuário pedir "ad pesquisa de persona", pesquisa de público, persona completa, pesquisa de avatar, dores e medos do público, ou mandar só uma descrição de público-alvo para pesquisar.
---

# AD Pesquisa de Persona

## Input (a única coisa que o usuário entrega)

Uma descrição do público-alvo. Ex.: "mulheres de 35-50 anos com ansiedade que trabalham CLT e querem empreender".

Não peça mais nada. Derive sozinho a partir da descrição:
- `[PÚBLICO-ALVO]`: a descrição do usuário.
- `[PROBLEMA]`: o problema central (infira; se houver 2-3 candidatos, rode o principal e cite os outros).
- `[RESULTADO DESEJADO]`: o que essa pessoa quer alcançar.
- `[NICHO]`: o mercado/tema onde esse público consome conteúdo.
- `[GRANDE PROBLEMA]`: a consequência mais pesada do problema, o que ela quer ver controlado.
- `[TERMOS_BUSCA]`: 8-15 termos em PT-BR (e 3-5 em EN se o tema tiver comunidade gringa forte) que o público usaria para falar do problema, com as palavras dele, não do mercado.

Mostre essas derivações em poucas linhas ao começar e siga em frente sem esperar aprovação. Só pare se a descrição for tão vaga que `[PROBLEMA]` seja impossível de inferir.

Janela de tempo de tudo: **últimos 12 meses a partir da data de hoje**.

## Modo de conteúdo: só mapear ou mapear e transcrever (opcional)

Para os conteúdos virais (TikTok, YouTube e Instagram) há dois modos, por plataforma:
- **Só mapear** (padrão): lista dos 50 com link, métricas, gancho e tema. Não baixa nada.
- **Mapear e transcrever**: além do mapa, baixa o áudio de cada um dos 50 e transcreve **localmente** (whisper), e inclui a transcrição no mesmo documento da plataforma (ver coleta.md §Transcrição).

Como saber qual: se o pedido do usuário já disser (ex.: "transcrever só o instagram", "mapear e transcrever tudo"), siga sem perguntar. Se não disser nada, **pergunte uma única vez** com AskUserQuestion (modo e plataformas) antes de disparar a Fase 1; se o usuário não responder ou pedir para seguir, use "só mapear". Transcrever não é obrigatório e aumenta bastante o tempo.

## Arquitetura: 1 skill, 3 fases

Uma skill só, com um arquivo de referência por bloco. Não crie uma skill por etapa: as etapas dependem uma da outra e dividir só duplica contexto. Use subagentes apenas na Fase 1, onde a coleta é independente e pesada.

### Fase 1: Coleta (subagentes em paralelo)

Dispare 5 subagentes `general-purpose` na MESMA mensagem, cada um com `[PÚBLICO-ALVO]`, `[PROBLEMA]`, `[NICHO]`, `[TERMOS_BUSCA]` e a seção correspondente de `references/coleta.md`. Cada um grava seu resultado em `pesquisa-persona/<slug>/` no arquivo indicado na estrutura abaixo e devolve só um resumo curto:

1. **reddit**: subreddits principais + threads + padrões (ver coleta.md §Reddit)
2. **tiktok**: top 50 vídeos do último ano + comentários dos 10 mais virais
3. **youtube**: top 50 vídeos do último ano + comentários dos 10 mais virais
4. **keywords**: palavras-chave do público e do nicho no último ano
5. **instagram**: 10 maiores perfis do tema (separados por tipo) + Reels/posts virais do último ano + comentários dos mais fortes. Usa o Chrome logado do usuário, devagar (ver coleta.md §Instagram). Se o Instagram pedir verificação ou bloquear, pare e entregue o que tem

Se o modo for "mapear e transcrever" para alguma plataforma, a transcrição dos 50 acontece **depois** do mapa pronto, na mesma pasta, e entra como seção "Transcrições" no documento da plataforma (11, 12 ou 17). Rode em segundo plano e siga para a Fase 2 enquanto isso, mas **só feche a Fase 3 quando as transcrições terminarem**.

### Fase 2: Os 9 prompts (você, sequencial)

Rode os prompts de `references/prompts.md` na ordem, 01 a 09. Cada um se alimenta do anterior. **Ancore as respostas nos dados da Fase 1**: use as frases reais de Reddit/comentários como evidência, citando a fonte. Onde não houver dado, marque como "inferência" para o leitor saber o que é dado e o que é hipótese.

### Fase 3: Matriz, índice e entrega

1. Monte a **matriz de 2 pontas** (ver `references/template-documento.md`): temas dos conteúdos mais virais (TikTok, YouTube e Reels do Instagram) x relatos do público nos comentários.
2. Escreva `00-resumo-executivo.md` e `README.md` (índice) por último, quando tudo estiver pronto.
3. Confira que todos os arquivos da estrutura existem e não estão vazios.

## Saída: SEMPRE em arquivos .md numa pasta

Nunca entregue o resultado só no chat. Cada bloco vira um arquivo `.md` próprio, todos em `pesquisa-persona/<slug>/` no diretório de trabalho atual (`<slug>` = público em kebab-case, ex.: `mulheres-35-50-ansiedade`). Se a pasta já existir, crie `<slug>-2` em vez de sobrescrever.

```
pesquisa-persona/<slug>/
  README.md                      índice com links para todos os arquivos + quadro de cobertura
  00-resumo-executivo.md
  01-persona.md
  02-buyer-persona.md
  03-medos.md
  04-preocupacoes-que-tiram-o-sono.md
  05-crencas-limitantes.md
  06-crencas-cientificas.md
  07-historia-presa-no-ciclo.md
  08-historia-depois-da-virada.md
  09-apelos-emocionais.md
  10-reddit.md
  11-tiktok-top50.md
  12-youtube-top50.md
  13-matriz-viral-x-relatos.md
  14-palavras-chave.md
  15-aplicacao-angulos-e-ganchos.md
  16-instagram-top10-perfis.md
  17-instagram-reels-virais.md
  dados-brutos/                  comentários literais, saídas de coleta, fontes
    transcricoes/                um .txt por conteúdo transcrito (só no modo "mapear e transcrever")
```

Cada arquivo começa com título, público, data da pesquisa e janela (últimos 12 meses). Links entre arquivos em formato relativo. Detalhes de conteúdo em `references/template-documento.md`.

## Regras de honestidade (inegociáveis)

- **Nunca invente** vídeo, view count, link, comentário ou thread. Todo item das listas Top 50 precisa de link e métrica reais coletados.
- Se não conseguir chegar a 50 em uma plataforma, entregue quantos conseguiu e diga o número e o motivo. Lista curta e verdadeira vale mais que lista cheia e inventada.
- View count desatualizado ou aproximado: rotule "(aprox.)" e informe a data da coleta.
- Citação de comentário/relato: copie literal, com plataforma e link. Não parafraseie e apresente como citação.
- Crenças "de cunho científico" (prompt 06): só cite estudo ou consenso que realmente exista, com fonte. Sem fonte, não entra.
- Separe sempre **dado coletado** de **inferência**.
- **Transcrição:** só transcreva o que foi realmente baixado e ouvido. Sem mídia (carrossel, imagem, bloqueio) ou sem fala, escreva "sem mídia" ou "[sem fala]". Nunca complete, resuma ou invente trecho. É transcrição automática e pode ter erro; diga isso no documento.

## Entrega final no chat

Caminho da pasta e lista dos arquivos gerados, as 5 maiores descobertas (3 linhas cada no máximo), o que ficou incompleto e por quê. Não cole o conteúdo dos arquivos no chat.
