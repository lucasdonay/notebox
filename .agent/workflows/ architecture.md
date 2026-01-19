---
description: description: Diretrizes de arquitetura Flutter do projeto NoteBox
---

# Arquitetura NoteBox

Consulte sempre os arquivos de referência:
- `docs/flutter_architecture.md` - Visão geral da arquitetura
- `docs/ai-notes.md` - Notas para agentes de IA

## Camadas e AGENTS.md

Cada camada possui um `AGENTS.md` com regras específicas:

| Camada | Arquivo | Responsabilidade |
|--------|---------|------------------|
| Config | `app/lib/config/AGENTS.md` | Injeção de dependências |
| Routing | `app/lib/routing/AGENTS.md` | Navegação com go_router |
| UI | `app/lib/ui/AGENTS.md` | Interface do usuário |
| Domain | `app/lib/domain/AGENTS.md` | Contratos, entidades, DTOs |
| Data | `app/lib/data/AGENTS.md` | Repositories (SSoT), Services |
| Utils | `app/lib/utils/AGENTS.md` | Utilitários genéricos |

## Regras Principais

1. **ViewModelProvider**: Toda página deve ser envolvida por `ViewModelProvider<T>` no router
2. **SSoT**: Repository é a única fonte de verdade para dados
3. **Sufixos obrigatórios**: `_page.dart`, `_viewmodel.dart`, `_state.dart`
4. **Estrutura de feature**: Criar pastas `states/`, `viewmodels/`, `widgets/`
5. **Injeção**: Registrar dependências em `config/dependencies.dart`
6. **UseCases**: Usar apenas para lógica complexa com múltiplos Repositories/Services
7. **Widgets auxiliares**: Usar Widgets Privados, nunca métodos
8. **Estados**: Usar `sealed class` para definir estados do ViewModel

## Fluxo de Dados

```
UI (Page) → ViewModel → Repository (SSoT) → DataSource
```

## Ao criar novas features

1. Criar página: `ui/feature/feature_page.dart`
2. Criar state: `ui/feature/states/feature_state.dart`
3. Criar viewmodel: `ui/feature/viewmodels/feature_viewmodel.dart`
4. Registrar viewmodel em `config/dependencies.dart`
5. Adicionar rota em `routing/router.dart` com `ViewModelProvider`
6. Adicionar path em `routing/routes.dart`
