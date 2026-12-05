## Primeira versão pública

O Drive Free transforma a sua conta do Telegram em uma unidade de disco no
Windows. Os arquivos são cifrados no seu PC antes de subir: o Telegram guarda
blocos que não consegue ler.

### O que vem no pacote

- `Drive-Free-1.0.0-instalador.exe` — instala no PC e cria atalho
- `Drive-Free-1.0.0-portatil.exe` — roda sem instalar, dados ao lado do `.exe`
- `LEIA-ME.txt` — primeiro uso, passo a passo
- `LICENSE.txt` — licença MIT e créditos

### Como começar

1. Baixe e extraia o `.rar`.
2. Abra o executável. Se o Windows avisar que o editor é desconhecido, clique em
   **Mais informações** → **Executar assim mesmo** (o app não tem assinatura
   digital paga).
3. Crie a sua chave em `my.telegram.org` (o app abre a página) e escaneie o QR
   Code com o Telegram do celular.
4. Defina a senha do cofre. **Sem ela não há recuperação.**
5. Aceite a instalação do WinFsp. A unidade aparece no Explorador de Arquivos.

### Integridade

```
SHA-256  a45fb0bd08dbbcb304364b8b850937e36f5005e80c1bc65c43e6e4a1d54253b7
Tamanho  266 MB
```

Confira com `Get-FileHash .\Drive-Free-1.0.0.rar -Algorithm SHA256` no PowerShell.

### Requisitos

Windows 10 ou 11 64 bits · conta no Telegram · WinFsp (instalado na primeira
execução) · cerca de 300 MB livres.

### Licença

MIT. Versão modificada do Xerife TeleDisco 0.9.2.
