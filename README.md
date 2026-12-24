# Jarvis Desktop — Assistente Desktop & Coach de LoL para Windows 11

Baixe, instale e converse — **sem terminal, sem Docker, sem Python e sem editar `.env`**.

---

## Como instalar e usar (3 passos)

1. **Baixe o instalador:** abra a aba **[Releases](../../releases/latest)** e baixe o arquivo **`Jarvis.Desktop_0.1.6_x64-setup.exe`**.
2. **Instale com duplo clique:** a instalação é feita só para o seu usuário Windows (**não pede permissão de administrador** e cria o atalho no menu Iniciar / área de trabalho).
3. **Ative com sua chave Gemini:** na primeira vez que abrir o Jarvis, clique em **"Obter chave grátis no Google AI Studio"**, cole a chave e clique em **"Ativar Jarvis"**.
   - Sua chave fica criptografada no seu próprio Windows (DPAPI) em `%LOCALAPPDATA%\JarvisDesktop\secrets.dat`.

> **Aviso do Windows SmartScreen:** como o instalador ainda não possui certificado digital pago, o Windows pode mostrar *"O Windows protegeu seu computador"*. Clique em **Mais informações → Executar assim mesmo**.

---

## O que vem pronto

- **Voz e Visão em tempo real (2 monitores):** ative ou desligue o **Visor** quando quiser; nunca envia 60 FPS crus.
- **Coach automático de League of Legends (100% seguro / Anti-Cheat Safe):** detecta campeão, rota e modo de jogo automaticamente usando apenas a Live Client Data API oficial da Riot e visão externa. Zero injeção de DLL, zero leitura de memória, zero macros.
- **Áudio duplo isolado:** separa microfone de áudio do PC (Discord/jogo/YouTube) para não disparar comandos falsos.
- **Overlay transparente no 2º monitor:** click-through opcional, atalhos globais e **modo Stealth** anti-captura (invisível em Discord, OBS e Meet no Windows 11).
- **Interface nativa enxuta (Jarvis Gold):** núcleo neural 3D interativo, faixa de contexto ativo com prévia sob demanda das telas e rodapé de telemetria em tempo real.
- **Party & Amigos:** crie uma sala e troque avisos curtos com amigos (somente leitura, sem compartilhar sua tela).
- **Google Workspace opcional:** conecte Agenda, Drive, Docs, Sheets e Gmail direto em **Ajustes → Google**.
- **Funciona sem banco externo:** todos os lembretes, memórias, logs e base do coach ficam salvos localmente no seu PC.

---

## Atalhos globais

| Atalho | Ação |
| :--- | :--- |
| `Ctrl + Shift + M` | Muta / desmuta o microfone |
| `Ctrl + Shift + Espaço` | Push-to-Talk (ouve por 5 segundos) |
| `Ctrl + Shift + O` | Mostra / oculta o overlay no 2º monitor |

---

## Requisitos mínimos

- **Windows 11** (64-bit) com **WebView2** (já vem instalado no Windows 11)
- Microfone e conexão com a internet para a API Gemini
- **Chave gratuita da API Gemini** ([Google AI Studio](https://aistudio.google.com/apikey))

---

## Problemas comuns

- **Jarvis não responde minha voz:** vá em **Ajustes → Geral e overlay** e selecione o microfone físico correto; confira a barra de nível enquanto fala.
- **Quero trocar minha chave Gemini:** abra **Ajustes → Voz e IA**, cole a nova chave e clique em **Salvar e aplicar**.
- **Logs / diagnóstico:** **Ajustes → Diagnóstico** (todas as chaves são mascaradas automaticamente).
- **Desinstalar:** **Configurações do Windows → Aplicativos → Jarvis Desktop → Desinstalar**.
