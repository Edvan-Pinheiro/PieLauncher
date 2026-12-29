<p align="center">
  <img src="./docs/assets/banner_hero_1600x900.png" alt="PieLauncher Banner Oficial" width="100%" />
</p>

<p align="center">
  <img src="./docs/assets/icone_512.png" alt="Icone PieLauncher" width="96" />
</p>

# PieLauncher (Edicao Customizada)

<p align="left">
  <img src="https://img.shields.io/badge/Plataforma-Android%20(Java)-10B981?style=flat-square" alt="Plataforma Android Java" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <img src="https://img.shields.io/badge/Base-markusfisch%2FPieLauncher-10B981?style=flat-square" alt="Base markusfisch PieLauncher" />
  <a href="https://edvan.org" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Portfolio-edvan.org-0D1117?style=flat-square" alt="Portfolio edvan.org" /></a>
</p>

Launcher Android leve e open-source baseado em menu radial dinamico que substitui grades tradicionais de icones por gestos rapidos guiados por memoria muscular.

Este fork e mantido sobre o projeto original [markusfisch/PieLauncher](https://github.com/markusfisch/PieLauncher) por **Edvan Pinheiro**, preservando integralmente os creditos originais e adicionando recursos voltados ao uso diario em aparelhos Android leves e uso noturno.

---

## Melhorias desta Edicao (Branch `master`)

- **Relogio Nativo na Tela Inicial (`HomeClockView`):** exibicao limpa de hora e data diretamente na tela inicial sem widgets pesados.
- **Ticker de Segundos Opcional:** atualizacao precisa de segundos em tempo real configuravel pelo usuario.
- **Modo Cabeceira (Bedside Mode):** modo minimalista de baixa distracao para leitura confortavel em ambientes escuros.
- **Configuracoes Reorganizadas com Icones Vetoriais 24dp (`PreferencesActivity`):** secoes claras com 32 icones vetoriais XML de 24dp para controle rapido de relogio, menu radial, aparencia e comportamento.
- **Menu Radial e Busca Instantanea:** toque e segure para abrir o menu circular por memoria muscular, ou toque uma vez e digite uma ou duas letras para abrir qualquer aplicativo.

---

## Capturas Reais no Android

| Relogio na Tela Inicial (Redmi A2) | Menu Radial Dinamico | Lista e Busca Instantanea |
| :---: | :---: | :---: |
| ![PieLauncher Relogio na Tela Inicial](./docs/assets/prints/mobile_1.png) | ![PieLauncher Menu Radial](./docs/assets/prints/mobile_2.png) | ![PieLauncher Busca de Apps](./docs/assets/prints/mobile_3.png) |

---

## Stack Tecnica

| Componente | Tecnologias |
| :--- | :--- |
| **Aplicacao Android** | Java puro, Android SDK, Canvas customizado (`AppPieView`, `HomeClockView`) |
| **Recursos e UI** | Layouts XML nativos e 32 drawables vetoriais de 24dp |
| **Build e Testes** | Gradle Wrapper (`./gradlew`), testes unitarios JUnit (`FrecencyTest`, `MenuItemsTest`, `SearchPickTest`, `HomeClockTest`) |

---

## Como Compilar e Testar Localmente

1. Clone o repositorio:

```bash
git clone https://github.com/Edvan-Pinheiro/PieLauncher.git
cd PieLauncher
```

2. Configure o caminho do Android SDK em `local.properties` (ou via variavel `ANDROID_HOME`):

```properties
sdk.dir=/caminho/para/android-sdk
```

3. Execute os testes unitarios e gere o APK debug:

```bash
./gradlew test
./gradlew assembleDebug
```

O APK compilado e gerado em `app/build/outputs/apk/debug/`.

---

## Guia Rapido de Uso

- **Abrir pelo Menu Radial:** toque e segure em qualquer ponto livre da tela inicial e deslize ate o aplicativo desejado.
- **Busca Instantanea:** toque uma vez na tela inicial e digite as primeiras letras do app; pressione Buscar no teclado para abrir o primeiro resultado.
- **Editar o Menu Radial:** pressione e segure um aplicativo na listagem para entrar no editor (recomenda-se 4, 6 ou 8 icones para maxima precisao por memoria muscular).
- **Espaco Privado (Android 15+):** digite `.` na busca de aplicativos para desbloquear e acessar o Espaco Privado.

---

## Creditos, Links e Licenca

- **Projeto Upstream Original:** [markusfisch/PieLauncher](https://github.com/markusfisch/PieLauncher) (Markus Fisch)
- **Portfolio Oficial:** [https://edvan.org](https://edvan.org)
- **GitLab Oficial:** [https://gitlab.com/edvan.org](https://gitlab.com/edvan.org)
- **Fork no GitHub:** [https://github.com/Edvan-Pinheiro/PieLauncher](https://github.com/Edvan-Pinheiro/PieLauncher)

Distribuido sob a licenca **MIT** ([LICENSE](./LICENSE)). Consulte tambem [PRIVACY.md](./PRIVACY.md) e [SECURITY.md](./SECURITY.md).

Edicao customizada por **[Edvan Pinheiro](https://edvan.org)** | [oi.edvan.org](https://oi.edvan.org) | [contato@edvan.org](mailto:contato@edvan.org)
