# anySCP — fork WinSCP-style

<img width="1203" height="836" alt="front" src="https://github.com/user-attachments/assets/76dd9d60-506a-46f0-99bf-2fdf52566990" />

Cliente desktop de SSH/SFTP/SCP/S3 (base: [anySCP](https://github.com/macnev2013/anySCP), MIT),
personalizado para deixar a experiência **o mais próxima possível do WinSCP**:
painel duplo estilo Commander, bookmarks de pastas, duplicar/compactar/
descompactar no menu de contexto e modo portátil de verdade.

![Plataforma](https://img.shields.io/badge/Windows%2010%2F11%20%C2%B7%20Linux%20x86__64%20%C2%B7%20Linux%20ARM64-lightgrey)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

## Downloads (builds prontos nesta publicação)

Pacotes **portáteis** (binário + `portable.flag`, sem instalador) na pasta
[`portatil/`](portatil/):

| Pacote | Para quem |
|---|---|
| `anyscp-0.14.0-portable-windows-x86_64.zip` | Windows 10/11 x86-64 — extraia, mantenha o `portable.flag` ao lado do `anyscp.exe` e execute. Runtime C embutido (não precisa do redistributable do Visual C++); só precisa do **WebView2** (Windows 11 já traz; Windows 10 recebe pelas atualizações do Edge). |
| `anyscp-0.14.0-portable-linux-x86_64.zip` | Linux x86-64 (glibc ≥ 2.31 — Debian/Ubuntu e derivados). Extraia e execute `./anyscp`. |
| `anyscp-0.14.0-portable-linux-aarch64.zip` | Linux ARM64/aarch64 (glibc ≥ 2.31 — Debian/Ubuntu/Raspberry Pi OS arm64). Extraia e execute `./anyscp`. ARM 32 bits (armv7) não é suportado. |

No Linux, o app usa as bibliotecas do sistema (GTK 3 + WebKitGTK 4.1), como o
upstream — em distros da família Debian elas já vêm instaladas ou estão nos
repositórios padrão.

## Funcionalidades do fork

- **Objetivo WinSCP:** aproximar o fluxo do WinSCP (dois painéis, menu de
  contexto rico, bookmarks por site) mantendo a base moderna do anySCP.
- **Commander (painel duplo):** painel **local fixo** ao lado do remoto,
  arrastar e soltar entre os painéis = upload/download, e a última pasta de
  cada lado é lembrada por host (reabrir o host restaura onde você parou).
- **Duplicate (clonar/duplicar):** copia arquivo ou pasta **no mesmo
  diretório**, com o nome que você escolher — no servidor via `cp -a` e no
  painel local direto no disco. Recusa sobrescrever.
- **Compress (compactar):** menu de contexto → *Compress* → `tar.gz` ou `zip`,
  no painel local (crates Rust) e no remoto (executa no servidor via a sessão
  SSH, sem trafegar dados; formatação conforme as ferramentas do servidor).
  Seleção múltipla vira `archive.<formato>`.
- **Extract here (descompactar):** arquivos `.zip`, `.tar.gz` e `.tgz`
  selecionados ganham *Extract here* no menu de contexto — extrai **na mesma
  pasta**, no painel local e no remoto (SFTP). Recusa sobrescrever qualquer
  arquivo existente e rejeita entradas que escapariam do destino
  (`../`, caminhos absolutos, symlinks para fora).
- **Bookmarks de pastas:** estrela no fim da barra de endereço de **cada**
  painel — lista própria por host salvo e por painel (local/remoto; no S3,
  por bucket), com *Bookmark current folder* imediato, *Manage bookmarks…*
  (renomear, reordenar subir/descer, excluir) e persistência em SQLite
  (incluída em backup/restore). Sessões sem host salvo não têm estrela.
- **Modo portátil:** crie o arquivo vazio `portable.flag` ao lado do
  executável e tudo passa a viver em `data-portable/` ao lado do binário:
  banco SQLite (hosts, histórico, configurações), pasta `keys/` de chaves SSH
  e o vault de credenciais. Copiar a pasta = levar o app inteiro — as chaves
  são salvas como tokens portáteis (`anyscp-ssh://`, `anyscp-keys://`) que se
  resolvem em qualquer SO. No Linux, as credenciais ficam num arquivo
  cifrado (`vault.dat`/`vault.key`) em vez do keyring do kernel, para não
  sumirem a cada reboot.
- **Detalhes WinSCP:** renomear com *clique lento* (segundo clique ≥ 0,5 s no
  item já selecionado; desligável em Settings → Explorer), editar arquivo do
  painel local no editor externo configurado, ícone próprio do fork.
- **Sem auto-update (de propósito):** o updater do upstream foi removido
  porque apontava para as releases oficiais e substituiria este fork pelo
  anySCP original na primeira execução. Atualizar = baixar um build novo.
- **Base upstream:** SSH/SFTP/SCP/S3, terminal, snippets, port-forwarding/
  túneis, temas, importação de hosts do `~/.ssh/config`, e mais.

## Compilar a partir do código-fonte

Pré-requisitos: Node.js 18+ (com `pnpm`) e Rust (rustup). Os scripts em
[`scripts/`](scripts/) se bastam: instalam o que faltar (pacotes do sistema
via `apk` no Alpine; rustup; no cruzado, cargo-zigbuild/cargo-xwin e o
sysroot Debian do alvo) e, ao terminar, removem `target/` e `dist/`
(`ANYSCP_KEEP_BUILD_CACHE=1` mantém o cache para builds incrementais).

```bash
./scripts/build-windows.sh   # Windows x86-64 (de qualquer Linux, incl. ARM)
./scripts/build-x86_64.sh    # Linux x86-64 (nativo ou cruzado)
./scripts/build-arm64.sh     # Linux ARM64/aarch64 (cruzado, glibc)
# ou, genérico:
./scripts/build.sh --target aarch64-unknown-linux-gnu
./scripts/build.sh --target x86_64-pc-windows-msvc
```

Saída em `portatil/anyscp-<versão>-portable-<sistema>[-<arquitetura>]/`
(binário + `portable.flag`); o script de Windows também gera o `.zip`.
`portatil/`, `.crossbuild/` e `src-tauri/target/` são artefatos regeneráveis
(ignorados pelo git) — apague e rode o script de novo quando precisar.

## Créditos e licença

Fork sobre o [anySCP](https://github.com/macnev2013/anySCP) de Nevil Macwan,
publicado sob a licença MIT — veja [LICENSE](LICENSE). As personalizações
deste fork (painel Commander, bookmarks, compress/extract, modo portátil,
remoção do updater, builds cruzados) foram feitas por cima dessa base.
