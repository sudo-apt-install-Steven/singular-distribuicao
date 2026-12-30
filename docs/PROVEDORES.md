# Provedores e modelos

## Configurar
1. Abra Configurações e procure as opções de inteligência ou o Nexus.
2. Selecione o provedor e confira a URL base e o identificador do modelo.
3. Informe a credencial somente no formulário autorizado. Evite copiá-la para arquivos de configuração ou mensagens.
4. Consulte os modelos disponíveis e faça uma pergunta curta para testar. Se a listagem não estiver disponível, informe o identificador aceito pelo provedor quando a interface permitir.

## Modelos locais
Inicie o servidor de inferência no computador e confirme o endereço em loopback. Configure a rota local no Singular ou no UDM. Na Web, vincule o computador para usar o modelo local quando a integração exigir. O navegador não descobre automaticamente servidores privados do computador.

## Rotas e alternativas
O UDM oferece um roteador interno. A disponibilidade de provedores externos depende dos adaptadores configurados. Use as opções de combo e fallback disponíveis no Nexus para definir a ordem das tentativas. Confira o custo e a política de dados de cada destino. Uma alternativa pode receber a mesma solicitação.

## Diagnóstico
Uma falha pode indicar URL incorreta, credencial vencida, modelo indisponível ou cota esgotada. Verifique o estado do serviço e teste uma rota por vez. Compartilhe apenas o código de erro e informações sem segredos.
