# Privacidade no Singular TSK

Versão 1.0, em vigor desde 30 de dezembro de 2026. Faz parte dos [termos de uso](TERMOS.md).

**Em poucas linhas:** o que você faz fica no seu aparelho. Não há propaganda nem venda de dados. Quando você usa um modelo da internet, o pedido vai para a empresa dele. A versão web guarda na nuvem o que você salvar nela.

## Quem responde

O responsável pelo projeto é Steven ([sudo-apt-install-Steven](https://github.com/sudo-apt-install-Steven)). Para pedidos sobre dados pessoais, abra uma [issue](https://github.com/sudo-apt-install-Steven/singular-distribuicao/issues) dizendo apenas que deseja contato sobre privacidade, **sem incluir dados pessoais**, porque issues são públicas.

## No seu aparelho

Conversas, memórias, projetos, ajustes e registros de atividade ficam no aparelho. O autor não recebe cópia e não tem como lê-los.

| Sistema | Onde ficam |
|---|---|
| Linux | `~/.local/share/singular-tsk/data` |
| Windows | `%LOCALAPPDATA%\Singular AI\Data` |
| Android | área privada do aplicativo |

As medições mostradas nas telas de desempenho e atividade são calculadas e guardadas no próprio aparelho.

Chaves de provedores ficam cifradas no cofre do Singular. A chave que abre o cofre fica no chaveiro do sistema: Gerenciador de Credenciais no Windows, Chaves no Mac e Secret Service no Linux. Sem chaveiro, o cofre fica fechado em vez de guardar a chave em texto. Quem usa a sua conta do computador pode ter acesso à pasta de dados: proteja a conta com senha e o disco com criptografia.

## O que sai do aparelho

Somente o necessário para o que você pede ou liga:

- **Modelos da internet:** a mensagem, o trecho da conversa que dá contexto e os arquivos, a voz ou as imagens que você incluir. A empresa escolhida segue a política dela e pode ficar fora do Brasil. Alguns planos gratuitos usam o conteúdo para treinar modelos. Com um modelo local, a conversa não sai.
- **Consultas:** clima, notícias, rádio, música, pesquisa e páginas enviam o termo consultado ao serviço correspondente.
- **Contas que você conecta:** e-mail, agenda, GitHub, casa conectada e outras, dentro da permissão dada.
- **Celular e computador:** a ligação entre seus aparelhos depende de pareamento aceito por você.

Como em qualquer acesso à internet, esses serviços veem o seu endereço IP.

## Microfone, câmera, tela e localização

Só funcionam com a sua permissão no sistema, e você pode retirá-la quando quiser. Cadastro de voz ou rosto, quando existir, é opcional, pede consentimento próprio, fica no aparelho e pode ser apagado. Ele serve para personalizar e não substitui senha.

## Versão web

Para criar conta são tratados o e-mail e os dados de sessão. O que você salva nela, como conversas, projetos e aparelhos vinculados, fica guardado para funcionar entre acessos. Isso é necessário para prestar o serviço que você pediu.

- **Supabase** guarda contas e dados. As regras do banco separam os dados de cada pessoa.
- **Vercel** hospeda a página e registra dados técnicos de acesso, como IP e horário.
- Os dados ficam enquanto a conta existir. Cópias de segurança e registros técnicos podem demorar mais para desaparecer.

Essas empresas podem guardar dados fora do Brasil. Não salve na versão web documentos sigilosos nem dados sensíveis de outras pessoas.

## Downloads

Os instaladores ficam no GitHub, que registra acessos conforme a política dele e mostra ao autor apenas a contagem de downloads.

## Seus direitos

Pela LGPD você pode pedir confirmação, acesso, correção, cópia, exclusão e informação sobre uso dos seus dados, e retirar consentimentos. No aparelho, isso está na sua mão: exporte ou apague pelas telas do programa ou remova a pasta de dados. Na versão web, faça o pedido pelo contato acima. Também é possível reclamar à [ANPD](https://www.gov.br/anpd).

## Crianças e adolescentes

O Singular não é feito para menores de 13 anos. De 13 a 17 anos, só com um responsável acompanhando. Não há propaganda nem perfil para propaganda.

## Apagar tudo

1. Desinstale o Singular.
2. Apague a pasta de dados da tabela acima. No Android, desinstalar já apaga.
3. Revogue, em cada serviço conectado, a chave ou permissão dada ao Singular.

## Mudanças

A data e o número da versão mudam junto com o texto. Mudança importante aparece nas notas da versão.
