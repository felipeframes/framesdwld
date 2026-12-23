# FRAMESDWLD

Baixador de áudio e vídeo da internet, para Mac e Windows. Você cola o link, escolhe o formato e recebe o arquivo pronto para usar ou editar.

**Versão atual:** 1.6

**[Baixar a versão mais recente](https://github.com/felipeframes/framesdwld/releases/latest)**

## Como usar

1. Copie o link de um vídeo ou de uma música.
2. Cole no FRAMESDWLD.
3. Escolha: vídeo, WAV ou MP3.
4. Clique para baixar e, no fim, abra a pasta do arquivo pelo próprio app.

Para baixar vários, cole todos os links juntos. Se lembrar de mais um durante o download, é só colar: ele entra na fila.

## Qual formato escolher

| Formato | Para que serve | Especificação |
|---|---|---|
| **Vídeo** | Assistir ou editar | MP4, vídeo H.264 e áudio AAC, na maior resolução que o link oferece |
| **WAV** | Editar áudio com qualidade | 48 kHz, 24 bits |
| **MP3** | Ouvir e guardar, em arquivo menor | 320 kbps, 48 kHz, com capa e dados da música quando disponíveis |

O app não melhora o original: se o vídeo foi publicado em baixa qualidade, o arquivo sai com essa qualidade.

## O que ele faz

- **Listas:** aceita um link, vários links, playlist ou álbum.
- **Formato por item:** na mesma lista, um item pode ser vídeo e outro MP3.
- **Fila:** links colados durante um download esperam a vez deles.
- **Sem repetição:** link repetido entra uma vez só, e o que já baixou fica marcado com ✓.
- **Tentar de novo:** item com erro ganha um botão para repetir.
- **Cancelar:** dá para desistir enquanto o app lê um link.
- **Histórico:** mostra os últimos downloads e leva até o arquivo.
- **Pasta de destino:** salva sempre no mesmo lugar ou pergunta a cada download.
- **Pronto para editar:** vídeo em outro formato é convertido para H.264, com a placa de vídeo quando possível.
- **Atualização automática:** o app se atualiza sozinho quando é aberto com internet.

## Privacidade e segurança

- Não pede conta nem login.
- Não tem anúncios nem rastreadores, e nenhum dado de uso é enviado ao autor.
- O histórico fica só no seu computador.
- O app acessa apenas o site do link, o GitHub (para atualizações) e serviços públicos de música (para buscar nome, artista e capa).
- Cada atualização tem assinatura digital: arquivo falso ou alterado é recusado.

## Requisitos

| Sistema | Precisa de |
|---|---|
| **Mac** | macOS 13 ou mais novo, com chip Apple ou Intel |
| **Windows** | Windows de 64 bits |

As ferramentas necessárias já vêm junto com o app.

## Primeira vez no Mac

1. Baixe o `FRAMESDWLD.zip` e dê dois cliques nele.
2. Arraste o FRAMESDWLD para a pasta Aplicativos e abra.
3. O Mac avisa que o app não é da App Store. Clique em "OK".
4. Abra Ajustes do Sistema > Privacidade e Segurança, role até o fim e clique em "Abrir Mesmo Assim".

## Primeira vez no Windows

1. Baixe o `FRAMESDWLD-Windows.zip`.
2. Clique nele com o botão direito e escolha "Extrair tudo".
3. Abra o `FRAMESDWLD.exe`.
4. Se aparecer "O Windows protegeu o computador", clique em "Mais informações" e depois em "Executar assim mesmo".

Esses avisos aparecem porque o app é independente e não tem o certificado pago da Apple nem o da Microsoft.

## Perguntas comuns

**Um link não baixou. O que faço?**
Confira se ele abre no navegador sem login. Conteúdo privado, pago, protegido ou removido não baixa.

**Apareceu que o site pediu uma pausa.**
Alguns sites limitam o acesso depois de muitos downloads seguidos ou em redes usadas por muita gente. Espere e tente mais tarde.

**Preciso baixar cada versão nova?**
Não. Abra o app com internet e ele se atualiza. Quem tem a versão 1.4 ou anterior precisa baixar a atual uma vez.

## Aviso de uso

O FRAMESDWLD é para uso pessoal: backup do seu próprio conteúdo ou de material em domínio público ou Creative Commons.
Você é responsável por respeitar os direitos autorais e os termos de cada site.
O app não contorna DRM, login nem conteúdo pago ou privado.
O FRAMESDWLD não tem ligação com nenhum site ou serviço; as marcas pertencem aos seus donos.

## Usage notice

FRAMESDWLD is for personal use: backing up your own content or material in the public domain or under Creative Commons.
You are responsible for respecting copyright and the terms of each website.
The app does not bypass DRM, logins, or paid or private content.
FRAMESDWLD is not affiliated with any website or service; all trademarks belong to their respective owners.

## Licenças de terceiros

O app leva junto estas ferramentas livres, cada uma com a sua licença (os textos completos vão dentro do app, no arquivo LICENCAS.txt):

- **yt-dlp** ([github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)): The Unlicense (domínio público).
- **deno** ([github.com/denoland/deno](https://github.com/denoland/deno)): MIT.
- **bgutil-ytdlp-pot-provider** ([github.com/Brainicism/bgutil-ytdlp-pot-provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider)): GPL-3.0. É um complemento do yt-dlp.
- **FFmpeg e FFprobe** ([ffmpeg.org](https://ffmpeg.org)): GNU GPL versão 3. Código-fonte: [ffmpeg.org/download.html#get-sources](https://ffmpeg.org/download.html#get-sources).

## Licença

[MIT](LICENSE) © 2026 Felipe Frames
