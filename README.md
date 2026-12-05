# Drive Free

Seus arquivos. Sua propriedade.

O Drive Free usa a sua própria conta do Telegram como armazenamento e monta a
unidade no Explorador de Arquivos do Windows, como se fosse um HD. Os arquivos
são cifrados no seu computador antes de sair — o Telegram recebe apenas blocos
que não consegue ler.

- Site: https://giovanealmeida001-creator.github.io/drive-free/
- Download: [última versão](https://github.com/giovanealmeida001-creator/drive-free/releases/latest)
- Licença: MIT

## O que tem no pacote

| Arquivo | Para quê |
|---|---|
| `Drive-Free-1.0.0-instalador.exe` | instala no PC e cria atalho |
| `Drive-Free-1.0.0-portatil.exe` | roda sem instalar; dados ficam ao lado do `.exe` |
| `LEIA-ME.txt` | primeiro uso, passo a passo |
| `LICENSE.txt` | licença e créditos |

## Requisitos

- Windows 10 ou 11, 64 bits
- Uma conta no Telegram (a sua, com os seus limites de armazenamento)
- WinFsp — o app oferece a instalação na primeira execução
- Cerca de 300 MB livres em disco

## Integridade

Cada release publica o SHA-256 do arquivo. Para conferir no PowerShell:

```powershell
Get-FileHash .\Drive-Free-1.0.0.rar -Algorithm SHA256
```

O executável não tem assinatura digital paga, então o Windows vai avisar que o
editor é desconhecido. Confira o hash acima antes de executar.

## Aviso

Sem garantias, como manda a licença MIT. A senha do cofre não tem recuperação:
se perder, os arquivos ficam ilegíveis. Faça backup do que não pode perder.

## Créditos

Versão modificada do [Xerife TeleDisco 0.9.2](https://github.com/xerifetech/teledisco)
(MIT). Componentes com licenças próprias: WinFsp, rclone (MIT), GramJS (MIT),
Electron (MIT).
