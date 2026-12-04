# VIZON-X: lançamentos

Downloads prontos do VIZON-X, uma camada de compatibilidade que roda no Windows a versão de Xbox Series de um
jogo **a partir dos arquivos do próprio usuário**. Este repositório não contém jogo, arquivos ou recursos de
jogo: é preciso ter a sua própria cópia. Nada aqui tem ligação com o desenvolvedor ou a editora do jogo.

## Duas versões

| Versão | Para quem |
|---|---|
| **FULL** (`vAAAA.MM.DD-full`) | placas melhores e placas AMD: gráficos completos |
| **LITE** (`vAAAA.MM.DD-lite`) | PC modesto (GTX 1660 / 6 GB): perfil gráfico mínimo já ligado |

Baixe o zip da versão na página [Releases](../../releases), extraia e abra o **`VIZON-X.exe`**: ele mostra
o botão JOGAR, as informações do seu PC (com alertas), os logs e as atualizações. NVIDIA ou AMD é detectado
sozinho. Sem o inicializador, `Play-MyRig.cmd` (NVIDIA) e `Play-AMD.cmd` (AMD) fazem o mesmo pelo terminal.

## Atualização automática

Ao abrir, o inicializador confere aqui se há uma versão mais nova **do mesmo canal** (FULL ou LITE) e pergunta se
quer instalar. Seus saves, ajustes, logs e cache de shaders ficam na pasta de dados (`%LOCALAPPDATA%\victory`)
e não são tocados. `-NoUpdate` desliga a verificação.

## Logs

`%LOCALAPPDATA%\victory\logs`: o arquivo mais recente. Mande ele se o jogo cair ou a placa parar de responder.

## Licença e código-fonte

GPL-3.0 ou posterior (`LICENSE`). Cada lançamento traz o **código-fonte correspondente** (`source-*.zip`).
Este trabalho é derivado do VIctory e de vários outros projetos; os autores mantêm seus direitos (veja o
`NOTICE` e o README dentro do código-fonte).
