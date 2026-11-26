# Jornada

> **Projeto pessoal de código aberto** — Aplicativo Android desenvolvido em Kotlin e Jetpack Compose para controle de dias trabalhados, ganhos, despesas e cálculo de férias.

## Sobre o App

O **Jornada** ajuda trabalhadores (CLT ou autônomos) a acompanhar sua rotina financeira diária de forma simples e offline:

- **Registro de dias trabalhados**: marque os dias de trabalho e acompanhe quanto cada dia rende (por semana, quinzena ou mês).
- **Controle de despesas**: desconte gastos do salário para visualizar o valor líquido real.
- **Cálculo de férias**: simule férias seguindo a regra CLT ou calcule a reserva ideal para autônomos.
- **Privacidade total**: todos os dados ficam salvos apenas no celular (JSON), com suporte a backup e exportação em CSV.
- **Lembretes**: notificações periódicas configuradas com WorkManager.

## Tecnologias

- **Linguagem:** Kotlin
- **Interface:** Jetpack Compose (Material 3)
- **Persistência:** JSON local + exportação CSV
- **Agendamento:** Android WorkManager
- **SDK:** `compileSdk 36` | `minSdk 26` | `targetSdk 36`

## Como Compilar e Testar

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

## Licença e Créditos

Projeto pessoal de código aberto. Fonte **Plus Jakarta Sans** incluída sob a licença SIL OFL (`licenses/PlusJakartaSans-OFL.txt`).
