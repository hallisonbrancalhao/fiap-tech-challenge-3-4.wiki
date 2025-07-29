# Estrutura do Projeto

O projeto segue uma arquitetura baseada em camadas (Clean Architecture) para separar responsabilidades.

```
lib/
├── common/         # Widgets e Blocs comuns e reutilizáveis
├── core/           # Configurações globais e utilitários (ex: DI, rotas)
├── data/           # Camada de dados (repositories, models, data sources)
├── domain/         # Camada de domínio com regras de negócio (entities, usecases)
└── presentation/   # Camada de UI (pages, widgets, Blocs de tela)