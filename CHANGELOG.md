# Novidades — Jarvis Desktop

## v0.1.6

- **Correção crítica de execução de ações por voz e texto:** corrige a incompatibilidade de `thinking_config` no canal de voz em tempo real (`Gemini Live`) que fazia comandos como abrir Spotify, consultar música tocando, capturar tela ou checar métricas do PC responderem *"ocorreu um erro no sistema"*. O raciocínio profundo (`HIGH`) segue ativo sob demanda no Cérebro Profundo (`ask_deep_brain`) e na análise pós-partida.
- **Resposta falada para mídia/Spotify (`now_playing`):** consultas de música tocando e listagem de dispositivos de áudio voltam a responder por voz normalmente, mantendo ações silenciosas apenas para volume/play/pause.
- **Captura correta da Tela 1 e Tela 2 por voz:** aceita o parâmetro `monitor` ao pedir para olhar a tela secundária.
- **Logs locais mais limpos:** remove a repetição de avisos de PostgreSQL desligado a cada 10s no modo local SQLite.

## v0.1.5

- **Nova interface nativa Obsidiana + Jarvis Gold:** layout enxuto em 3 colunas sem poluição visual, núcleo neural 3D interativo, tema padrão *Jarvis Gold* (com opções *Arc* e *Grafite* em **Ajustes → Geral**) e atalhos rápidos (`Ctrl+K`).
- **Faixa de Contexto Ativo + Prévia sob demanda:** exibe a janela em foco no Windows e permite capturar **Tela 1**, **Tela 2**, ler **Clipboard** ou abrir prévia rápida das telas com 1 clique.
- **Rodapé de Telemetria Nativa (26px):** `CPU · RAM · GPU · VRAM` e latência em tempo real na base da janela (clicável para abrir **Ajustes → Sistema**).
- **Overlay Stealth anti-captura (Windows 11):** opção em **Ajustes → Geral** (e `Ctrl+K`) que deixa o overlay visível para você e invisível no Discord, OBS, Meet e capturas de tela.
- **LoL 100% concentrado na aba League + Status Pausado/Ativo:** seletor simplificado na tela inicial (**Pausado** | **Ativo**) e troca automática para a aba **League** assim que uma partida é detectada, com detecção de minimapa (OpenCV), custos reais de itens (Data Dragon `pt_BR`) e atalhos rápidos de partida.
- **Só Jarvis instantâneo + wake-word ONNX local:** liga/desliga o modo "Só Jarvis" ao vivo sem reiniciar o assistente, com detecção local em CPU (`openWakeWord`), earcons sutis e botão de parar fala imediato.
- **Validação ao vivo da chave Gemini, Cérebro Profundo configurável e Diagnóstico `.zip`:** valida a chave antes de salvar na primeira configuração, permite escolher o provedor principal (`Gemini` / `OpenRouter` / `Groq`), opcionalmente desliga WASAPI loopback para economizar CPU, e exporta diagnóstico `.zip` sem chaves.
- **Refatoração completa do motor local:** estrutura modular limpa, menos ferramentas ativas em partida (menor latência), inicialização rápida sem `PostgreSQL` e correções de estabilidade.

## v0.1.4

- **Modo "Só Jarvis" ativado por padrão:** fica em silêncio absoluto e só responde quando você chama **"Jarvis"**, usa Push-to-Talk (`Ctrl+Shift+Espaço`) ou envia mensagem no chat (configurável em **Ajustes → Voz e IA**).
- **Obediência imediata (aceita "não"):** ao recusar qualquer dica ou item de LoL (ex.: *"não quero corta-cura"*), o Jarvis aceita sem discutir e silencia aquele tópico pelo resto da partida (`dismiss_lol_tip`).
- **Fim do spam de Corta-Cura:** só sugere corta-cura após 10 min e quando a cura realmente domina a partida (3+ healers, 2+ após 15 min, ou healer forte feedado). Atrasado em ADC antes de 15 min também não recebe chamada precipitada.
- **Coach mais silencioso e cirúrgico:** padrão inicial em modo **Calmo** (sem falar sozinho à toa); quando você chama `"Jarvis, ..."`, responde em 1–2 frases diretas de alto nível.

## v0.1.3

- **Pensamento no talo (`HIGH`) por padrão:** Gemini Live e raciocínio profundo agora usam nível `HIGH` para análises táticas e macro muito mais inteligentes, com opção de ajustar em **Ajustes → Voz e IA**.
- **Visor mais nítido (`MEDIUM`) e menos cortes falsos (`barge-in LOW`):** leitura mais precisa de minimapa e itens sem interromper sua partida à toa.
- **Cérebro profundo sob demanda (`ask_deep_brain`):** delega análises complexas de macro/build/tela para o roteador pesado (Gemini `HIGH` + OpenRouter/Groq se configurados).
- **Atualizações diretas no app:** verifica, baixa, valida assinatura digital Ed25519, instala e reinicia automaticamente sem precisar baixar o instalador manualmente (botão também disponível em **Ajustes → Diagnóstico**).

## v0.1.2

- **Suporte nativo a Radmin VPN / Hamachi / Tailscale na Party:** o convite agora prioriza automaticamente o IP da VPN (`26.x.x.x` no Radmin VPN) em vez do IP local (`192.168.x.x`), e permite escolher a rede antes de criar a sala.
- **Mensagens de erro visíveis na aba Party** quando a conexão falha (ex.: bloqueio de firewall).

## v0.1.1

- **Correção crítica de inicialização:** corrige falha que fazia o assistente local fechar antes de conectar com a tela na primeira abertura (impedindo de salvar a chave da API).
- **Tela de boas-vindas melhorada:** campo da chave Gemini já fica editável imediatamente e exibe botão **Reconectar** se o assistente local ainda estiver subindo.

## v0.1.0 (Primeira Release)

- **Instalação em 1 clique (sem Admin):** instalador NSIS per-user com daemon já embutido (zero Python/Node/Docker/terminal).
- **Tela de boas-vindas:** pede apenas sua chave gratuita do Google AI Studio na primeira abertura e salva criptografada no cofre DPAPI do Windows.
- **Coach automático de League of Legends:** identifica campeão, modo (Summoner's Rift / ARAM / Arena) e rota automaticamente com base Challenger offline embutida.
- **Visão dual-monitor (Visor) + áudio duplo isolado (MIC vs PC).**
- **Overlay transparente click-through no 2º monitor** com atalhos globais.
- **Party & Amigos:** convites `jrvparty://`, pedidos de amizade mútuos e presença de partida.
- **Integração opcional com Google Workspace** (Agenda, Docs, Drive, Sheets e Gmail) via **Ajustes → Google**.
