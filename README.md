# Duodev � Roadmap Full Stack 2027

Aplica��o web local para acompanhar uma jornada de aprendizado Full Stack. O mapa, progresso, miss�es e recompensas s�o armazenados no navegador; n�o h� login, backend nem sincroniza��o em nuvem.

## Requisitos

- Node.js 22.5 ou superior
- npm

## Instala��o e execu��o

```powershell
cd C:\Codex\Duodev
npm install
npm run dev
```

Abra o endere�o local exibido pelo Vite. Para gerar a vers�o de produ��o:

```powershell
npm run build
npm run preview
```

## Recursos inclu�dos

- Mapa desktop interativo com zoom, pan e centraliza��o; n�s n�o podem ser arrastados.
- Lista vertical independente em telas pequenas.
- Sete etapas com tarefas, t�picos, estimativa, bloqueios e progress�o calculada.
- Trilhas Front-end e Back-end independentes ap�s Fundamentos; Integra��o exige as duas.
- XP sem duplica��o, n�veis a cada 300 XP, conquistas e miss�es locais.
- Progresso persistido automaticamente no `localStorage`, com `schemaVersion`.
- Exporta��o e importa��o JSON com valida��o b�sica; reset com confirma��o.
- Navega��o por teclado, foco vis�vel e suporte a `prefers-reduced-motion`.

## Dados e limita��es

A conclus�o � mantida ao desmarcar uma tarefa, mas XP concedido n�o � retirado; isso evita perda de recompensa j� recebida. O percentual geral acompanha os quatro n�s base da jornada (Fundamentos, Front-end, Back-end e Integra��o). Conquistas e sequ�ncia di�ria s�o locais; a sequ�ncia n�o afeta desbloqueios. Os materiais s�o descritos por t�pico e n�o incluem links externos no MVP.

O backup JSON exporta o estado do usu�rio. A valida��o rejeita vers�es incompat�veis e identificadores desconhecidos. O armazenamento � espec�fico do navegador e da origem usada para abrir a aplica��o.

## Tecnologias

React, TypeScript, Vite, Tailwind CSS 4, `@xyflow/react` e `lucide-react`.
