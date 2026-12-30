# Instalação e recuperação

Consulte a página de [releases](https://github.com/sudo-apt-install-Steven/singular-distribuicao/releases). Baixe o pacote da plataforma e o arquivo SHA-256 correspondente quando a versão for publicada.

## Linux x86_64
O pacote Workstation reúne o Singular TSK e o AgentOS para computador. Confira a soma com `sha256sum -c NOME-DO-ARQUIVO.sha256` na pasta do download. Extraia o arquivo tar.gz em uma pasta nova e execute o instalador conforme o guia incluído. Em Manutenção, use Atualizar para uma instalação existente. Preserve um backup antes de recuperar ou restaurar uma versão.

## Android
Singular TSK e AgentOS têm APKs separados. Confira o SHA-256 e a origem. Para atualizar, instale por cima da versão existente com a mesma assinatura. Se o Android recusar, preserve seus dados e confira a assinatura antes de qualquer remoção.

## Windows e macOS
A validação nativa dos instaladores permanece pendente nesta versão candidata. Não há instalador público aprovado para essas plataformas.

## UDM
O pacote Linux do gateway inclui a interface e o roteador interno. Consulte as instruções incluídas no pacote. Configure os provedores separadamente. O acesso a APIs externas pode exigir o serviço complementar indicado na documentação da versão.

## Atualização e recuperação
Guarde um backup dos dados antes de atualizar. Use a opção de manutenção da versão instalada para atualizar ou restaurar. Mantenha os serviços locais em 127.0.0.1.
