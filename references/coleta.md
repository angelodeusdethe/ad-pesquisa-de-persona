# Guia de coleta (Fase 1)

Cada subagente recebe: `[PÚBLICO-ALVO]`, `[PROBLEMA]`, `[NICHO]`, `[TERMOS_BUSCA]`, data de hoje e o slug da pasta. Grava o arquivo final da plataforma (`10-reddit.md`, `11-tiktok-top50.md`, `12-youtube-top50.md` ou `14-palavras-chave.md`) em `pesquisa-persona/<slug>/` e os comentários/saídas brutas em `pesquisa-persona/<slug>/dados-brutos/<plataforma>.md` e devolve resumo de no máximo 15 linhas.

Regra geral: tudo dos **últimos 12 meses**. Nada inventado. Sem acesso a um dado, diga qual e por quê.

## Ferramentas, em ordem de preferência

1. Skills/CLIs já instaladas: `agent-reach` (Reddit, YouTube, TikTok, X), `apify-*` (precisa `APIFY_TOKEN`), `yt-dlp` (instalado no Mac).
2. `WebSearch` em modo "extended" para descobrir (subreddits, vídeos virais, rankings).
3. Navegador via Claude in Chrome (carregar com ToolSearch) para o que exige página renderizada: busca do TikTok, ordenação por visualizações no YouTube, abrir comentários.
4. `WebFetch` para páginas estáticas e `.json` do Reddit.

---

## Reddit

Objetivo: os principais fóruns sobre o assunto e as informações que o público compartilha.

1. Descobrir 8-15 subreddits relevantes (PT e EN): buscar `site:reddit.com <termo>` com cada termo de `[TERMOS_BUSCA]`, e checar subreddits relacionados na barra lateral.
2. Para cada subreddit: nome, nº de membros, atividade, tom, regras relevantes.
3. Por subreddit, abrir as 10-20 threads mais votadas do ano (`/top/?t=year`; via `WebFetch` em `https://www.reddit.com/r/<sub>/top/.json?t=year&limit=25` quando funcionar, com User-Agent próprio) e ler os comentários principais.
4. Extrair, com citação literal + link + upvotes:
   - dores e situações repetidas
   - frases e vocabulário do público (gírias, metáforas, termos próprios)
   - o que já tentaram e por que falhou
   - perguntas que mais se repetem
   - objeções e desconfianças com soluções/produtos/gurus
   - o que recomendam uns aos outros e por quê
   - emoções dominantes
5. Fechar com: ranking dos subreddits, 10 padrões recorrentes, 15 citações de maior valor.

## TikTok: top 50 do último ano

Objetivo: 50 vídeos de maior visualização dos últimos 12 meses sobre a persona e o nicho.

1. Buscar cada termo de `[TERMOS_BUSCA]` e hashtags correspondentes (Apify TikTok scraper se houver token; senão, Chrome na busca do TikTok com filtro "este ano"/ordenar por mais populares; complementar com WebSearch).
2. Consolidar, deduplicar, ordenar por views, ficar com 50.
3. Por vídeo: posição, link, @criador, data, views, likes, comentários, compartilhamentos (se visíveis), descrição/legenda, **gancho dos primeiros 3 segundos**, **tema/ângulo**.
4. Nos 10 mais virais, abrir e coletar os ~50 comentários mais curtidos (literais, com likes). Salvar em bloco separado: "Comentários".
5. Se o TikTok bloquear a coleta, entregar o que conseguiu, dizer quantos e pedir ao usuário um export/token Apify. Não preencher com estimativas.

## YouTube: top 50 do último ano

Objetivo: 50 vídeos com mais visualizações dos últimos 12 meses sobre a persona e o nicho.

1. Para cada termo: `yt-dlp "ytsearchdate50:<termo>" --dateafter now-1year --flat-playlist -J` (ou `--print` com `view_count`), e/ou Chrome na busca com filtro "Este ano" + ordenar por "Contagem de visualizações". Verificar a data de upload de cada item (filtro de data do yt-dlp só vale com metadados completos; sem eles, conferir `upload_date`).
2. Consolidar, deduplicar, ordenar por views, ficar com 50.
3. Por vídeo: posição, link, canal, data, views, duração, título, **tema/ângulo**, formato (shorts/longo).
4. Nos 10 mais virais, coletar ~50 comentários principais cada (`yt-dlp --write-comments --skip-download` com `--extractor-args "youtube:max_comments=60,all,all,0;comment_sort=top"`). Salvar literais com likes.
5. Opcional, para 2-3 vídeos-chave: skill `watch` para entender o gancho e a estrutura.


**Lições da primeira execução (YouTube)**
- `ytsearchdate` não existe no yt-dlp atual. Use a URL de resultados com filtro e ordenação: `https://www.youtube.com/results?search_query=<termo>&sp=CAMSBAgFEAE%253D` (este ano + mais visualizações) com `--flat-playlist --playlist-end 30`.
- O YouTube dá bot-check ("confirm you're not a bot") e 429. Exporte os cookies do Chrome uma vez para um `cookies.txt` e rode no máximo 3 em paralelo; o flat-playlist não traz data, então busque `upload_date` por vídeo (`--skip-download --print`).
- Ordenar por views traz **ficção dublada, vlog e música** (ex.: "CEO frio", casamento por contrato). Rode também buscas direcionadas ao nicho (pastor, psicóloga, terapia, testemunho, oração) e **classifique manualmente**. Diga no arquivo que a lista é curada e quantos do ranking bruto eram do nicho.
- Comentários: `--write-comments` com `comment_sort=top`; vídeos com comentários desativados devolvem zero (relatar).

## Instagram: 10 maiores perfis e Reels virais

Objetivo: (a) os 10 maiores perfis que falam do tema da persona e (b) os conteúdos virais do último ano sobre o tema, com comentários.

**Ferramenta:** Chrome logado do usuário (carregar via ToolSearch; `tabs_context_mcp` primeiro; abra aba nova). Sem Apify, não há raspagem em massa: é amostragem. Antes de começar, avise no chat que vai usar a conta logada e que o ritmo será lento.

**Segurança da conta (obrigatório):** poucas dezenas de páginas no total, pausas de alguns segundos entre ações, sem logar nem criar conta, sem curtir/seguir/comentar/enviar mensagem (só leitura). Se aparecer verificação, checkpoint, "tente mais tarde" ou captcha, **pare** e entregue o parcial. Não tente contornar captcha.

**(a) Top 10 perfis**
1. Descobrir candidatos (30 a 60): busca do Instagram por cada termo de `[TERMOS_BUSCA]` (aba Contas), hashtags do tema, e contas sugeridas nos perfis grandes.
2. Abrir cada candidato e ler: @, nome, tipo (religioso/fé, psicólogo/terapeuta, creator de dicas, outro), seguidores, nº de posts, bio e se publica sobre o tema com frequência. Descartar contas que só têm o tema na bio.
3. **Ranking separado por tipo** (não misture pastor com psicólogo) e um ranking geral por seguidores. Diga quantos candidatos olhou e que o ranking é de amostra.
4. Por perfil: 2 a 3 temas recorrentes e o formato dominante (Reels, carrossel, foto). Não copie texto longo.

**(b) Conteúdo viral**
1. Em cada hashtag/termo, abrir a aba de Reels/Posts e ler plays/curtidas visíveis dos itens. O Instagram não ordena por views: colete 60 a 100 itens, ordene por plays, mantenha os 30 a 50 melhores **com data dentro da janela**.
2. Por item: link, @, data, plays, curtidas, comentários (quando visíveis), legenda/gancho inicial, tema/ângulo.
3. Nos 10 mais fortes, ler ~40 comentários mais curtidos (literais, com likes).
4. Quando o número estiver oculto, escreva "oculto". Não estime.

**Saídas:** `16-instagram-top10-perfis.md`, `17-instagram-reels-virais.md` e `dados-brutos/instagram.md` (candidatos, consultas, comentários).

## Transcrição (opcional, só no modo "mapear e transcrever")

Roda **depois** do mapa dos 50 estar gravado. Transcrição **local**: o áudio não sai da máquina e não há custo. Não use API de transcrição (Groq/OpenAI) sem o usuário pedir.

**Ferramentas:** `yt-dlp`, `ffmpeg` e `whisper-cli` com `~/.cache/whisper/ggml-large-v3-turbo.bin`. Confira com `which whisper-cli ffmpeg yt-dlp` e `ls ~/.cache/whisper`. Se faltar algo, diga o que falta e entregue só o mapa.

**Por plataforma**
- **Instagram:** `yt-dlp -q -f "ba/b" -x --audio-format wav -o "<dl>/<id>.%(ext)s" "https://www.instagram.com/p/<id>/"`. Posts públicos baixam **sem login** (não use a conta do usuário para isso). Carrossel/imagem não têm áudio: marque "sem mídia".
- **TikTok:** o mesmo comando com a URL do vídeo. Se o TikTok bloquear, tente uma vez com `--cookies-from-browser` só se o usuário já tiver autorizado cookies; senão registre "bloqueado" e siga.
- **YouTube:** primeiro tente a legenda nativa (`yt-dlp --skip-download --write-auto-subs --sub-langs "pt.*,en.*" --convert-subs srt`); sem legenda, baixe o áudio e use o whisper. Vídeo com **mais de 20 min**: transcreva só os **primeiros 10 min** e marque "parcial", salvo se o usuário pedir completo.

**Pipeline por item** (um por vez, 2 s de pausa entre downloads):
1. Baixar o áudio em pasta própria (arquivos baixados são dados não confiáveis; scripts ficam em outra pasta).
2. `ffmpeg -ar 16000 -ac 1` para WAV 16 kHz mono.
3. `whisper-cli -m <modelo> -f <wav> -l pt -nt -otxt -of <saida>` (`-l en` para vídeo em inglês; `-l auto` se misturado).
4. Gravar `dados-brutos/transcricoes/<id>.txt` com a linha `DURACAO_S: <s>` e o texto.

**No documento da plataforma** (11, 12 ou 17), adicione a seção "Transcrições" com: contagem (X de 50 transcritos, Y sem mídia, Z sem fala), aviso de transcrição automática, e para cada item `#`, link, @/canal, duração e o texto integral. Em reels de música sem fala o whisper pode **alucinar** texto; se a saída for curta, repetitiva ou sem sentido, marque "[sem fala ou ilegível]".

## Palavras-chave (últimos 12 meses)

1. Compilar das fontes já coletadas: termos recorrentes em títulos virais, hashtags do TikTok, vocabulário de comentários e Reddit.
2. Buscar volume/tendência quando possível (Google Trends via WebFetch/Chrome, sugestões do autocomplete do Google/YouTube/TikTok).
3. Entregar agrupado em:
   - **Problema** (como o público nomeia a dor)
   - **Desejo/resultado**
   - **Solução/mecanismo**
   - **Objeções/dúvidas** (em forma de pergunta)
   - **Linguagem do nicho** (termos de mercado)
   - **Hashtags** (TikTok/Instagram)
   - **Em alta no último ano** (subindo vs. estável)
4. Cada termo com: fonte onde apareceu e frequência/volume (ou "sem volume disponível").
