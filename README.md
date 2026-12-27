# Duodev - Roadmap Full Stack 2027

Aplicação web local para acompanhar uma jornada de aprendizado Full Stack. O mapa, progresso, missães e recompensas são armazenados no navegador; não ha login, backend nem sincronização em nuvem.

## Requisitos

- Node.js 22.5 ou superior
- npm

## Instalação e execução

```powershell
cd C:\Codex\Duodev
npm install
npm run dev
```

Abra o endereço local exibido pelo Vite. Para gerar a versão de produção:

```powershell
npm run build
npm run preview
```

## Recursos incluidos

- Mapa desktop interativo com zoom, pan e centralização; nós não podem ser arrastados.
- Lista vertical independente em telas pequenas.
- Sete etapas com tarefas, tópicos, estimativa, bloqueios e progressão calculada.
- Trilhas Front-end e Back-end independentes após Fundamentos; Integração exige as duas.
- XP sem duplicação, níveis a cada 300 XP, conquistas e missães locais.
- Progresso persistido automaticamente no `localStorage`, com `schemaVersion`.
- Exportação e importação JSON com validação básica; reset com confirmação.
- Navegação por teclado, foco visível e suporte a `prefers-reduced-motion`.

## Dados e limitações

A conclusão é mantida ao desmarcar uma tarefa, mas XP concedido não á retirado; isso evita perda de recompensa já recebida. O percentual geral acompanha os quatro nós base da jornada (Fundamentos, Front-end, Back-end e Integração). Conquistas e sequancia diária são locais; a sequancia não afeta desbloqueios. Os materiais são descritos por tópico e não incluem links externos no MVP.

O backup JSON exporta o estado do usuário. A validao rejeita versães incompatíveis e identificadores desconhecidos. O armazenamento é específico do navegador e da origem usada para abrir a aplicação.

## Tecnologias

React, TypeScript, Vite, Tailwind CSS 4, `@xyflow/react` e `lucide-react`.
