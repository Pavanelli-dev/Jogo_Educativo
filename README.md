# 🚀 Software Quest — Edição Espacial

**Software Quest** é um jogo arcade espacial de desvio e combate a bugs (asteroides) com aprendizado opcional e gamificado de **Engenharia de Software** integrado à jogabilidade.

---

## ✨ Principais Recursos

* **🎮 Arcade Principal (Caça-Bugs):** Enfrente ondas progressivas de asteroides (Normal, Rápido/Hotfix e Crítico/Gigante que se divide ao ser destruído), acumule desvios e ganhe bônus por raspões (*Near-Miss*).
* **📘 Aprendizado como Extra:**
  * **Cápsulas de Conhecimento:** Coletáveis opcionais em voo que liberam Power-Ups (🛡️ Escudo, 🔱 Tiro Triplo, ❄️ Slow-Mo ou 💥 Pulso Refactor) ao responder corretamente a uma pergunta.
  * **Segunda Chance (🔧 Debugar Nave):** Responda a uma questão ao colidir para continuar a partida (1x por rodada).
  * **Aba de Estudo Extra:** Pratique livremente 16 questões sobre *Levantamento de Requisitos* e *Documentação de Software* nos modos Treinamento e Desafio[cite: 1].
* **🏅 Sistema de Conquistas & Progressão:** 17 medalhas divididas entre *Pilotagem & Desvio*, *Aprendizado* e *Progresso*, além de sistema de XP, níveis e salvamento local (`localStorage`)[cite: 1].
* **🔊 Áudio Sintetizado:** Efeitos sonoros gerados em tempo real via Web Audio API, sem arquivos externos.

---

## 🕹️ Como Jogar

### Executar localmente
Não requer instalação ou servidor. Basta abrir o arquivo `software-quest.html` diretamente em qualquer navegador moderno.

### Controles
* **Movimento:** Mouse, toque na tela ou teclado (`WASD` / `Setas`).
* **Atirar:** Clique esquerdo, barra de `Espaço` ou ative o botão **Tiro Automático**.

---

## 🛠️ Tecnologias

* **HTML5 Canvas** (renderização 60 FPS)
* **CSS3** (layout responsivo e suporte a tema escuro)[cite: 1]
* **JavaScript Vanilla** (lógica de jogo, física, persistência em `localStorage` e Web Audio API)
