# Auditoria do Singular TSK 1.4.0, prévia 2

30 de dezembro de 2026. Revisão `1dc9ebbf51c3`.

**Pode ser distribuída como prévia gratuita. Ainda não é uma versão final.** Instala e abre em Windows, macOS e Linux, e os dois aplicativos rodam em Android. Faltam assinatura de editor, área com conta, conversa falada de ponta a ponta e revisão de alguém de fora.

## Quem auditou

Claude, da Anthropic, nomeado pelo proprietário. O auditor também escreveu partes do produto. Essas partes nunca aparecem como aprovadas: ficam em “funciona, falta outro revisor”. Este parecer não é certificação, não vem de empresa de segurança e não assina no lugar do Codex, do Antigravity ou do proprietário.

## O que rodou

| Sistema | Resultado |
|---|---|
| Linux, Ubuntu 26.04 | Suíte completa sem falha. Pacote montado, instalado, atualizado, reparado, voltado e removido. Ataques do auditor: 24 de 24 recusados. Janela medida no motor WebKit. |
| Windows Server 2025, máquina do GitHub | EXE e MSI: instalar, atualizar da 1.3.9, trocar componentes e remover. Janela aberta, segredo salvo no cofre, dados mantidos. Suíte do serviço: 721 passaram, 41 falharam. Uma era defeito, a da nota do Obsidian, e foi corrigida depois dessa rodada; a suíte inteira não foi repetida. As outras dependem do isolamento e do painel do Linux, conferem permissões no formato do Linux ou tropeçam na limpeza da pasta do próprio teste. |
| macOS 15, Apple Silicon, máquina do GitHub | DMG montado, aplicativo instalado, aberto, trocado por cima e removido. Segredo salvo no cofre, dados mantidos. Suíte do serviço: 747 passaram, 13 falharam. Oito dependem do isolamento e do painel do Linux; as outras, de voz não instalada na máquina e da telemetria do núcleo. |
| macOS 15, Intel, máquina do GitHub | Os mesmos ensaios passaram. Sem pacote público, por causa da biblioteca de criptografia. |
| Android 13, Moto G52 | Singular e AgentOS 3.3.1 instalados por cima e usados em 28 e 29 de dezembro. Não reinstalados nesta auditoria. |

Suítes desta versão: **1096 testes passaram**, 7 pulados, 0 falharam.

## Resultado

| Estado | Requisitos |
|---|---|
| Aprovado | 59 |
| Funciona, falta outro revisor | 36 |
| Parcial | 82 |
| Pendente | 54 |
| Depende do proprietário | 7 |
| **Total** | **238** |

A contagem antiga falava em 1519. As outras 1281 linhas são frases soltas dos pedidos, como “Canvas.” ou “Documentação.”. Elas não dão para testar sozinhas e seguem o estado da frente a que pertencem. Não foram contadas como aprovadas.

## Defeitos encontrados nesta auditoria

- A pergunta da primeira abertura saía esmagada na janela do Linux e do Mac, com o botão quase escondido. A prévia 1 do Linux tem esse defeito.
- O serviço não iniciava no Windows, por depender de um módulo que só existe em Linux e Mac.
- Em Windows e Mac o cofre abria travado, porque só conhecia o chaveiro do Linux. Ninguém conseguiria salvar a chave de um provedor. Agora usa o Gerenciador de Credenciais e as Chaves do Mac.
- No Windows, o cofre de chaves usava uma conferência de permissões do Linux. Agora só a sua conta e o sistema têm acesso, conferido a cada abertura.
- Faltava a base de fusos horários no Windows, e tarefas agendadas por cidade eram recusadas.
- No Mac, a janela só abriria na versão mais nova do macOS, apesar de o pacote anunciar o 13.
- No Windows, trocar o texto de uma nota do Obsidian era recusado como conflito.
- Quem tem Git LFS instalado era recusado na área de código.
- A primeira abertura gravava cada habilidade separadamente e demorava, sobretudo no Windows.
- O instalador do Windows não compilava por causa de um acento em campo interno.
- Três nomes de arquivo iguais, a não ser pelas maiúsculas, quebravam a montagem em Windows e Mac.
- O núcleo Rust parava fora do Linux ao medir desempenho.
- O serviço local não enviava política de conteúdo ao navegador.
- No UDM, um texto escrito enquanto a nota era excluída se perdia, e as datas usavam sempre o fuso de Porto Velho.

Ainda abertos:

- Windows e macOS avisam que o editor não é conhecido.
- Executar código isolado só funciona no Linux. Nos outros sistemas o Singular recusa em vez de rodar sem proteção.
- O painel do computador, com processos e rede, só funciona no Linux.
- Mac com processador Intel não recebe pacote: a biblioteca de criptografia atual não existe para ele.
- A política de conteúdo do serviço local ainda não restringe scripts, porque as prévias de página dependem deles.
- A atualização é manual.

## Depende do proprietário (7)

| Item | Provado | Falta |
|---|---|---|
| Singular trust e certificações (F43, ecossistema) | Somas e assinatura interna; nada anunciado como certificado | Certificado do Windows, conta Apple |
| Certificados (F60-certs, linux) | Somas SHA-256 publicadas | Decidir se haverá chave pública de assinatura |
| Certificados (F60-certs, windows) | Nada nesta versão | Certificado de editor do Windows; conta de desenvolvedor da Apple |
| Certificados (F60-certs, macos) | Nada nesta versão | Certificado de editor do Windows; conta de desenvolvedor da Apple |
| Certificados (F60-certs, android) | Certificado próprio, o mesmo entre versões | Conta da Play Store, se quiser publicar lá |
| Assinaturas (F60-signatures, windows) | O instalador avisa e a documentação explica | Assinar com o certificado |
| Assinaturas (F60-signatures, macos) | Selo local de integridade, sem identidade de editor | Assinar e passar pela verificação da Apple |

## Pendente (54)

| Item | Provado | Falta |
|---|---|---|
| Singular game intelligence (F57, ecossistema) | Laboratório próprio com regras locais | Minecraft: não ensaiado |
| Live (C09, web-local) | Caminho de áudio e retomada testados | Conversa falada de ponta a ponta nesta versão |
| Live (C09, linux) | Caminho de áudio e retomada testados | Conversa falada de ponta a ponta nesta versão |
| Live (C09, android) | Caminho de áudio e retomada testados | Conversa falada de ponta a ponta nesta versão |
| Presence (C11, web-local) | Regras de consentimento | Câmera e pessoas reais |
| Presence (C11, android) | Regras de consentimento | Câmera e pessoas reais |
| Minecraft (C15, android) | Nada nesta versão | Minecraft não ensaiado |
| Aplicativos reais (F60-apps, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Aplicativos reais (F60-apps, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Rollback (F60-rollback, windows) | Nada nesta versão | Voltar da 1.4.0 para a anterior |
| Rollback (F60-rollback, macos) | Nada nesta versão | Voltar da 1.4.0 para a anterior |
| Nexus (F60-nexus, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Nexus (F60-nexus, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Combos (F60-combos, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Combos (F60-combos, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Fallbacks (F60-fallback, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Fallbacks (F60-fallback, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Voz (F60-voice, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Voz (F60-voice, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Voz (F60-voice, windows) | Nada nesta versão | Ouvir nestes sistemas |
| Voz (F60-voice, macos) | Nada nesta versão | Ouvir nestes sistemas |
| Live (F60-live, web-local) | Nada nesta versão | Conversa falada de ponta a ponta |
| Live (F60-live, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Live (F60-live, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Live (F60-live, linux) | Nada nesta versão | Conversa falada de ponta a ponta com uma pessoa |
| Live (F60-live, windows) | Nada nesta versão | Conversa falada de ponta a ponta com uma pessoa |
| Live (F60-live, macos) | Nada nesta versão | Conversa falada de ponta a ponta com uma pessoa |
| Live (F60-live, android) | Nada nesta versão | Conversa falada de ponta a ponta com uma pessoa |
| Computer Use (F60-computer, windows) | Nada nesta versão | Controle do computador nestes sistemas |
| Computer Use (F60-computer, macos) | Nada nesta versão | Controle do computador nestes sistemas |
| Designer (F60-designer, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Designer (F60-designer, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Arquivos (F60-files, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Arquivos (F60-files, web-hybrid) | Nada nesta versão | Depende da área com conta |
| AgentOS (F60-agentos, windows) | Nada nesta versão | Painel do aparelho nestes sistemas |
| AgentOS (F60-agentos, macos) | Nada nesta versão | Painel do aparelho nestes sistemas |
| Login (F60-auth-login, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| Cadastro (F60-auth-signup, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| Confirmação de e-mail (F60-auth-email, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| Recuperação de conta (F60-auth-recovery, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| OAuth (F60-auth-oauth, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| Sessões (F60-auth-sessions, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| Revogação (F60-auth-revocation, web-cloud) | Só testes automáticos | Publicar a área com conta e ensaiar com contas reais |
| Isolamento RLS com contas comuns (F60-rls, web-cloud) | Regras testadas em banco local | Duas contas comuns no banco de produção |
| Web Local, Cloud e Hybrid com sincronização autorizada (F60-hybrid, web-cloud) | Nada nesta versão | A área com conta não está publicada nesta prévia |
| Web Local, Cloud e Hybrid com sincronização autorizada (F60-hybrid, web-hybrid) | Nada nesta versão | Depende da área com conta |
| Inventariar e consolidar serviços duplicados (F60-consolidation, ecossistema) | Nada nesta versão | Inventário de serviços duplicados não refeito |
| Otimizar a comunicação entre serviços e medir o efeito sob carga (F60-communication, ecossistema) | Nada nesta versão | Medição sob carga |
| Verificar Cloudflare (F60-infra-cloudflare, ecossistema) | Nada nesta versão | Não é usado por esta versão |
| Determinar necessidade de Netlify e registrar verificação (F60-infra-netlify, ecossistema) | Nada nesta versão | Não é usado por esta versão |
| Verificar Tailscale (F60-infra-tailscale, ecossistema) | Nada nesta versão | Rede desligada por decisão do proprietário |
| Verificar Singular Node (F60-infra-node, ecossistema) | Nada nesta versão | Não ensaiado nesta versão |
| Desinstalação (F60-uninstall, android) | Nada nesta versão | Não testado, para não apagar os dados do celular do proprietário |
| Rollback (F60-rollback, android) | Nada nesta versão | O Android recusa versão menor por cima; exige desinstalar |

## Parcial (82)

| Item | Provado | Falta |
|---|---|---|
| Udm universal 3.0: produto independente (F03, ecossistema) | UDM roda sozinho, com e sem Obsidian | Pacote próprio instalável; comparação com o Obsidian |
| Udm memory architect (F04, ecossistema) | Relações reais criadas, editadas e removidas | Bases grandes com pessoas usando |
| Udm knowledge universe (F05, ecossistema) | Grafo e quadro com alternativa leve | Medição em celular fraco |
| Udm quick capture, inbox e smart collections (F06, ecossistema) | Captura, caixa de entrada e coleções | Compartilhar a partir de outros aplicativos em cada sistema |
| Compatibilidade com ias gratuitas (F12, ecossistema) | Pacotes em partes numeradas, Markdown e TXT | Leitura real em cada IA gratuita citada |
| Singular identity e household (F17, ecossistema) | Perfis separados e espaços compartilhados | Uso real por uma família; revisão jurídica sobre menores |
| Singular presence, face, voz e câmeras (F18, ecossistema) | Consentimento, perfil neutro e nada enviado para fora | Reconhecimento com pessoas e câmeras reais |
| Singular adaptive intelligence (F19, ecossistema) | Adapta por retorno positivo e negativo, com reversão | Prova de que as respostas melhoram para pessoas |
| Udm learning engine e local ai (F23, ecossistema) | Regras locais, modelos e coleções | Aplicativos de terceiros consultando de verdade |
| Udm turbo e rust core (F24, ecossistema) | Núcleo Rust em uso, fila recuperável e índice incremental | Medições repetidas nesta versão com 1 milhão de registros |
| Udm runtime, mcp e skills (F25, ecossistema) | Protocolo MCP e permissões separadas | Uso real em cada agente citado |
| Singular response composer e capability engine (F26, ecossistema) | Arquivos existem de verdade e código roda isolado | PDF, DOCX e XLSX abertos em cada programa; modelos sem suporte nativo, um a um |
| Nexus universal, combos e fallbacks (F27, ecossistema) | Troca de provedor, limites e nenhuma repetição de ação com efeito | Sincronizar com cada roteador externo citado, em uso |
| Singular voice, live e home universal (F28, ecossistema) | Voz, conversa ao vivo no servidor e casa conectada por simulador | Conversa por voz de ponta a ponta nesta versão e aparelhos reais de casa |
| Singular continuity e sincronização multiusuário (F29, ecossistema) | Conversas locais por padrão, pareamento e fila cifrada | Celular e PC com esta versão publicada |
| Benchmark lab, model arena e agent arena (F33, ecossistema) | Comparações registradas com entradas e saídas | Rodada com modelos pagos, que custa dinheiro |
| Singular universal sdk (F34, ecossistema) | Contratos REST e núcleo conferidos | Exemplos em TypeScript e Android |
| Singular performance engine (F36, ecossistema) | Perfis e medições no aparelho | Comparação antes e depois nesta versão |
| Singular portable e self-hosted (F37, ecossistema) | Funciona sem nuvem | Pacote portátil |
| Singular recovery, rescue e doctor (F39, ecossistema) | Cópias conferidas e recuperação sem apagar dados | Resgate independente da interface, ensaiado com instalação quebrada em cada sistema |
| Singular updater (F40, ecossistema) | Recusa versão antiga e pacote adulterado | Atualização pela internet: hoje é manual |
| Singular compatibility lab (F42, ecossistema) | Linux, Windows, macOS e Moto G52 | Firefox, Safari, outras distribuições e outros celulares |
| Singular release factory (F44, ecossistema) | Fluxos nas três plataformas | Pacote idêntico em duas montagens; assinatura |
| Singular control center e infraestrutura (F45, ecossistema) | Painel mostra estado real; HTTPS e cabeçalhos da página conferidos | Banco e login de produção nesta versão |
| Singular guardian e segurança profunda (F46, ecossistema) | Ataques do auditor recusados; dependências sem falha conhecida, salvo a do Mac Intel | Teste de invasão por empresa externa; a cryptography do Mac Intel tem falhas conhecidas |
| Singular compliance engine (F47, ecossistema) | Registro de fontes; licença, termos e privacidade publicados | Advogado; contato formal de privacidade |
| Auditoria global da ideia original (F50, ecossistema) | Esta auditoria compara a versão com o pedido original | Conferir uma a uma as 1281 frases soltas |
| Singular creative intelligence (F51, ecossistema) | Marca e página completas, sem corte | Julgamento de qualidade pelo proprietário |
| Default skills e anti-ai slop engine (F52, ecossistema) | Habilidades escolhidas por pedido, editáveis | Medir o ganho em modelos fracos |
| Singular brand studio, web studio e artifact continuity (F53, ecossistema) | Marca em SVG e exportação sem gerador de imagem | PDF e PNG em todos os casos |
| Singular internet engine (F54, ecossistema) | Pesquisa com fonte; página não dá ordens | Sites com login do usuário e cada motor de busca citado |
| Singular computer use universal (F55, ecossistema) | Controle autorizado no Linux | Windows e macOS sem ensaio de controle |
| Singular vision stream e realtime perception (F56, ecossistema) | Quadros por mudança, regiões e pausa | Sessão longa real nesta versão |
| Inteligência de produção, hardening e final release (F60, ecossistema) | Lote pronto para prévia | Versão final depende dos itens abertos |
| Marca núcleo (C01, web-local) | Entrega a marca em SVG | Aprovação de gosto do proprietário |
| Marca núcleo (C01, linux) | Entrega a marca em SVG | Aprovação de gosto do proprietário |
| Página de doces (C02, web-local) | Entrega a página inteira | Aprovação de gosto do proprietário |
| Página de doces (C02, linux) | Entrega a página inteira | Aprovação de gosto do proprietário |
| Modelo local ou gratuito (C04, web-local) | Modelo local e gratuito escolhidos sem conta | Qualidade com pessoas |
| Multiusuário (C10, web-cloud) | Regras do banco separam duas contas em ambiente descartável | Duas contas reais em produção |
| Computer use (C12, linux) | Ações com confirmação | Tarefa real completa nesta versão |
| Vision stream (C13, linux) | Percepção por mudanças | Sessão longa real |
| Android (C14, android) | Instalado e aberto no Moto G52 | Reinstalação limpa e pareamento novo |
| Home (C16, web-local) | Aciona casa simulada com confirmação | Aparelhos reais |
| Setup (C20, linux) | Nada nesta versão | Conta nova real |
| Setup (C20, windows) | Nada nesta versão | Conta nova real |
| Setup (C20, macos) | Nada nesta versão | Conta nova real |
| Setup (C20, android) | Nada nesta versão | Conta nova real |
| Setup (C20, udm) | Nada nesta versão | Conta nova real |
| Publicação (C22, web-cloud) | Página e pacotes públicos conferidos sem login | Parte com conta não está publicada |
| Publicação (C22, infraestrutura) | Publicado e conferido | Assinatura e versão final |
| Atualização (F60-update, macos) | Aplicativo trocado por cima no macOS 15, dados e cofre mantidos | Trocar entre duas versões diferentes |
| Backups (F60-backup, windows) | Mesmo código, exercitado pela suíte neste sistema | Cópia e volta pela janela instalada |
| Backups (F60-backup, macos) | Mesmo código, exercitado pela suíte neste sistema | Cópia e volta pela janela instalada |
| Skills (F60-skills, ecossistema) | Execução isolada no Linux | Windows e macOS usam as habilidades só como guia |
| Nexus (F60-nexus, windows) | Suíte exercitada neste sistema | Uso com provedor real pela janela instalada |
| Nexus (F60-nexus, macos) | Suíte exercitada neste sistema | Uso com provedor real pela janela instalada |
| Combos (F60-combos, windows) | Suíte exercitada neste sistema | Uso com provedor real pela janela instalada |
| Combos (F60-combos, macos) | Suíte exercitada neste sistema | Uso com provedor real pela janela instalada |
| Fallbacks (F60-fallback, windows) | Suíte exercitada neste sistema | Uso com provedor real pela janela instalada |
| Fallbacks (F60-fallback, macos) | Suíte exercitada neste sistema | Uso com provedor real pela janela instalada |
| Voz (F60-voice, web-local) | Voz local e do provedor | Ouvir e aprovar nesta versão |
| Voz (F60-voice, linux) | Fala local e do provedor | Ouvir e aprovar nesta versão |
| Voz (F60-voice, android) | Leitura em voz alta no Moto G52 | Conversa por voz no AgentOS |
| Computer Use (F60-computer, linux) | Ver a tela e propor ações, com autorização | Controle em aplicativos variados |
| Computer Use (F60-computer, android) | Pela ponte autorizada, com fila de uso do aparelho | Uso por uma pessoa |
| Designer (F60-designer, windows) | A mesma interface abre na janela | Criar e exportar nestes sistemas |
| Designer (F60-designer, macos) | A mesma interface abre na janela | Criar e exportar nestes sistemas |
| Arquivos (F60-files, windows) | Suíte exercitada neste sistema | Criar e abrir pela janela instalada |
| Arquivos (F60-files, macos) | Suíte exercitada neste sistema | Criar e abrir pela janela instalada |
| AgentOS (F60-agentos, linux) | Painel e estado do aparelho no computador | Uso com outros aparelhos |
| Home (F60-home, ecossistema) | Casa simulada | Aparelhos reais |
| Site público (F60-site, web-local) | A página pública funciona sem conta | Ligação da página com o computador |
| Site público (F60-site, web-hybrid) | A página pública funciona sem conta | Ligação da página com o computador |
| Assinaturas (F60-signatures, linux) | Somas publicadas | Assinatura verificável do pacote |
| Otimizar processamento, concorrência e memória com medições comparáveis (F60-processing, ecossistema) | Limites de concorrência | Medição comparável nesta versão |
| Otimizar índices, streaming, IPC, filas e cache com medições comparáveis (F60-data-path, ecossistema) | Índice incremental | Medição comparável nesta versão |
| Verificar Supabase e isolamento de dados (F60-infra-supabase, ecossistema) | Separação de contas em ambiente descartável | Produção com duas contas |
| Preparar e validar ambientes de desenvolvimento, staging e produção (F60-environments, ecossistema) | Desenvolvimento e publicação separados | Ambiente de homologação permanente |
| Validar segurança do release (F60-release-security, ecossistema) | Somas, dependências e varredura de segredos | Assinatura de editor |
| Reexecutar a frente 60 inteira ao fim da campanha, com evidências atuais e revisão independente (F60-final-audit, ecossistema) | Este parecer | Segundo revisor independente |
| Backups (F60-backup, android) | Exportar e importar no app | Troca de celular |

## Funciona, falta outro revisor (36)

| Item | Provado | Falta |
|---|---|---|
| Singular design system absolute (F01, ecossistema) | Temas, letra e ícones próprios em uso; conferências de tela sem falha | Aprovação de gosto do proprietário e revisor de fora |
| Singular ai, agentos e experience packs (F02, ecossistema) | Modos, barra lateral, doca e pacotes funcionam no Chrome em 390, 768 e 1280 | Firefox e Safari; revisor de fora |
| Singular first run e auto configuration (F20, ecossistema) | Pula, salva e retoma; detecta instalações existentes | Revisor de fora |
| Singular setup premium (F41, ecossistema) | Assistente instala, repara, remove e volta versão no Linux e no Windows | Revisor de fora; pacote portátil |
| Documentação, site público e transparência (F49, ecossistema) | Site, guia, notas e repositório no ar | Revisor de fora |
| Singular android control e agentos absolute (F58, ecossistema) | AgentOS 3.3.1 instalado no Moto G52 | Conversa por voz nesta versão; outro celular; revisor de fora |
| Singular workspaces e personalization absolute (F59, ecossistema) | Ajustes aplicam, persistem, exportam e voltam | Revisor de fora |
| Personalização (C18, web-local) | Ajustes aplicam e persistem | Revisor de fora |
| Personalização (C18, linux) | Ajustes aplicam e persistem | Revisor de fora |
| Personalização (C18, android) | Ajustes aplicam e persistem | Revisor de fora |
| Aplicativos reais (F60-apps, linux) | Janela própria, serviço e terminal | Revisor de fora |
| Aplicativos reais (F60-apps, windows) | Janela aberta no Windows Server 2025; segunda abertura reaproveita; fechar encerra o serviço | Revisor de fora; Windows 11 |
| Aplicativos reais (F60-apps, macos) | Janela aberta no macOS 15 | Revisor de fora |
| Instalação (F60-install, linux) | Assistente instalou no Ubuntu 26.04 | Revisor de fora; outras distribuições |
| Instalação (F60-install, windows) | EXE e MSI instalados no Windows Server 2025, com seleção de componentes, atalho e janela aberta | Revisor de fora; Windows 11 de uma pessoa |
| Instalação (F60-install, macos) | DMG montado, copiado para Aplicativos e aberto em Macs com chip Apple e Intel | Revisor de fora; abertura com a trava do macOS ligada |
| Atualização (F60-update, linux) | Atualização e reparo pelo assistente, dados mantidos | Revisor de fora; atualização pela internet |
| Atualização (F60-update, windows) | 1.3.9 para 1.4.0 pelo EXE e pelo MSI, em três combinações de componentes | Revisor de fora; atualização pela internet |
| Desinstalação (F60-uninstall, linux) | Removido pelo assistente; conversas ficam | Revisor de fora |
| Desinstalação (F60-uninstall, windows) | Removido sem sobras do programa; conversas ficam | Revisor de fora |
| Desinstalação (F60-uninstall, macos) | Aplicativo removido no macOS 15; conversas ficam | Revisor de fora |
| Rollback (F60-rollback, linux) | Voltou à versão anterior pelo assistente | Revisor de fora |
| Designer (F60-designer, web-local) | Cria e exporta | Revisor de fora |
| Designer (F60-designer, linux) | Cria e exporta | Revisor de fora |
| AgentOS (F60-agentos, android) | Aplicativo 3.3.1 em uso no Moto G52 | Revisor de fora; conversa por voz |
| Android (F60-android, android) | Singular e AgentOS no Moto G52, Android 13 | Revisor de fora; outros celulares |
| Documentação (F60-docs, ecossistema) | Guia, instalação, termos, privacidade e notas publicados | Revisor de fora |
| Site público (F60-site, web-cloud) | Página no ar por HTTPS, conferida em três larguras e sem falha automática de acessibilidade | Revisor de fora |
| Assinaturas (F60-signatures, android) | APKs assinados com a chave do projeto | Revisor de fora |
| Releases (F60-releases, linux) | Publicados como prévia, com somas e download sem login | Revisor de fora |
| Releases (F60-releases, windows) | Publicados como prévia, com somas e download sem login | Revisor de fora |
| Releases (F60-releases, macos) | Publicados como prévia, com somas e download sem login | Revisor de fora |
| Releases (F60-releases, android) | Publicados como prévia, com somas e download sem login | Revisor de fora |
| Instalação (F60-install, android) | Os dois apps 3.3.1 instalados no Moto G52 | Revisor de fora; outros celulares |
| Atualização (F60-update, android) | Instalado por cima no Moto G52, dados mantidos | Revisor de fora |
| Aplicativos reais no Android (F60-apps, android) | Dois aplicativos no Moto G52 | Revisor de fora |

## Aprovado (59)

| Item | Provado | Falta |
|---|---|---|
| Udm memory timeline e personal archive (F07, ecossistema) | Linha do tempo, filtros, retenção e exclusão | Nada |
| Udm time machine e semantic diff (F08, ecossistema) | Versões, comparação e restauração sem ressuscitar o que foi excluído | Nada |
| Udm memory health e inspector (F09, ecossistema) | Inspeção e propostas de correção com revisão | Nada |
| Udm dreaming e evolução de memória (F10, ecossistema) | Aprende só do que foi autorizado e não troca fato confirmado por suposição | Nada |
| Udm context exporter e udmp (F11, ecossistema) | Pacotes com manifesto, soma, prévia e limpeza de segredos | Nada |
| Udm bridge e universal import (F13, ecossistema) | Importação com simulação, sem repetição e com barreira contra ZIP malicioso e fuga de pasta | Nada |
| Udm delta packs e memory exchange (F14, ecossistema) | Só as mudanças viajam, com base e somas conferidas | Nada |
| Udm project passport e agent passport (F15, ecossistema) | Passaportes não transferem permissão | Nada |
| Udm dna e singular dna (F16, ecossistema) | Preferências por pessoa, projeto e modo, editáveis e apagáveis | Nada |
| Udm context compiler e memory lens (F21, ecossistema) | Seleciona contexto por tarefa sem carregar tudo | Nada |
| Udm memory firewall, vault e collaboration (F22, ecossistema) | Acesso por pessoa, projeto e agente; nota não amplia permissão | Nada |
| Singular agent relay (F30, ecossistema) | Passagem de trabalho com tarefa, permissões e provas | Nada |
| Singular goal engine e evidence engine (F31, ecossistema) | Concluído exige prova ligada | Nada |
| Singular context economy e intelligence escalation (F32, ecossistema) | Perfis de economia, qualidade e privacidade respeitados | Nada |
| Singular plugin studio e capability marketplace (F35, ecossistema) | Instalar, desativar e remover com licença, soma e permissão | Nada |
| Singular migration wizard (F38, ecossistema) | Leva dados e pede as chaves de novo | Nada |
| Singular intelligent merge 2.0 (F48, ecossistema) | Junta em área isolada e preserva os dois lados | Nada |
| Resposta cortada (C03, web-local) | Resposta cortada continua de onde parou | Nada |
| Internet (C05, web-local) | Pesquisa com fontes conferíveis | Nada |
| Arquivos (C06, web-local) | Cria, abre, edita e exporta arquivos reais | Nada |
| Arquivos (C06, linux) | Cria, abre, edita e exporta arquivos reais | Nada |
| Udm (C07, udm) | Memória entra, é encontrada, corrigida e apagada | Nada |
| Fallback (C08, web-local) | Provedor cai e a conversa segue | Nada |
| Organização (C17, web-local) | Fixar, mover, arquivar, buscar e excluir | Nada |
| Organização (C17, web-cloud) | Fixar, mover, arquivar, buscar e excluir | Nada |
| Offline (C19, web-local) | Continua sem internet e retoma | Nada |
| Offline (C19, linux) | Continua sem internet e retoma | Nada |
| Segurança (C21, web-local) | Ataques do auditor recusados | Nada |
| Segurança (C21, web-cloud) | Ataques do auditor recusados | Nada |
| Segurança (C21, linux) | Ataques do auditor recusados | Nada |
| Segurança (C21, android) | Ataques do auditor recusados | Nada |
| Retomada humana (C23, ecossistema) | Trabalho retomado por outra pessoa ou agente | Nada |
| Revisão cruzada (C24, ecossistema) | Codex, Antigravity e Claude revisaram partes uns dos outros | Nada |
| Aplicativos reais (F60-apps, web-local) | Interface aberta e usada no Chrome | Nada |
| Backups (F60-backup, linux) | Cópia criada, conferida e recuperada | Nada |
| Udm (F60-udm, ecossistema) | UDM exercitado | Nada |
| Mcp (F60-mcp, ecossistema) | Processo MCP real com permissões | Nada |
| Nexus (F60-nexus, web-local) | Roteador com troca de provedor | Nada |
| Nexus (F60-nexus, linux) | Troca de provedor com limites, sem repetir ação com efeito | Nada |
| Combos (F60-combos, web-local) | Combinações com limites | Nada |
| Combos (F60-combos, linux) | Troca de provedor com limites, sem repetir ação com efeito | Nada |
| Fallbacks (F60-fallback, web-local) | Troca quando o provedor cai | Nada |
| Fallbacks (F60-fallback, linux) | Troca de provedor com limites, sem repetir ação com efeito | Nada |
| Internet (F60-internet, ecossistema) | Pesquisa e download com barreiras | Nada |
| Arquivos (F60-files, web-local) | Cria, abre e exporta | Nada |
| Arquivos (F60-files, linux) | Arquivos criados, abertos e exportados | Nada |
| Sincronização (F60-sync, ecossistema) | Fila, conflito e revogação | Nada |
| Permissões (F60-permissions, ecossistema) | Sessão, origem e destino exigidos | Nada |
| Ci/cd (F60-ci, infraestrutura) | Fluxos rodaram nas máquinas reais | Nada |
| Web Local, Cloud e Hybrid com sincronização autorizada (F60-hybrid, web-local) | Funciona local; sincronizar exige autorização | Nada |
| Preservar baseline utilizável e testar recuperação (F60-baseline, ecossistema) | Pontos de volta e a prévia anterior continuam disponíveis | Nada |
| Auditar aplicações, serviços, bancos, contratos e integrações (F60-engineering, ecossistema) | Serviços, banco, contratos e pacotes exercitados; suítes completas nesta versão | Nada |
| Identificar e registrar os bloqueios de produção (F60-blockers, ecossistema) | Bloqueios listados neste parecer | Nada |
| Aperfeiçoar o backend Rust-first com mudanças integradas e validação em execução (F60-rust, ecossistema) | Núcleo compilado, testado e em uso em Linux, Windows e macOS | Nada |
| Verificar Vercel e ambiente de publicação (F60-infra-vercel, ecossistema) | Página pública, HTTPS e cabeçalhos conferidos sem login | Nada |
| Verificar GitHub e CI (F60-infra-github, ecossistema) | Windows e Macs do GitHub executaram os pacotes; três fluxos inválidos foram corrigidos | Nada |
| Validar conversas e memórias locais por padrão (F60-local-default, ecossistema) | Instalado, escuta só em 127.0.0.1 e guarda tudo no aparelho | Nada |
| Validar autorização explícita da sincronização (F60-sync-consent, ecossistema) | Nada sincroniza sem autorização | Nada |
| Validar separação entre autenticação Singular e provedores (F60-auth-separation, ecossistema) | Conta do Singular não vale como conta de provedor | Nada |
