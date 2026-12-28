# Hub de jogos

Instala e atualiza o **Isótopo** e o **Exile** no Windows.

**[Baixar o Hub.exe](https://github.com/soumaingabriel-source/jogos/releases/latest/download/Hub.exe)**

## Como usar

1. Salve o `Hub.exe` em uma pasta fixa e abra.
2. O Windows pode dizer que não reconhece o aplicativo, porque ele não tem certificado pago. Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Escolha o jogo e clique em **Instalar**. As próximas versões aparecem no próprio hub.

## Segurança

- Baixe o hub só por esta página. Se alguém mandar o arquivo por outro lugar, não abra.
- O hub não pede senha, conta nem permissão de administrador.
- A lista de jogos é assinada, e cada arquivo é conferido antes de instalar. Se algo não bater, o hub não instala.
- Cada versão publicada passa pelo antivírus antes.

Para conferir o arquivo que você baixou, compare o resultado deste comando com o `sha256` mostrado na página da versão:

```powershell
Get-FileHash .\Hub.exe
```
