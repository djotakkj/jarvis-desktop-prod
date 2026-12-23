# Novidades — Jarvis Desktop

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
