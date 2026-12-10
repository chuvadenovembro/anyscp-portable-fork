# Changelog

Todas as mudanças relevantes de código/comportamento entram aqui, da mais
recente para a mais antiga, com bump de versão (SemVer: MAIOR.MINOR.PATCH).

> **Nota.** Este changelog nasceu no projeto de trabalho do fork. As referências
> `BRIEF_xx`, `PARTE_xx`, `PROMPT_xx` e `PROGRESSO` são do processo interno de
> desenvolvimento e não fazem parte deste repositório; os caminhos de scripts
> citados nas entradas antigas são os da época (raiz do projeto de trabalho) —
> hoje os scripts vivem em `scripts/`.

## [0.14.0] — Extract here (descompactar) + build Linux ARM64 + README do fork
- Feature: **"Extract here" (descompactar)** no menu de contexto — o inverso do Compress. Arquivos `.zip`, `.tar.gz` e `.tgz` selecionados extraem na própria pasta, no painel local (`local_extract`, crates tar/zip) e no remoto SFTP (`sftp_extract`, via exec na sessão SSH). Recusa sobrescrever qualquer arquivo existente (pré-checagem por listagem no remoto; validação completa antes de escrever no local) e rejeita entradas com `../`, caminhos absolutos e symlinks que escapam do destino. Symlinks dentro do destino são recriados como links.
- Build: **compilação cruzada para Linux ARM64** (`aarch64-unknown-linux-gnu`, glibc ≥ 2.31): `scripts/build-arm64.sh` (novo) + suporte ao alvo no `crossbuild.sh` (sysroot Debian arm64). O pacote sai como `anyscp-<versão>-portable-linux-aarch64`.
- Docs: `README.md` reescrito como o README do fork — objetivo WinSCP, Commander, Duplicate, Compress/Extract, Bookmarks, modo portátil, downloads (Windows 10, Linux x86-64 e ARM64) e instruções de build pelos scripts em `scripts/`.
- Versão **0.14.0** consistente em `package.json`/`tauri.conf.json`/`Cargo.toml`/`Cargo.lock` (os manifestos estavam defasados em relação ao changelog e aos pacotes 0.13.0).

## [0.13.0] — Bookmarks de pastas (estilo WinSCP) + a "chave que some" corrigida (BRIEF_14/15)
- Feature: **bookmarks de pastas** no explorer, como no WinSCP (BRIEF_14). Uma
  estrela no fim da barra de endereço de CADA painel (local e remoto) abre um
  menu com os atalhos salvos (nome; caminho no tooltip), **"Bookmark current
  folder"** (imediato — nome = último segmento da pasta, com toast) e
  **"Manage bookmarks…"** (renomear inline, subir/descer, excluir). A estrela
  fica preenchida quando a pasta corrente já está nos bookmarks (e o item de
  adicionar passa a "This folder is bookmarked").
  - **Por host e por painel**: cada host salvo guarda seus atalhos remotos E
    locais (mesmo critério da memória de pastas do BRIEF_09). Sessão sem host
    salvo (picker/quick connect) não tem estrela. **S3**: o bucket faz o papel
    de host (`s3-bucket:<nome>`; a raiz do bucket vira "Bucket root").
  - Persistência: migration **17** (`folder_bookmarks`, `UNIQUE(scope, side,
    path)`) + comandos `list/add/rename/delete/reorder_bookmarks`. Adicionar a
    mesma pasta de novo é idempotente (mantém nome e posição). Excluir host
    (ou grupo com hosts) apaga seus bookmarks; duplicar host copia; factory
    reset limpa; backup/restore incluem (`COPYABLE_TABLES`).
  - Frontend: `types/bookmarks.ts`, `lib/bookmark-scope.ts`,
    `stores/bookmarks-store.ts` (cache por (scope, painel); toda mutação vai
    ao backend antes de alterar o cache), `hooks/use-bookmarks.ts` (falha de
    carga = toast 1× por lista, nunca "lista vazia" muda),
    `components/explorer/BookmarkMenu.tsx` + `BookmarkManageDialog.tsx`;
    `ExplorerToolbar` ganhou a prop `afterPath` (renderiza a estrela sem
    conhecê-la) e o `ContextMenu` passou a aceitar `title` nos itens e
    `ignoreRef` (a estrela alterna o menu). Pasta que deixou de existir: o
    atalho continua e, ao abrir, aparece o erro padrão de listagem.
- Fix: **"o app parece perder a chave de acesso configurada"** — três causas
  reais, todas corrigidas (BRIEF_15):
  1. **Editar host mostrava "Select a key..."** para todo host com chave em
     `~/.ssh` ou `data-portable/keys` (desde o BRIEF_03): o host é salvo com
     token portável (`anyscp-ssh://…`/`anyscp-keys://…`) e o seletor lista
     caminhos absolutos — o token não casava com opção nenhuma. Agora
     `HostEditModal` mapeia o token de volta para a chave listada (inclusive
     na outra pasta gerenciada, como o resolver do backend); chave fora das
     pastas listadas aparece como "Custom · nome" (host COM chave nunca mais
     mostra o campo vazio); token cuja chave não está nesta máquina mostra o
     placeholder + o caminho esperado (`~/.ssh/<nome>`). Salvar sem mexer
     continua enviando o token intacto.
  2. **Túneis/port-forwarding ignoravam o token**: `pf_start_tunnel` montava a
     autenticação com o `key_path` cru ⇒ `anyscp-ssh://…` virava "caminho de
     arquivo" e o túnel não abria para host com chave tokenizada (regressão
     do BRIEF_03). Agora usa `build_direct_host_config`, o mesmo builder dos
     connects de terminal/SFTP (creds do vault + chave resolvida). Efeito
     registrado: o keepalive salvo do host passa a valer também no túnel.
  3. **A resolução da chave tenta as duas pastas gerenciadas**: um token
     `anyscp-ssh://x` também procura em `<data_dir>/keys/x` (e o inverso para
     `anyscp-keys://`) — cobre o dado portátil levado para outra máquina onde
     a chave foi colocada na outra pasta; o erro continua listando todos os
     candidatos.
- Fix/Feature: **credenciais que sobrevivem ao reboot (vault em arquivo)**. No
  Linux o keychain do app é o keyutils do kernel (`keyring` crate, backend
  `linux-native`): memória do kernel, zerada a cada reboot e com keyring
  persistente expirando em poucos dias — senhas, passphrases de chave e
  chaves S3 somem de verdade (a própria crate declara
  `CredentialPersistence::UntilReboot`). Onde o keychain do SO não é
  persistente, o vault passa a manter a cópia autoritativa em
  `<data_dir>/vault.dat`: AES-256-GCM sobre o JSON de credenciais (header
  `"ASCPVAULT\x01" | nonce` como AAD, nonce novo por escrita), chave aleatória
  de 256 bits em `<data_dir>/vault.key` (0600), escrita atômica (temp + fsync
  + rename) e lock de processo. O keychain vira só fonte de migração:
  credencial que ainda está nele é adotada na primeira busca. Windows/macOS
  ficam como estavam (keychain persistente, nada em disco). Fail-fast:
  `vault.dat` sem `vault.key` ⇒ erro explícito e acionável (nunca uma chave
  nova por cima); vault corrompido ⇒ leitura E escrita falham; factory reset
  apaga ambos. Novo `VaultError::Store` (kind `"store"`).
  - **Adoção proativa no boot**: uma tarefa de setup lista hosts e conexões
    S3 e copia para o arquivo tudo que ainda está só no keychain volátil
    (salvo por versão anterior) — adotar só "na primeira busca" perderia as
    credenciais que o usuário não usasse antes do reboot seguinte. O que já
    está em disco nunca é sobrescrito por uma cópia mais antiga.
  - **Modelo de segurança (registro honesto)**: a chave fica ao lado do vault —
    quem lê a pasta de dados usa as credenciais (a mesma confiança exigida
    pelas chaves privadas em `keys/`). O que se garante é nenhum segredo em
    claro no disco. Em modo portátil as credenciais passam a viajar com a
    pasta (antes não viajavam) — ver README §"Uso portátil".
- Testes: +11 Rust (`db::tests`: escopo/painel, idempotência, rename/reorder/
  delete, validação, cascata em excluir host/grupo, cópia ao duplicar, factory
  reset, snapshot, migration 16→17) · +18 Rust (`vault`: `file_store`, seleção
  de armazenamento e adoção no boot) · +4 Rust (resolução de token nas duas
  pastas ×3, config direto do túnel) · +40 vitest (escopos 5, store 5, menu
  12, diálogo 8 e a ligação em `ExplorerView`/`LocalBrowser` 10) · +7 vitest
  (seletor de chave do host em edição) · +2 vitest (rename remoto).
- Fix: **`build.sh` não depende mais dos bundlers** — o pacote portátil
  precisa apenas do binário, mas o script rodava `pnpm tauri build` com os
  instaladores (deb/rpm/AppImage) e falhava em vermelho no fim do build
  quando as ferramentas externas do AppImage (linuxdeploy/appimagetool)
  faltam — foi o que aconteceu neste host musl, após 27 min de compilação.
  Agora usa `pnpm tauri build --no-bundle`; para gerar os instaladores, rode
  `pnpm tauri build` manualmente (README §"Build & versão portátil", que
  também registra que o pacote é da arquitetura do host).
- Build: **compilação cruzada** para Linux x86-64 a partir de um host ARM
  (pedido do usuário; BRIEF_16): `./build.sh --target x86_64-unknown-linux-gnu`
  gera `portatil/anyscp-0.13.0-portable-linux-x86_64`. Novo `crossbuild.sh`
  na raiz (Zig via cargo-zigbuild com linha de base glibc 2.31, std do alvo
  pelo rustup, sysroot Debian `bookworm` amd64 montado por download+extração
  de `.deb` — sem emulação — e um shim `cargo` que roteia o `tauri build`
  por `cargo zigbuild`). `build.sh` ganhou `--target`/`--help` e valida seus
  argumentos; o build nativo continua igual.
- Build: **`build-x86_64.sh`** (novo, na raiz) — gera o pacote portátil para
  Linux x86-64 sem nenhum argumento: num host x86-64 chama o build nativo,
  em outra arquitetura o build cruzado, e ao final mostra em verde o caminho
  do binário, a arquitetura (conferida com `readelf`) e como executar. Para
  isso o `build.sh` passou a devolver o diretório do pacote montado por
  `ANYSCP_BUILD_RESULT_FILE` (arquivo a escrever, quando a variável está
  definida), sem duplicar a regra de nome do pacote.
- Build: **`build-x86_64.sh` se basta e faz manutenção** (pedido do usuário).
  Recria o que estiver faltando para compilar — pacotes do sistema via `apk`
  (`zig`, `dpkg`, `pkgconf`, `build-base`; em hosts musl também a OpenSSL
  estática), rustup pelo instalador oficial, `cargo-zigbuild`, std do alvo,
  sysroot Debian e `node_modules` — e, com o app conferido, remove o que só
  serviu àquele build (`anyscp/src-tauri/target`, ≈2,3 GB, e `anyscp/dist`),
  mostrando o tamanho final da pasta de trabalho (de 29,2 GB para ≈1,1 GB
  neste host). `ANYSCP_KEEP_BUILD_CACHE=1` mantém o `target/` para builds
  incrementais. O `build.sh` ganhou a mesma recriação para `node`/`pnpm`
  (o fallback antigo chamava `corepack enable` sem proteger — no Node 26 do
  apk ele não existe e o script morria ali) e para o rustup, e passa a
  preferir a toolchain do rustup quando ela existe.
- Fix (build): **toolchain fixada em `RUSTUP_TOOLCHAIN`** (`crossbuild.sh` e
  `build.sh`). Os proxies do rustup obedecem ao `rust-toolchain.toml` do
  diretório de trabalho, e o cargo compila cada dependência de dentro da
  pasta dela — e este projeto usa crates publicados com esse arquivo dentro:
  `anyhow`, `thiserror`, `quote` e `proc-macro2` pedem
  `components = ["rust-src"]`; `ff` e `group` pedem o canal 1.56.0. Num host
  recém-criado, quatro `rustc` em paralelo tentavam instalar o `rust-src` ao
  mesmo tempo e colidiam: o `cargo install cargo-zigbuild` caía sem explicação
  (reproduzido no teste do zero). Provado em laboratório que, sem a fixação,
  o proxy chega a baixar um Rust 1.56 para compilar um crate. Antes isso não
  aparecia porque os builds compilavam com o `rustc` do apk, que não é proxy.
- Build: sysroot do cross build de 1,2 GB para ≈770 MB — depois de extraídos,
  os `.deb`, `usr/share/{doc,man,locale,info}` e as bibliotecas estáticas
  (`*.a`) são descartados: o sysroot só serve para compilar e ligar.
- Build: `set -E` nos três scripts — a mensagem vermelha de erro passa a
  sair também em falhas dentro de funções e subshells (antes o script saía
  calado, com exit 1 e sem dizer onde).
- Build: **compilação cruzada para Windows x86-64** a partir de qualquer host
  Linux (inclusive ARM): `./scripts/build-windows.sh` gera
  `portatil/anyscp-0.13.0-portable-windows-x86_64/` (`anyscp.exe` +
  `portable.flag`) e o `.zip` correspondente. Toolchain: `cargo-xwin`
  (clang-cl + lld-link) com o CRT do MSVC e o SDK do Windows, que a ferramenta
  baixa; LLVM, cmake, ninja e nasm vêm dos pacotes do sistema. O **runtime C
  vai embutido** (`+crt-static`): o executável não depende de
  `VCRUNTIME140.dll` nem do redistributable do Visual C++ — roda numa
  instalação limpa de Windows 10 (só precisa do WebView2). O script confere
  estaticamente a entrega: PE32+ x86-64, subsistema de janela e DLLs
  importadas. Detalhe que custou três builds: pela interface do Tauri o cargo
  constrói a biblioteca também nos tipos mobile (`cdylib`/`staticlib`), e essa
  DLL não liga sob o cargo-xwin com runtime estático: o cargo-xwin passa
  `-nodefaultlib:ucrt -defaultlib:libucrt` e, nos builds via interface, o
  `tauri-build` emite (sob `STATIC_VCRUNTIME=true`) o bloco oposto
  `/NODEFAULTLIB:libucrt.lib /DEFAULTLIB:ucrt.lib` — as duas listas se
  cancelam e o UCRT inteiro fica de fora. Chamando o cargo-xwin direto com
  `--bin`, só o executável é construído e o bloco não aparece.
- Build: os scripts passam a viver em **`scripts/`** dentro do repositório
  (`build.sh`, `build-x86_64.sh`, `build-windows.sh`, `crossbuild.sh` e a
  manutenção compartilhada `common.sh`) e a escrever em `portatil/` e
  `.crossbuild/` na raiz do repositório (ignorados pelo git). Os atalhos
  continuam sem argumentos, recriando o que faltar e limpando ao terminar.
- Build: os binários **não embutem mais os caminhos Rust da máquina de
  compilação**: `--remap-path-prefix` remapeia as fontes do app e do registro
  do cargo (antes, `file!()` deixava `/root/...` nas mensagens de pânico).
  Restam ~64 caminhos de fontes **C** de dependências (aws-lc), que o
  compilador C embute e a flag do rustc não alcança — revelam só
  `/root/.cargo/...`, nada que identifique o usuário.
- CI: o workflow de release do fork fica só com Linux e Windows, sem assinatura
  de updater (removido do app na 0.8.0) e sem certificados da Apple; as notas
  de release deixam de mandar o usuário atualizar por dentro do app.
- Versão 0.13.0 em `package.json`/`tauri.conf.json`/`Cargo.toml` + `Cargo.lock`.

## [0.12.0] — Renomear com "clique lento" (BRIEF_13)
- Feature: em qualquer painel do explorer, um clique simples na entrada que
  **já é a seleção única**, pelo menos 500 ms depois de ela ter sido
  selecionada, abre o rename inline existente (o do menu "Rename"/F2 —
  Esc cancela, Enter/blur gravam só se o nome mudou). É o gesto do
  WinSCP/Explorer, com as guardas da avaliação pedida:
  - **Duplo-clique nunca é sequestrado**: o segundo clique de um duplo-clique
    chega bem antes dos 500 ms e a janela é rearmedada a cada clique simples
    (inclusive no clique que abre o rename) — sem isso, a entrada ficaria
    "preso" e nunca mais abriria por duplo-clique.
  - **Rearme em qualquer mudança de seleção** (Ctrl/Shift-clique, setas do
    teclado, seleção limpa): uma linha que acabou de virar seleção não está a
    um clique lento de um rename que ela não "ganhou".
  - **Navegação desarma** (`selectedAtRef = 0` = "desarmado"): a seleção NÃO é
    limpa ao trocar de pasta (comportamento upstream), então, ao voltar a uma
    pasta, o primeiro clique na linha ainda destacada só seleciona. (Correção
    em relação à PARTE_13, que previa só zerar o timestamp: com o
    `Date.now() - selectedAt >= 500` da decisão 1, zerar tornaria a condição
    sempre verdadeira — o oposto do pretendido. Por isso o `0` é tratado
    explicitamente como "desarmado".)
  - **Fechar o rename rearma a janela** (`onDone` do `RenameRow`): o clique de
    blur que confirma não reabre o rename em seguida.
  - Multi-seleção, providers sem rename (S3) e a flag desligada nunca disparam.
  - Configurável em Settings → Explorer → **Slow-Click Rename** (default
    ligado; chave `explorer_slow_click_rename`, opt-out).
- Testes: +12 vitest em `ExplorerFileTable.slowclick.test.tsx` (clique lento
  abre, rápido não, duplo-clique navega, Ctrl/Shift, colapso de
  multi-seleção, flag off, S3, teclado, navegação desarma, Enter grava, Esc
  cancela e rearma).
- Versão 0.12.0 nos 3 arquivos (executada na mesma sessão do 0.11.0 e do
  0.13.0; a versão final entregada é a 0.13.0).

## [0.11.0] — Compress no painel LOCAL (BRIEF_12)
- Feature: o submenu **"Compress ▸ tar.gz | zip"** do menu de contexto passa a
  existir também no painel LOCAL, compactando no próprio disco da máquina —
  as funcionalidades do botão direito do painel remoto agora valem para os
  dois lados (PROMPT_04/05). A seleção (arquivo, pasta ou múltiplos) vira
  `<nome>.<fmt>` (ou `archive.<fmt>`) na pasta corrente; a listagem é
  recarregada e o arquivo criado aparece nela.
  - **Crates Rust puras** (nada de shell-out a `tar`/`zip` do SO — o `zip`
    CLI não existe por padrão no Windows nem em várias distros): `tar 0.4.46`
    + `flate2` (já existente, mesmo backend puro-Rust `miniz_oxide`) para
    `.tar.gz`; `zip 9.0.0` com a feature mínima **`deflate-flate2`** (reusa o
    mesmo flate2; desvio registrado da PARTE_12, que previa a feature
    `deflate` — no zip 9.x ela puxa zopfli + zlib-rs).
  - Backend `localfs::local_compress(paths, format, output_path)` (async +
    `spawn_blocking`, `telemetry::capture`) sobre `compress_local`:
    validações na ordem — formato ∈ {"tar.gz","zip"}, seleção não-vazia,
    entradas existentes (`symlink_metadata`), nenhuma entrada duas vezes (por
    caminho canônico), dois itens sem o mesmo nome, saída FORA da seleção, e
    **saída inexistente** (criada com `create_new`: nunca sobrescreve, nem por
    corrida).
  - Garantias dos dois formatos: nomes sempre RELATIVOS (topo = nome do item
    + sub-caminho, como `tar czf`); **symlink é o link** (alvo como caminho,
    nunca os bytes do alvo; diretório via symlink não é percorrido);
    permissões Unix e mtime viajam (tar guarda setuid/setgid/sticky; zip os 9
    bits de permissão); FIFO/socket/device são recusados com erro claro (abrir
    um FIFO travaria); arquivo que cresce durante a escrita é limitado ao
    tamanho enumerado; GNU longlink para alvos > 100 bytes; nomes não-UTF-8:
    tar preserva os bytes, zip recusa explicitamente (o formato exigiria
    perda).
  - **Uma falha não deixa lixo**: o arquivo parcial é removido (senão ele
    bloquearia a nova tentativa com "já existe" e poderia ser confundido com
    um arquivo válido). Pós-escrita verifica existência e tamanho > 0.
  - O mtime gravado no `.zip` é **hora local** (o padrão do formato; achado do
    QA: com UTC o `unzip` mostrava 3 h de diferença) — conversão via
    `chrono::Local` (`chrono` já estava na árvore via russh; declarado com a
    feature mínima `clock`).
  - Frontend: `LOCAL_CAPABILITIES.canCompress: true`, `compressTools` estático
    `{ tarGz: true, zip: true }` (nada a sondar), `handleCompress` no
    `LocalBrowser` (toast "Compressing…" só após 400 ms, sucesso ⇒ toast +
    reload, erro ⇒ toast com a mensagem do backend, guarda contra
    re-disparo). Docs de `CompressFormat`/`ArchiveTools`/`canCompress`/
    `onCompress` atualizadas para os dois painéis.
- Testes: +13 Rust (`localfs::tests::compress_*`: conteúdo reaberto com as
  próprias crates — nomes, modos, symlink, mtime; formato inválido; seleção
  vazia; entrada inexistente; duplicata; mesmo nome; overwrite; saída dentro
  da seleção; falha remove o parcial; nome não-UTF-8; `zip_datetime` em hora
  local e fora da faixa DOS) · +8 vitest (`LocalBrowser.compress.test.tsx`).
- Versão 0.11.0 nos 3 arquivos + `Cargo.lock`.

## [0.10.0] — Editar arquivo do painel LOCAL (BRIEF_11)
- Feature: duplo-clique, Enter e menu de contexto ("Edit in \<default\>" /
  "Open With ▸") em arquivo do painel LOCAL abrem o editor externo
  configurado — paridade de edição com os painéis remotos, SEM o fluxo
  temp/watcher: o editor atua direto no arquivo local (salvar no editor É a
  mudança no disco). Backend: comando `local_edit_external(path, editor?)`
  em `anyscp/src-tauri/src/localfs.rs` (valida o path primeiro via
  `symlink_metadata` ⇒ `"<path>: …"` / `"not a file"`; resolve o editor
  explícito → `editors::resolve_default()` → erro citando
  Settings → Editors; lança com `editors::launch`), registrado no `lib.rs`
  junto da família `local_*`.
- Fallback do duplo-clique local: sem editor configurado ou arquivo
  não-texto (`isEditableInEditor` falso) abre o **app padrão do SO** via
  `openPath` do `tauri-plugin-opener` (winSCP-like). Frontend: handler
  `handleEditInEditor`/`handleOpenLocal` no `LocalBrowser` + prop opcional
  `onOpenLocal` no `ExplorerFileTable` usada no lugar de `onDownload` no
  else do `handleDoubleClick` (painéis remotos inalterados — regressão
  coberta em teste). Falhas (backend/opener) viram `toast.error`; o painel
  segue utilizável. Sem wrapper de progresso (spawn local é imediato).
- Permissão do opener: `opener:allow-open-path` **com scope**
  `allow: [{ "path": "**" }]` em `src-tauri/capabilities/default.json` — a
  permissão bare habilita o comando, mas o scope vazio nega em runtime com
  "Not allowed to open path" (descoberto no QA; o app é gerenciador de
  arquivos, abrir qualquer caminho local é a feature).
- Provider local: `canEditInEditor: true` (itens de menu acendem sozinhos;
  asserção adicionada ao `local-provider.test.ts`).
- Testes: +4 Rust (`local_edit_external`: happy path com `/bin/true`,
  path inexistente, diretório ⇒ "not a file", `editor=None` sem default
  detectado ⇒ "No editor…" com guard sobre `resolve_default()`); +9 vitest
  (`LocalBrowser.edit.test.tsx` — dblclick .txt → `local_edit_external`
  com o default; .png/editors vazios → `openPath`; erros → toast com
  painel vivo; menu com "Edit in \<name\>"/"Open With"/"Duplicate" e clique
  no item; `ExplorerFileTable.doubleclick.test.tsx` — `onOpenLocal` assume
  o fallback e `onDownload` preservado sem a prop).
- QA runtime (app `--debug --no-bundle` sob Xvfb+openbox, sshd local na
  2223, HOME descartável, xdotool+OCR): menu de contexto local mostrou
  "Edit in FakeA", "Open With ▸" e "Duplicate"; **Duplicate funcional**
  (verificação do item 1 do PROMPT_04 — `notes - Copy.txt` criado +
  refresh); dblclick E Enter em `.txt` lançaram o editor fake com `{path}`
  substituído (marca com o path); dblclick `.png` e `.txt`-sem-editores
  foram ao handler padrão do SO (xdg-mime → script-marca); editor com
  `exec_path` inexistente ⇒ toast com a mensagem do backend e painel vivo.
- Versão 0.10.0 em `package.json`/`tauri.conf.json`/`Cargo.toml` +
  `Cargo.lock` regenerado.

## [0.9.0] — Memória de pastas por host (BRIEF_09) + build portátil (BRIEF_10)
- Feature BRIEF_09 (estilo WinSCP): ao reabrir o explorer de um host SSH,
  o anySCP restaura a **última pasta remota** e a **última pasta local**
  visitadas naquele host — persistidas no SQLite por `host_id`, sobrevivem
  a restarts do app. Critérios do comportamento:
  - Prioridade da pasta remota na 1ª abertura: **lembrada →
    `start_directory` → home do servidor → `/`**. A lembrada é absoluta
    (sem expansão de `~`) e, se não existir mais no servidor, cai
    silenciosamente na cadeia (o `tryList` existente).
  - O painel LOCAL é global (layout Commander); ao trocar de aba de
    explorer, ele passa a seguir o host da aba ativa: pasta lembrada daquele
    host (cache runtime) ou, sem memória, o home local — nunca a pasta do
    host anterior.
  - Escopo: hosts SSH (SFTP e SCP compartilham a mesma memória). **S3 não
    entra**: em aba S3 o painel local apenas mantém o estado corrente e nada
    é gravado. Sessões sem host salvo (picker) ficam sem memória. Múltiplas
    abas do mesmo host compartilham a memória ("última vence").
- Persistência (backend): migration **16** adiciona `last_remote_path` e
  `last_local_path` (TEXT, nullable) em `saved_hosts`; `list_hosts`/
  `get_host` passam a lê-las (índices 23/24); novo comando
  `record_host_paths(hostId, remotePath?, localPath?)` faz o UPDATE único
  com `COALESCE` por lado — `None` = "não mudou" (um lado nunca apaga o
  outro; host inexistente ⇒ `NotFound`). O `upsert_host` **não** lista as
  colunas: re-salvar o host pelo HostEditModal (ou importar config) jamais
  zera a memória — garantia provada em teste
  (`upsert_preserves_recorded_paths`).
- Frontend: `SftpSession` ganha `hostId`/`resumeRemotePath`/
  `resumeLocalPath`; `openSession` recebe um 7º param opcional `opts`
  (assinatura posicional intacta — callers/testes existentes não mudam);
  `swapSession` já preserva via `...old` (sudo-toggle mantém a memória).
  Dashboard e History passam a memória ao abrir a sessão. Novo
  `src/lib/host-path-memory.ts` — **única porta de gravação**: debounce de
  ~800 ms, dedup contra o último valor gravado, merge das pendências
  (navegação rápida ⇒ 1 write com a pasta final), flush no unmount e patch
  in-memory do hosts-store (`applyHostPaths`) sem reload. Falha de
  persistência NÃO trava navegação: toast de erro discreto, 1× por sessão
  de erro (reset no próximo sucesso). `local-explorer-store` ganha
  `hostLocalMemory` (cache runtime por host, restauração de troca de aba
  sem depender do hosts-store). A gravação local usa o **id do host da aba
  ativa** derivado do tab store (não do `activeSftpSessionId`, que fica
  stale em aba S3) — é o que impede uma aba S3 de poluir a memória do
  último host SSH.
- Sem toggle nas Settings (não pedido); sem memória de
  ordenação/filtros/terminal; path LOCAL não é portátil entre SOs (é por
  máquina, como no WinSCP).
- Testes: Rust +4 (migration 15→16 preserva dados; `record_host_paths`
  atualiza só o lado recebido; upsert preserva as colunas; `NotFound`);
  vitest +29 (`sftp-store` opts/swap, `host-path-memory` debounce/dedup/
  None/falha, `hosts-store.applyHostPaths`, `ExplorerView.resume` cadeia+
  gravação, `LocalBrowser.host-memory` restauração/troca de aba/S3/gravação).
  Bateria: 300 FE / 286 Rust / build / check verdes. QA real com sshd local
  na 2223 + app sob Xvfb (detalhes no PROGRESSO §2026-11-13).
- Build portátil (BRIEF_10): novo **`build.sh`** na raiz do projeto (ao lado
  do README) — build release completo (`pnpm install --frozen-lockfile` +
  `pnpm tauri build`, com `node`/`pnpm`/`cargo` pré-checados com mensagens
  acionáveis; `pnpm` ausente ⇒ tenta `corepack enable`, `cargo` ausente ⇒
  source `$HOME/.cargo/env`) e montagem idempotente do pacote portátil
  Linux `portatil/anyscp-<versão>-portable-linux/` (binário `anyscp`
  executável + marcador vazio `portable.flag` — o formato §"Uso portátil").
  Versão extraída do `tauri.conf.json` (sem hardcode); sucesso termina em
  texto verde com os caminhos absolutos do pacote e do executável; qualquer
  falha imprime em vermelho o passo que quebrou (`trap` ERR +
  `set -euo pipefail`) e sai com exit 1. `portatil/` é artefato regenerável
  (o script só recria o diretório da versão corrente — não versionar seu
  conteúdo). README ganhou a seção "Build & versão portátil".
- Bump 0.9.0 executado no BRIEF_10 (build final do ciclo): 0.9.0 em
  `package.json`/`tauri.conf.json`/`Cargo.toml` + lockfiles regenerados
  (`pnpm install`; `Cargo.lock` via `cargo check`).

## [0.8.0] — Remoção do auto-update (BRIEF_08)
- O mecanismo de auto-atualização foi **removido por completo** (Rust, conf,
  JS, stores/UI): o updater apontava para as releases do upstream
  (`github.com/macnev2013/anySCP`) e, na primeira execução com internet,
  auto-substituía o binário do fork pela release oficial — destruindo as
  customizações. Até aqui o paliativo era a versão inflada `999.0.0`
  (impossível de "atualizar"); com a remoção limpa o paliativo é encerrado e
  a versão volta a ser a semântica real do fork (0.8.0, fechando o ciclo 2).
- Removidos: dep `tauri-plugin-updater` (Cargo.toml/Cargo.lock + registro no
  Builder e comando `is_release_build` em `src-tauri/src/lib.rs`);
  `@tauri-apps/plugin-updater` (package.json + pnpm-lock.yaml); a seção
  `plugins` inteira e `bundle.createUpdaterArtifacts` (tauri.conf.json); a
  permissão `updater:default` (capabilities); `src/stores/updater-store.ts`;
  `src/components/updater/UpdateDialog.tsx` (diretório removido); o
  check-on-startup no `AppShell.tsx`; o toggle "Automatic Updates" e o card
  "App Version"/"Check" nas Settings; as keys `autoUpdate`/
  `skippedUpdateVersion` (interface, defaults, setters e hydrate) do
  `settings-store.ts`.
- A exibição da versão permanece: o card "About" das Settings já lia
  `getVersion()` (`@tauri-apps/api/app`) de forma independente do updater —
  nenhuma migração foi necessária. Navegação das Settings ajustada para a
  realidade pós-remoção: item "About & Updates" → "About" e descrição da
  seção sem menção a updates.
- `tauri-plugin-process`/`relaunch` e a permissão `process:default`
  **permanecem** (usados no import/reset das Settings).
- Nota de dados: linhas `app_auto_update`/`app_skipped_update` porventura
  presentes no SQLite de usuários ficam órfãs e são inofensivas (o backend
  de settings é key-value genérico e desconhece essas keys; não há
  migração/limpeza).
- Como reativar um updater no futuro (upstream sync): ver README
  (§Updater removido) — exige infra de release própria do fork (pubkey e
  endpoints próprios; nunca os do upstream).

## [0.7.0] — Ícone próprio do fork (BRIEF_07)
- Feature BRIEF_07: ícone do app substituído por arte **original** que
  remete à linguagem visual do WinSCP — fundo arredondado azul-profundo
  (gradiente vertical sutil de 2 paradas), dois painéis de listagem lado a
  lado com barras de cabeçalho azul-claro (`#7CC4F2`, painel local) e âmbar
  (`#F6B23F`, painel remoto), linhas grossas azul-marinho como entradas de
  arquivo e seta grossa branca de transferência cruzando a divisão central.
  Sem cópia/trace de arte protegida (pasta `icone_winscp/` é apenas
  referência do usuário e não entra no app).
- Fonte vetorial versionada em `anyscp/src-tauri/icons/source.svg` com
  instruções de regeneração embutidas; `source.png` (1024×1024 RGBA) é o
  render da fonte (`rsvg-convert`). Conjunto completo derivado regenerado
  com a ferramenta oficial (`pnpm tauri icon`): 50 arquivos (icon.png/ico/
  icns, PNGs 32/64/128/@2x, Square*/StoreLogo, android/mipmap, ios/AppIcon)
  — `tauri.conf.json` §bundle.icon inalterado (nomes preservados).
- Legibilidade verificada no raster 32×32 (paleta exata sobrevive:
  cabeçalhos, linhas, seta e cantos transparentes distinguíveis por
  amostragem de pixels). Bundle Linux (deb) contém `anySCP.desktop`
  (`Icon=anyscp`) + ícones hicolor 32/128/256@2 = nova arte; o binário
  embute o ícone novo (cache de codegen conferido) e a janela em runtime
  expõe `_NET_WM_ICON` = nova arte (QA sob Xvfb+openbox com rede isolada).
- Versão 0.7.0 sincronizada (`package.json`, `tauri.conf.json`,
  `Cargo.toml` + `Cargo.lock`). Bateria de regressão verde sem mudanças de
  código: `pnpm test` 271/271, `pnpm build`, `cargo check`,
  `cargo test` 282/282; `pnpm tauri build` fecha deb/rpm/AppImage com
  assinaturas do updater (chave descartável de QA).

## [0.6.0] — "Duplicate" no menu de contexto (BRIEF_06)
- Feature BRIEF_06: item **Duplicate** no menu de contexto (seleção única,
  arquivo OU pasta) duplica a entrada **na mesma pasta** sob um novo nome —
  no remoto SFTP a cópia roda NO SERVIDOR (`cp -a` pelo canal exec da própria
  sessão SSH, zero tráfego local); no painel LOCAL, filesystem direto. O
  diálogo pergunta APENAS o novo nome, pré-preenchido `nome - Copy.ext`
  (split no ÚLTIMO ponto; dotfile/pasta sem extensão).
- `src-tauri/src/sftp/exec_util.rs` (novo): helpers compartilhados dos
  comandos sftp baseados em exec — `parent_dir`/`basename` (movidos do
  archive), `scp_error_to_sftp`/`is_no_such_file` (movidos), novos
  `run_exec_checked(handle, cmd, action)` (exit≠0 ⇒ erro com ação+exit+stderr
  remoto), `ensure_path_absent` (recusa overwrite ANTES do exec, com caminho)
  e `remote_path_exists` (sucesso = exit 0 E artefato presente).
  `sftp_archive_capabilities`/`sftp_compress` refatorados a usá-los —
  builders puros e os 21 testes do archive intactos (mensagens de erro
  preservadas; "output already exists" ⇒ "destination already exists").
- `src-tauri/src/sftp/duplicate.rs` (novo): `build_duplicate_command`
  (`cp -a` + `shell_quote` em tudo; sudo ⇒ prefixo simples `sudo -n`, cp não
  é builtin), `validate_new_name` (rejeita vazio, `/`, `\`, NUL, `.`,
  `..` — erro cita o nome: vem do USUÁRIO, não do servidor),
  `duplicate_destination` (join no mesmo pai; pai `/` ⇒ `/<name>`) e o
  comando `sftp_duplicate(sftpSessionId, path, newName) -> String` (sudo
  persistido do wrapper, overwrite check prévio pelo SFTP, verificação de
  destino pós-exec, telemetry). 8 testes `#[cfg(test)]`.
- `localfs::local_duplicate(path, newName) -> String`: arquivo = `fs::copy` +
  mode bits; pasta = walker recursivo com permissões de DIRETÓRIO aplicadas
  DEPOIS do conteúdo (dir `0o555` não trava a própria cópia); symlink
  replicado como link (Unix; no Windows `PermissionDenied` ⇒ erro claro,
  sem cópia silenciosa do alvo); recusa destino existente (`symlink_metadata`,
  erro com caminho); mesma validação de nome; `spawn_blocking`. 5 testes.
- Frontend: `canDuplicate` em `ProviderCapabilities` (SFTP/local true, S3
  false; SCP omite o handler como no Compress). `ExplorerFileTable`: prop
  `onDuplicate`, item "Duplicate" (ícone `CopyPlus`) logo após Rename, gated
  `canDuplicate && onDuplicate`, FORA do branch multi-seleção; renderiza o
  diálogo. `DuplicateDialog.tsx` (novo): validação inline (vazio, `/`, `\`,
  `.`, `..`, nome já listado), botão desabilitado enquanto inválido, erro do
  backend exibido inline com caminho/exit/stderr e diálogo aberto para
  retry, Enter confirma / Escape cancela. `ExplorerView.handleDuplicate`
  (guard por ref, toast progresso 400 ms, toast sucesso com o caminho criado,
  refresh; SEM toast.error — o diálogo é o dono do erro) e
  `LocalBrowser.handleDuplicate` (mesmo formato, via `local_duplicate`).
- Testes: `ExplorerFileTable.duplicate.test.tsx` (8) + `DuplicateDialog.test.tsx`
  (9) — presença do item por provider/transport, ausência em multi-seleção,
  prefill exato, bloqueios inline, erro do backend, Enter/Escape/cancel.
  Bateria: vitest 271 · tsc+vite · cargo check · cargo test 282.

## [0.5.0] — Arrastar e soltar entre painéis = upload/download (BRIEF_05)
- Feature BRIEF_05: arrastar a seleção (arquivos e pastas, múltiplos) do
  painel LOCAL para o REMOTO inicia **upload**; do remoto para o local,
  **download** — direção decidida pela ORIGEM (sem teclas modificadoras), sem
  criar nenhum comando novo: a entrega reusa integralmente os enqueues em
  lote do motor de transferências (`sftp_/scp_enqueue_upload/download`,
  `s3_enqueue_upload/download`), com fila, progresso no popover, retry e
  paralelismo já existentes. Funciona nas três abas (SFTP, SCP, S3).
- `src/components/explorer/cross-panel-dnd.tsx` (novo): context
  `CrossPanelDndProvider` para o highlight da row-dir alvo na tabela vizinha
  (cosmético; a entrega em si vai por props) + hook `useCrossPanelTransfer`
  que resolve o diretório de destino pelo STORE do painel alvo (nome →
  caminho, padrão do `resolveDropDir`), faz o pre-check de conflito
  (best-effort: store no dir corrente, `list_dir`/`s3_list_objects`/
  `local_list_dir` em subdir; falha de listing ⇒ prossegue), renderiza o
  `DropOverwriteDialog` (confirm ⇒ enqueue, cancel ⇒ nada invocado) e
  enfileira no transporte da aba; rejeição de enqueue vira `toast.error`.
- `ExplorerFileTable`: props opcionais `panelId` + `onCrossPanelDrop`
  somadas à guarda do arrasto (`canInternalDragMove || onDragOut ||
  onCrossPanelDrop` — o painel local e o S3, sem move interno e sem
  drag-out, passam a iniciar arrasto cross-only). Hit-test resolve
  `closest("[data-panel]")` ANTES da row: row-dir do OUTRO painel entrega o
  NOME do dir; fundo do outro painel = dir corrente dele; rows do próprio
  painel seguem o hit-test interno, que agora exige painel == `panelId` —
  row-dir de nome IGUAL no painel vizinho nunca mais vira move interno
  fantasma. Ghost estendido com `direction` + ícone lucide
  (`Upload`/`Download`); highlight cruzado reusa o estilo de `dragOverId`
  via context. Arrasto interno remoto→remoto (move e Alt=copy) e drag-out
  para o SO permanecem inalterados (testes de regressão).
- `DropOverwriteDialog` movido (com o teste) de `components/sftp/` para
  `components/explorer/` — visual/testes intactos, import atualizado.
- `LocalBrowser`: aceita/threada as props novas + listener de auto-refresh
  pós-download nos 3 canais (`sftp:transfer`/`scp:transfer` via
  `transferEventName`, `s3:transfer`; `direction === "Download" &&
  status === "Completed"` ⇒ reload do dir local após 300 ms, espelhando o
  listener de upload do `ExplorerView`), deliberadamente SEM filtro de
  sessão (store global; download de outra aba também deve refletir).
- **Limitação S3 (falha alta)**: download de PASTA do S3 não é suportado
  pelo motor (`TransferJobKind` sem `DownloadDir`); a seleção contendo uma
  pasta ⇒ toast com item+limitação e NENHUM invoke. Pastas OK nas demais
  direções (walkers recursivos do backend). Expandir prefixo no frontend ou
  `DownloadDir` S3 = follow-up fora deste brief.
- Testes: +25 vitest (254 no total) em 3 arquivos novos — hit-test
  cross-panel (fundo/row-dir/multi-seleção/direção por origem/fora de
  alvo/regressões interna e Alt=copy/nome igual no vizinho/highlight),
  entrega (upload/download SFTP+SCP+S3, resolução de dir por store,
  conflito confirm/cancel, toast de rejeição, guarda S3 pasta) e
  auto-refresh local (3 canais, sem filtro de sessão, upload/falha não
  recarregam, unlisten). Nenhum teste/command Rust novo (nenhum Rust
  alterado): `cargo check`/`cargo test` (269) verdes de base.

## [0.4.0] — Painel LOCAL fixo à esquerda do explorador (base "Commander")
- Feature BRIEF_04: toda aba de explorador (**SFTP, SCP e S3**) passa a ter um
  painel do sistema de arquivos **LOCAL** fixo à esquerda, navegável (duplo
  clique, breadcrumbs, path bar, refresh, home), com novo arquivo/pasta,
  rename e delete permanentes (diálogo de confirmação existente; sem lixeira).
  É a fundação para os próximos briefs de transferência por arrasto e
  duplicate local.
- Backend — novo módulo `anyscp/src-tauri/src/localfs.rs` com 7 comandos
  stateless (`local_list_dir`, `local_home_dir`, `local_roots`,
  `local_mkdir`, `local_create_file`, `local_delete`, `local_rename`),
  registrados em `lib.rs`: erros `"<path>: <causa>"` (fail fast), caminhos via
  `Path`/`PathBuf` (multi-SO, nunca concatenação com `/`), permissões Unix
  quando houver modo (Windows ⇒ `null`), mtime em segundos de epoch,
  symlink tipado pelo alvo com `is_symlink` preservado, listagem SEM
  ordenação/paginação (responsabilidade do render). Listagem e delete rodam
  em `spawn_blocking` (Tauri roda comandos não-async na main thread — mesma
  razão de `list_ssh_keys`). `local_rename` recusa destino existente (o POSIX
  sobrescreveria em silêncio — destrutivo num rename inline da UI). Windows:
  `local_roots()` = drives `A:\..Z:\` existentes (função pura testável em
  Linux); Linux ⇒ `["/"]`.
- Frontend:
  - Provider local (`src/providers/local-provider.ts` + `LocalEntry` em
    `src/types/local.ts`): `type: "local"` (união ampliada em
    `types/explorer.ts`), capabilities com file-management ON e
    transfers/clipboard/compress/drag OFF; `joinPath`/`parentPath` operam em
    `\` E `/` (multi-SO), `parentPath("/") === "/"`, `parentPath("C:") === ""`
    (modo lista de drives).
  - Store global único `src/stores/local-explorer-store.ts` (o painel é
    compartilhado por todas as abas; remounts não recarregam).
  - `src/components/local/LocalBrowser.tsx`: espelha `ExplorerView` sem
    sessão/transferência/compress; paginação de render (200 linhas +
    "Load more") para pastas com milhares de entradas; modo drives sintético
    no Windows; banner de erro com o caminho.
  - `ExplorerPage.tsx`: layout Commander — painel local à esquerda
    (`data-panel="local"`, divisa `border-border/60`) e browser remoto à
    direita (`data-panel="remote"`), ambos `flex-1 min-w-0`.
  - Toolbar/FileTable compartilhados: `onUpload`/`onDownload` viram props
    OPCIONAIS com gate `caps.canX && onX`; `normalizePath` ganha branch
    `"local"` (antes um caminho local cairia no branch S3 e viraria prefixo
    `"home/x/"`); prop opcional `onHome` (o home do painel local é o diretório
    do usuário, não `/`); empty-state prefere `onCreateFile/ Folder` antes do
    evento de documento (o clique no painel local não abre mais o create-row
    no painel remoto da mesma aba).
- **Correção de geometria do OS-drop**: drop de arquivos do SO com o cursor
  sobre o painel LOCAL não abre overlay nem envia upload ao diretório remoto
  corrente (bug real: o listener window-level do S3 nem fazia hit-test —
  qualquer drop na janela ia para o prefixo corrente). Hit-test compartilhado
  `src/lib/explorer-drop-target.ts` (`dropPanel` via
  `document.elementFromPoint` + `closest("[data-panel]")`, com o escalonamento
  físico→CSS só no Windows) aplicado em `ExplorerView` e `S3Browser`;
  `isWindowsWebview` movida para lá (era privada do ExplorerView).
- Testes: Rust +13 em `localfs.rs` (list/conversão/erros com caminho/symlink
  não segue/delete recursivo/roots multi-SO + hook de QA
  `ANYSCP_QA_LIST_DIR`); vitest +38 (provider multi-separador e
  capabilities, store, `LocalBrowser` — navegação/paginação 5.000
  entradas/menu por capability/mutações com reload/banner de erro —,
  drop-guard via `ExplorerPage` real para SFTP e S3, normalização local na
  toolbar, hit-test puro).
- QA real: listagem de 7.500 entradas ≈ **27 ms** por chamada (fora da main
  thread); `/` lista 25 entradas (subir até a raiz funciona); app real sob
  Xvfb abre sem pânico com o novo bundle (detalhes no PROGRESSO §2026-11-13).

## [0.3.0] — Modo portátil + chaves SSH portáveis entre SOs
- Feature BRIEF_03: rodar o anySCP a partir de uma pasta (pen drive)
  carregando configs/hosts/tema de um data dir **junto ao binário**, e fazer
  o `key_path` dos hosts sobreviver à troca de SO (ex.: host salvo no
  Windows com `C:\Users\X\.ssh\id_ed25519` conecta no Linux lendo
  `~/.ssh/id_ed25519`).
- Modo portátil (`anyscp/src-tauri/src/paths.rs`, novo módulo): marcador
  `portable.flag` ao lado do executável ⇒ data dir passa a ser
  `<exe_dir>/data-portable` (criado com `create_dir_all`; falha alta com
  caminho e causa se não criar). `lib.rs` passa a resolver o data dir pela
  função central (erro aborta o setup como antes); `tracing` registra o modo
  ativo e o caminho. Sem o marcador, comportamento idêntico ao anterior
  (regressão coberta por teste + QA real). Comando novo `is_portable_mode`
  (reavalia o marcador a cada chamada).
- Resolução portável de `key_path` (mesmo módulo):
  - `resolve_key_path(stored, data_dir, ssh_dir)`: `anyscp-keys://<n>` ⇒
    `<data_dir>/keys/<n>`; `anyscp-ssh://<n>` ⇒ `<ssh_dir>/<n>`; absoluto
    existente ⇒ como está; absoluto inexistente (inclui caminho estilo
    Windows em Linux — basename extraído manualmente com split em `\` e `/`)
    ⇒ última tentativa `<ssh_dir>/<basename>`; nada encontrado ⇒ **erro
    citando todos os caminhos tentados** (fail fast, nada mascarado);
    traversal (`..`) em token é rejeitado.
  - `to_stored_key_path`: inverso (absoluto sob pasta gerenciada ⇒ token;
    senão absoluto como está; idempotente).
- Gravação tokenizada no backend (`db/mod.rs`): `HostDb` guarda
  `app_data_dir` + getter; helper comum a `save_host` e
  `save_host_validated` reescreve `key_path` sob `~/.ssh` ou
  `<data_dir>/keys` para o token correspondente — o import de
  `~/.ssh/config` (que usa `save_host`) tokeniza junto; hosts legados com
  caminho absoluto continuam válidos (nenhum rewrite de DB).
- Consumo na conexão (`ssh/commands.rs`): `resolve_auth_method` resolve o
  path ANTES de montar `AuthMethod::PrivateKey` (funil único
  `build_host_config_blocking`, que serve connect/health-check/no-pty e
  ProxyJump); assinatura passa a `Result` e propaga a lista de candidatos.
- `list_ssh_keys` (`ssh/keys.rs` + wrapper em `ssh/commands.rs` com
  `State<HostDb>`): lista `~/.ssh` **E** `<data_dir>/keys`, dedup por
  `canonicalize` (fallback path absoluto), ordenação por nome como antes;
  `SshKeyInfo` ganha `source` (`"ssh_dir" | "app_keys" | "custom"` para
  chaves inspecionadas fora das pastas gerenciadas); `ssh_dir()` vira
  `pub(crate)`. Invoke do frontend inalterado.
- Frontend: `SshKeySource` em `types/ssh.ts` (+ reexport); `HostEditModal`
  rotula a origem no `CustomSelect` (`~/.ssh · <nome> (<alg>)` vs
  `App keys · <nome> (<alg>)`), badge "Portable mode active" quando
  `is_portable_mode` é true (carregado junto de `list_ssh_keys`); submit
  envia o path absoluto do form (tokenização é exclusivamente backend).
- Testes: +27 Rust (paths.rs 22 — tokens, absoluto existente/ausente,
  fallback Windows↔Linux com split manual de `\`, espaço/unicode, erro com
  todos os candidatos, traversal, idempotência, detecção do marcador,
  round-trip do `resolve_data_dir` contra o executável real do harness;
  ssh/keys.rs 4 — duas origens com `source`, dedup por symlink de arquivo e
  de diretório, dir ausente não é erro; db/mod.rs 3 — token gravado por
  `save_host` e `save_host_validated`, absoluto fora das pastas e token
  permanecem íntegros) e +4 vitest (`HostEditModal.keys.test.tsx` — labels
  por origem com value = path absoluto, submit envia path absoluto, badge
  presente/ausente conforme `is_portable_mode`).
- QA real (sem docker; sshd local na 2223 + Xvfb para o app headless):
  com `portable.flag` o binário real cria `data-portable/anyscp.db`
  (migrations completas) e loga `portable mode active`; sem o marcador usa o
  data dir do SO e não cria `data-portable`; chave ed25519 real colocada em
  `<exe_dir>/data-portable/keys/` autentica com sucesso via SSH na 2223
  (idem via `~/.ssh/<basename>`, o caminho do fallback multi-SO).
- README (raiz): seção "Uso portátil" — como ativar, onde ficam os dados,
  como levar chaves, tokens, resolução multi-SO e a limitação do keychain
  (credenciais NÃO portáteis).

## [0.2.0] — Compress (tar.gz/zip) via menu de contexto no explorador SFTP
- Feature BRIEF_02: replicar o "Compress" do WinSCP — clicar com o botão
  direito em arquivo(s)/pasta(s) do explorador SFTP e escolher o formato num
  submenu (`tar.gz`, `zip`); a compactação roda **no servidor remoto** pelo
  canal exec da própria sessão SSH, sem tráfego de dados, e o arquivo gerado
  aparece no diretório corrente após o refresh.
- Backend (`anyscp/src-tauri/src/sftp/archive.rs`, novo): comandos Tauri
  `sftp_archive_capabilities` (sonda `command -v tar/gzip/zip`, 1× por mount)
  e `sftp_compress` (monta comando com `shell_quote` em todo caminho/nome;
  `tar -czf <out> -C <pai> <rels>` ou `cd <pai> && zip -q -r <out> <rels>`;
  prefixo `sudo -n` para sessões abertas com sudo — zip sob sudo vira
  `sudo -n /bin/sh -c '<pipeline>'`; recusa sobrescrever destino existente
  via `symlink_metadata`; sucesso = exit 0 E arquivo presente; stderr do
  remoto incluído nos erros). Flag `sudo` persistida em
  `SftpSessionWrapper` (sftp/mod.rs), populada por `sftp_open`. 21 testes
  `#[cfg(test)]` de montagem/quoting/validação/sonda.
- Frontend: `canCompress` em `ProviderCapabilities` (SFTP true, S3 false);
  item "Compress" com submenu nativo (`ContextMenuItem.submenu`) no
  `ExplorerFileTable` (seleção única → `<nome>.<fmt>`, múltipla →
  `archive.<fmt>`); `ExplorerView` sonda no mount (só `transport === "sftp"`,
  precedente `onDragOut`), guarda de reentrância + toasts de progresso/
  erro/sucesso + refresh da listagem. Formato negado pela sonda é omitido do
  submenu; sonda falhou ⇒ item "Compress (unavailable)" desabilitado (erro
  nunca oculto). 13 testes vitest novos.
- Correção colateral em `anyscp/src/lib/explorer-transport.ts`: a carga do
  módulo `@tauri-apps/api/core` agora é memoizada (uma única import in-flight)
  — chamadas concorrentes de `explorerInvoke` no mount disparavam imports
  dinâmicos do mesmo id em corrida e, em teste, a "perdedora" recebia o
  módulo REAL não mockado (quebra de isolamento do vitest); em produção eram
  imports redundantes.

## [0.1.0] — baseline do anySCP
- Código upstream do anySCP incorporado em `anyscp/` (clone completo;
  commit base `6f9f92f13e0b87b345b7d7d9c6184322a68f2721`, branch `main`).
- Toolchain validada: Node 20 LTS + pnpm (corepack), Rust estável (rustup,
  perfil minimal) e dependências de sistema do Tauri v2 (Ubuntu: webkit2gtk-4.1).
- Linha de base verde: `pnpm test` (174 testes), `pnpm build` (tsc + vite),
  `cargo check` e `cargo test` (208 testes) — sem alterações no código upstream.

## [0.0.1] — estrutura inicial
- Estrutura inicial da documentação viva do projeto (criada pelo init).
