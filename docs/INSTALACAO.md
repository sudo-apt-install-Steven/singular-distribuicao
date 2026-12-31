# Instalar, atualizar e remover

Baixe só pela página de [versões](https://github.com/sudo-apt-install-Steven/singular-distribuicao/releases). Instalar significa aceitar a [licença](../LICENSE) e os [termos de uso](../TERMOS.md).

O Singular vem sem modelo de IA. Depois de abrir, [ligue um provedor ou um modelo local](PROVEDORES.md).

## Windows

Feito para Windows 10 e 11 de 64 bits; os testes foram em Windows Server 2025. Precisa do WebView2, que o Windows 11 já traz.

1. Baixe `Singular-1.4.0-previa.2-windows-x64.exe` e abra.
2. O Windows deve mostrar “O Windows protegeu o computador”, porque o pacote ainda não tem assinatura de editor. [Confira a soma](#conferir-a-soma) antes de decidir. Se ela bater, use **Mais informações › Executar assim mesmo**. Se não bater, apague o arquivo.
3. Aceite os termos e clique em **Instalar**. Não pede administrador.
4. Abra **Singular AI** no menu Iniciar.

Atualizar: abra o instalador novo por cima. Remover: Configurações › Aplicativos. Suas conversas ficam em `%LOCALAPPDATA%\Singular AI\Data` até você apagar essa pasta.

Há também o `.msi`, para quem instala por linha de comando.

## macOS

Testado em macOS 15. Foi montado para abrir a partir do macOS 13, mas isso ainda não foi testado. Precisa de chip Apple (M1 em diante).

1. Baixe `Singular-1.4.0-previa.2-macos-apple-silicon.dmg`, abra e arraste o Singular para **Aplicativos**.
2. Na primeira vez o macOS recusa, porque o pacote não passou pela verificação paga da Apple. [Confira a soma](#conferir-a-soma). Se ela bater, vá em **Ajustes do Sistema › Privacidade e Segurança** e use **Abrir Mesmo Assim**.

Remover: apague o app. Suas conversas ficam em `~/Library/Application Support/Singular TSK/Data`.

Mac com processador Intel ainda não tem pacote público: uma biblioteca de segurança não tem mais versão atual para ele.

## Linux

Testado em Ubuntu 26.04 de 64 bits. Precisa de Python 3.14; a janela própria usa GTK 3 e WebKitGTK 4.1.

```bash
tar xzf Singular-Setup-1.4.0-previa-agentos-e786ac0-linux-x86_64.tar.gz
cd Singular-Setup
./instalar
```

O assistente mostra o tamanho de cada parte e não pede senha. Para atualizar, reparar, voltar versão ou remover, abra o mesmo `./instalar` e escolha **Manutenção**. Suas conversas ficam em `~/.local/share/singular-tsk/data`.

## Android

1. Baixe `SingularTSK-3.3.1.apk` ou `AgentOS-3.4.0-e786ac0.apk` e abra.
2. O Android pede para autorizar a instalação por fora da loja. Autorize só para o navegador usado e desligue depois.

Para atualizar, instale por cima. Se o Android recusar, guarde seus dados antes de desinstalar.

## Conferir a soma

Compare o resultado com a linha do arquivo em `SHA256SUMS`.

- Windows, no PowerShell: `Get-FileHash .\Singular-1.4.0-previa.2-windows-x64.exe`
- macOS: `shasum -a 256 Singular-1.4.0-previa.2-macos-apple-silicon.dmg`
- Linux: `sha256sum -c NOME-DO-ARQUIVO.sha256 (na prévia 3) ou sha256sum --ignore-missing -c SHA256SUMS (na prévia 2)`
