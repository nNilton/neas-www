# Site do NEAS

Tema, plugin e cópia do conteúdo do site do **Núcleo Espírita Auta de Souza**:
[www.neas.org.br](https://www.neas.org.br).

O site é um WordPress comum. Voluntários publicam palestras e editam textos pelo painel, sem
precisar deste repositório. O repositório guarda o código do tema e do plugin e uma cópia de
segurança do conteúdo das páginas.

## O que tem aqui

| Pasta / arquivo | O que é |
|---|---|
| `modules/neas-theme/` | Tema do site: visual, cabeçalho, rodapé, menu e modelos de página |
| `modules/neas-site/` | Plugin com as funções do NEAS: palestras, gravações, stories, Pix, mapa e redirecionamentos |
| `content/pages/` | Cópia do conteúdo de cada página do site (um arquivo por página, com o endereço dela) |
| `content/old-pages/` | Conteúdo das páginas do site antigo, antes do lançamento em 23/11/2026 |
| `content/posts-archive.json` | Texto dos 271 posts antigos (2010–2018), apagados na limpeza do lançamento |
| `content/lectures.json` | Palestras cadastradas no formato antigo |
| `docs/` | Levantamentos das páginas e dos posts do site antigo |
| `build.sh` | Gera os arquivos `.zip` do tema e do plugin, em `dist/`, para enviar ao WordPress |
| `CLAUDE.md` | Anotações detalhadas do projeto (estrutura, IDs das páginas, pendências) |

## Páginas do site

| Página | Endereço |
|---|---|
| Início | `/` |
| Nossa história | `/neas/` |
| Auta de Souza | `/auta-de-souza/` |
| Nossa organização | `/nossa-organizacao/` |
| Atividades | `/atividades-do-neas/` |
| Programação das palestras | `/palestras/` |
| Gravações das palestras | `/gravacoes/` |

Endereços do site antigo (como `/administracao/` e `/paletras-publicas/`) levam automaticamente
para as páginas novas.

## Plugin `neas-site`

Tudo que aparece no painel está em português.

### Palestras
- **Cadastro** em Painel → Palestras: tema, data, horário, expositor(a) e, depois da palestra, o
  link da gravação no Instagram.
- **Importar planilha** (Palestras → Importar planilha): envie a planilha da grade anual
  (`.xlsx`, com uma aba por mês, como "Nov26" e "Dez26"), um `.csv` ou linhas copiadas do Excel.
  O site mostra uma prévia para conferir e corrigir antes de cadastrar. Se a palestra do mesmo
  dia e horário já existe, ela é atualizada, não duplicada.
- **Lista no painel:** as próximas palestras ficam no topo. As que já aconteceram vão para o fim,
  esmaecidas.
- **No site:** a próxima palestra aparece na página inicial e a programação completa, separada
  por mês, em `/palestras/`. Depois da data, a palestra sai sozinha das listas.

### Gravações
Uma vez por dia, às 22h30, o site busca os reels do Instagram [@neautadesouza](https://www.instagram.com/neautadesouza/)
e associa cada um à palestra do mesmo dia. As gravações aparecem em `/gravacoes/`, com o vídeo
tocando no próprio site. Em Palestras → Instagram dá para buscar na hora, esconder vídeos que não
são palestras e trocar a chave de acesso.

### Stories automáticos
No cadastro de cada palestra há a caixa **"Story no Instagram"**. A imagem escolhida ali é
publicada nos **stories** do @neautadesouza (nunca no feed) **24 horas antes do fim** da
palestra. Assim ela fica no ar até a palestra terminar.
- A lista de palestras mostra a situação de cada story: agendado, publicado ou erro.
- Se a publicação falhar, o site tenta de novo e, na terceira falha, avisa o administrador por
  e-mail. O botão "Publicar story agora" resolve na hora.
- Imagem em pé (1080 × 1920), JPG ou PNG.

### Outros blocos
Blocos disponíveis no editor: **Doação Pix** (QR code e botão para copiar a chave),
**Mapa (Google Maps)** e **Trilha de navegação** (o "Início › Página" no topo das páginas internas).

## Tema `neas-theme`

Tema de blocos (Editor do site), com as cores, as fontes e o logo do NEAS.
- **Página inicial:** apresentação, horários, próximas palestras, atividades, evangelização,
  doações, nossa história e visite-nos.
- **Menu:** A Casa (Nossa história, Auta de Souza, Nossa organização) · Atividades ·
  Palestras (Programação, Gravações) · Evangelização · Contato · botão "Doe com Pix".
- **Páginas internas:** trilha de navegação e título no topo, sem faixa colorida.
- **Fontes:** Poppins, Nunito Sans e Lora, servidas pelo próprio site.

## Como atualizar o tema ou o plugin no site

1. Faça as mudanças em `modules/`.
2. Aumente a versão:
   - **Tema:** campo `Version` em `modules/neas-theme/style.css`.
   - **Plugin:** campo `Version` e constante `NEAS_SITE_VERSION` em `modules/neas-site/neas-site.php`.
3. Rode `./build.sh`. Ele gera `dist/neas-theme.zip` e `dist/neas-site.zip`.
4. No painel do WordPress, envie o zip:
   - **Tema:** Aparência → Temas → Adicionar novo → Enviar.
   - **Plugin:** Plugins → Adicionar novo → Enviar.
5. Quando o WordPress perguntar, escolha **"Substituir o atual pelo enviado"**.

## Regras para mexer no conteúdo

- **O WordPress é a fonte da verdade dos textos.** As páginas são editadas no painel. Antes de
  mudar uma página por código, baixe a versão atual do site para `content/pages/`, faça um commit
  e só então altere o trecho necessário. Assim nenhuma edição feita no painel se perde.
- **Tudo que visitantes e voluntários veem fica em português**: textos, menus do painel, nomes de
  blocos, endereços e âncoras. O código (nomes de funções, classes e comentários) fica em inglês.
- **Senhas e chaves nunca vão para o repositório.**

## Acesso pela API (para manutenção)

Os scripts de manutenção usam a API REST do WordPress com uma **senha de aplicativo**.
1. Copie `.env.example` para `.env` e preencha. O `.env` está no `.gitignore` e nunca é enviado.
2. Use o endereço `https://www.neas.org.br/?rest_route=/wp/v2/...`.
3. Envie um User-Agent de navegador. Sem ele, o firewall da hospedagem recusa o pedido com erro 406.

```bash
set -a && . ./.env && set +a
curl -A "Mozilla/5.0 (X11; Linux x86_64) NEAS-site-setup" -H "Accept: application/json" \
  -u "$NEAS_WP_USER:$NEAS_WP_APP_PASSWORD" \
  "https://www.neas.org.br/?rest_route=/wp/v2/lectures&per_page=5"
```

## Tarefas agendadas

A busca das gravações e os stories usam o agendador do WordPress (WP-Cron), que só roda quando
alguém visita o site. Para os horários serem exatos, a hospedagem deve chamar o agendador a cada
5 minutos (cPanel → Cron Jobs, `*/5 * * * *`):

```
wget -q -O - "https://www.neas.org.br/wp-cron.php?doing_wp_cron" >/dev/null 2>&1
```

## Requisitos

- WordPress 6.5 ou mais novo.
- PHP 7.4 ou mais novo, com as extensões `zip` (para importar `.xlsx`) e `dom`.
- Conta comercial do Instagram ligada a um portfólio do Meta Business. A chave de acesso precisa
  de `instagram_basic` (gravações) e `instagram_content_publish` (stories).

## Licença

[MIT](LICENSE) © Núcleo Espírita Auta de Souza
