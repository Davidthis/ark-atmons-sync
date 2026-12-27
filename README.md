# Ark ATMons — pack sincronizado

Base: **All the Mons 2.2.1** (Minecraft 1.21.1, NeoForge 21.1.268), com os shaders extras do Ark.
Este repositório guarda só a **lista** dos mods (metadados packwiz). Os arquivos dos mods
são baixados direto do CurseForge na máquina de cada jogador — nenhum jar é redistribuído aqui.

As pastas grandes do pack original (`config/`, `kubejs/`, `local/`) vão dentro do zip
pronto que o Ark manda pros amigos, porque são pesadas demais pro GitHub. Mudança de
config futura pode entrar aqui no repositório (ex.: `config/arquivo.toml`) que o
packwiz-installer sobrescreve na máquina de todo mundo na próxima abertura do jogo.

## Amigos: como instalar (uma vez só)

1. Extraia o zip que o Ark te mandou.
2. Abra o **Prism Launcher** dentro da pasta extraída.
3. Entre com sua conta Microsoft (a que tem o Minecraft).
4. Dê dois cliques no pack **Ark ATMons** e espere baixar tudo (é grande, demora na primeira vez).

Pronto. Toda vez que abrir o jogo, ele confere e baixa sozinho qualquer mod novo ou
atualizado. Não precisa mexer em pasta nenhuma.

## Moriaty: como adicionar ou remover um mod depois

Na pasta `~/workspace/minecraft-pack-sync/pack/` (binário em `../work/packwiz-bin/packwiz`):

```bash
# adicionar do CurseForge (slug, URL ou --addon-id/--file-id)
packwiz curseforge add <slug-ou-url> -y
# adicionar do Modrinth
packwiz modrinth add <slug-ou-url> -y
# remover
packwiz remove <nome>
# conferir a lista
packwiz list
```

Depois de qualquer mudança: `packwiz refresh`, subir a `version` no `pack.toml` e
publicar os arquivos alterados neste repositório (branch `main`). Em até ~5 minutos o
link cru atualiza e todo mundo recebe na próxima abertura do jogo.

Atenção:

- Mod só de cliente (visual/HUD/fog): confira `side = "client"` no `.pw.toml` dele.
- Mod de gameplay precisa entrar também no servidor, senão ninguém conecta.
- Shader/resourcepack: use `--meta-folder shaderpacks` ou `--meta-folder resourcepacks`.
- Nunca commitar jar, save, log, `options.txt` ou dado pessoal aqui.

## Servidor (EnxadaHost) — próxima etapa, ainda não ativado

O cliente já atualiza sozinho no Prism ao abrir o jogo. O servidor **não** atualiza
sozinho por enquanto, e ninguém deve tentar sem combinar antes.

Os mods estão marcados por lado (`side`) nos arquivos `.pw.toml`, usando os dados do
Modrinth quando disponíveis (259 de 395 mods conferidos; o resto ficou `both`, que é o
comportamento do pack original):

- `client`: só no PC dos jogadores (visual, HUD, shaders, resourcepacks).
- `server`: só no servidor (geração de mundo, IA, drops).
- `both`: nos dois lados.

Fluxo futuro, quando o Ark liberar acesso seguro (SFTP) da EnxadaHost:

1. Moriaty faz backup da pasta `mods/` e das configs do servidor.
2. Com o servidor parado, num horário combinado, sincroniza só os mods `both`/`server`
   e as configs necessárias (o packwiz-installer tem modo servidor: `-s server`, que
   pula os mods `client` automaticamente).
3. Sobe o servidor, confere o log de abertura e só então avisa a galera.
4. Se der erro, restaura o backup e volta como estava.

Mod de gameplay novo só entra na lista depois que o servidor estiver sincronizado,
senão os clientes atualizam e não conseguem conectar.
