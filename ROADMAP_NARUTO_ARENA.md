# Roadmap inicial — jogo estilo Naruto-Arena / Soul-Arena

Este documento serve como ponto de partida para construir um jogo tático por turnos em navegador, com times de até **3 personagens**, cada personagem com **4 habilidades únicas** (com **custo de energia** e **cooldown**).

## 1) Comece pelo **MVP** (versão mínima jogável)

Objetivo do MVP:
- 2 jogadores (PvP simples, sala privada por código).
- Cada jogador escolhe 3 personagens.
- Cada personagem tem 4 habilidades.
- Sistema de turnos alternados.
- Regras de energia, cooldown e vida.
- Vitória quando o time adversário for derrotado.

Evite no início:
- Ranking complexo, skins, dezenas de personagens, animações avançadas, matchmaking global.

## 2) Defina o núcleo de regras antes do código

### Entidades principais
- **Personagem**: vida máxima, energia atual, status (stun, poison etc.), 4 habilidades.
- **Habilidade**: nome, descrição, custo de energia, cooldown, alvo(s), efeito.
- **Partida**: jogadores, estado do turno, histórico de ações, condição de vitória.

### Loop de turno (simples e robusto)
1. Início do turno: regenera energia (ex.: +1 por personagem vivo).
2. Jogador escolhe ações (1 ação por personagem vivo, por turno).
3. Validação (energia suficiente? cooldown zerado? alvo válido?).
4. Resolução (ordem fixa ou por prioridade).
5. Aplicação de efeitos contínuos e redução de cooldown.
6. Checa fim de jogo.

## 3) Modelo de dados sugerido

Use dados declarativos para facilitar balanceamento.

```json
{
  "id": "naruto_classic",
  "name": "Naruto",
  "hp": 100,
  "energy": 3,
  "skills": [
    {
      "id": "rasengan",
      "name": "Rasengan",
      "cost": 2,
      "cooldown": 2,
      "target": "enemy_single",
      "effect": {
        "type": "damage",
        "value": 35
      }
    }
  ]
}
```

## 4) Arquitetura recomendada

### Front-end
- **React + TypeScript** (rápido para UI de turnos).
- Estado local para interface e estado sincronizado via socket.

### Back-end
- **Node.js + TypeScript**.
- **WebSocket** (Socket.IO ou ws) para ações em tempo real.
- Motor de regras no servidor (autoritativo), nunca no cliente.

### Banco
- PostgreSQL para contas, personagens, histórico.
- Redis opcional para partidas ativas e fila.

## 5) Organização do código (sugestão)

- `apps/web` → interface do jogador.
- `apps/server` → API + websocket.
- `packages/game-engine` → regras puras (sem dependência de rede/UI).

A ideia é manter o **game engine isolado** para testar facilmente.

## 6) Sistema de balanceamento (desde cedo)

- Comece com 9 personagens (3 classes x 3 personagens).
- Crie planilha de balanceamento com:
  - Dano médio por turno.
  - Cura média por turno.
  - Controle (stun/silence) por janela de 3 turnos.
- Faça ajustes pequenos semanais, nunca mudanças gigantes sem dados.

## 7) Segurança e anti-cheat

- Cliente só envia intenção: “usar habilidade X no alvo Y”.
- Servidor valida tudo e gera resultado oficial.
- Assine eventos de partida com ID incremental para evitar replay/desync.

## 8) Plano em 4 semanas (exemplo)

### Semana 1
- Estrutura do projeto.
- Modelo de dados de personagem/habilidade.
- Motor de turno básico (sem interface bonita).

### Semana 2
- UI funcional de batalha.
- Lobby simples (criar/entrar em sala).
- Partida 1v1 completa com 3 personagens.

### Semana 3
- Status effects (veneno, stun, shield).
- Logs de combate.
- Persistência mínima de conta e histórico.

### Semana 4
- Balanceamento inicial.
- Polimento visual básico.
- Testes e deploy beta fechado.

## 9) Testes que você realmente precisa

- Testes unitários no motor de regras:
  - custo de energia,
  - cooldown,
  - validação de alvo,
  - ordem de resolução,
  - condição de vitória.
- Teste de integração do fluxo de turno (ação -> validação -> resolução -> broadcast).

## 10) Primeiro passo prático (hoje)

Se você travou no “por onde começar”, faça exatamente isso:
1. Escreva JSON de 6 personagens (cada um com 4 habilidades).
2. Implemente um simulador de turno no terminal (sem interface).
3. Só depois conecte esse motor ao front-end.

Regra de ouro: **se o motor funcionar sem interface, o resto fica muito mais fácil**.

---

Se quiser, o próximo passo pode ser montar um **MVP técnico detalhado** com stack específica (ex.: Next.js + NestJS + Socket.IO) e estrutura de pastas já pronta para você codar imediatamente.
