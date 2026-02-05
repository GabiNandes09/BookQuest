# BookQuest

![Android](https://img.shields.io/badge/Android-29%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4?logo=jetpackcompose&logoColor=white)
![Room](https://img.shields.io/badge/Room-Database-6DB33F)
![Koin](https://img.shields.io/badge/Koin-DI-FC4C02)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-informational)
![Offline First](https://img.shields.io/badge/Offline--First-Yes-blue)

---

## Sobre o projeto

**BookQuest** é um aplicativo Android desenvolvido em **Kotlin**, voltado para a administração de leituras pessoais.  
O app permite acompanhar o progresso de leitura, registrar anotações, organizar livros em estantes e definir metas, tudo de forma **offline-first**, simples e performática.

O projeto surge como resposta direta a problemas encontrados em aplicativos existentes no mercado, especialmente relacionados a instabilidade, má performance e excesso de complexidade.

Inicialmente, o BookQuest é um projeto de uso pessoal, mas com visão clara de evolução para um **produto público** no futuro.

---

## Objetivo

- Oferecer uma experiência de leitura **clean e eficiente**
- Garantir controle total dos dados pelo usuário
- Priorizar performance, estabilidade e usabilidade
- Servir como base sólida para um produto futuro

---

## Público-alvo

- Leitores casuais
- Leitores assíduos
- Usuários que gostam de acompanhar metas e progresso de leitura

---

## Funcionalidades

### Atuais
- Cadastro e gerenciamento de livros
- Controle de página atual
- Anotações e comentários
- Organização por estantes
- Lista de desejos
- Metas de leitura baseadas anos.
- Funcionamento totalmente offline

### Importação de dados
- Importação via CSV
- Dataset utilizado:
  - https://www.kaggle.com/datasets/victorstein/livros-skoob

---

## Roadmap

- Metas de leitura baseadas por páginas.
- Badges de leitura
- Streaks de leitura
- Metas progressivas
- Sincronização em nuvem
- Backup e restauração
- Estatísticas de leitura
- Internacionalização (EN)
- Publicação na Google Play Store
- Integração futura com APIs externas

---

## Arquitetura e Stack

### Tecnologias
- Kotlin
- Jetpack Compose
- Room
- Koin
- Material Design 3

### Arquitetura
- MVVM (Model–View–ViewModel)
- Gerenciamento de estado com StateFlow
- Injeção de dependência com Koin
- Persistência local com Room (com migrations)
- Abordagem offline-first

---

## Requisitos

- Android 10+
- minSdk 29
- Tema único (por enquanto)
- Idioma: Português (pt-BR)

---

## UI / UX

- Design próprio
- Interface baseada em Material 3
- Foco em simplicidade, legibilidade e fluidez
- Estrutura de telas em definição

---

## Qualidade e testes

- Arquitetura preparada para testes unitários
- Separação clara de responsabilidades
- Uso consistente de ViewModels e estado reativo

---

## Status do projeto

**Em desenvolvimento ativo**

O projeto está em evolução contínua e sujeito a ajustes estruturais conforme novas funcionalidades são incorporadas.

---

## Licença

Licença ainda não definida.

---

## Autor

Desenvolvido por **Nandes**  
Desenvolvedor Android (Kotlin | Jetpack Compose)

---
