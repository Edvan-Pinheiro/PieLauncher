<p align="center">
  <img src="./docs/assets/banner_hero_1600x900.png" alt="PieLauncher Banner Oficial" width="100%" />
</p>

<p align="center">
  <img src="./docs/assets/icone_512.png" alt="Icone PieLauncher" width="96" />
</p>

# PieLauncher (Edicao Edvan v2)

<p align="left">
  <img src="https://img.shields.io/badge/Plataforma-Android%20(Java)-10B981?style=flat-square" alt="Plataforma Android Java" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <img src="https://img.shields.io/badge/RAM%20Redmi%20A2-~31--35%20MB%20PSS-0088FF?style=flat-square" alt="Consumo leve de memoria" />
  <a href="https://github.com/markusfisch/PieLauncher/pull/237" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Upstream%20PR-%23237-0088FF?style=flat-square" alt="PR 237 no projeto original" /></a>
  <a href="https://edvan.org/projetos/pielauncher/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Projeto-edvan.org-0D1117?style=flat-square" alt="Pagina no edvan.org" /></a>
</p>

Launcher Android ultraleve baseado em menu radial dinamico que substitui grades tradicionais de icones por gestos rapidos guiados por memoria muscular.

Este fork e mantido por **Edvan Pinheiro** sobre o projeto original [markusfisch/PieLauncher](https://github.com/markusfisch/PieLauncher) (Markus Fisch), com Pull Request ativo em [markusfisch/PieLauncher/pull/237](https://github.com/markusfisch/PieLauncher/pull/237) pela branch preservada `feat/home-clock-bedside-mode-settings-icons` e evolucoes documentadas na branch `master`.

---

## Recursos da Edicao Edvan v2

- **Relogio Gigante em Largura Total (`HomeClockView`):** fonte leve sem serifa ajustada dinamicamente a largura disponivel com `fontFeatureSettings="tnum"` para atualizar segundos sem salto horizontal, alinhamento configuravel (centro, esquerda ou direita), data condensada e estilos Branco puro, Branco negrito, Azul `#0088FF` e Cinza claro translucido.
- **Ticker de Segundos em Tempo Real (`HH:MM:SS`):** agendamento por segundo ativo apenas quando a tela inicial esta visivel e o relogio nao esta esmaecido.
- **Modo Cabeceira (Bedside Mode):** exibicao em tela cheia rotacionada em 90 graus (cabo a direita) ou 270 graus (cabo a esquerda) para uso em suporte noturno.
- **Configuracoes em 6 Categorias com 32 Icones Vetoriais 24dp (`PreferencesActivity`):** secoes organizadas em Relogio na Tela Inicial, Modo Cabeceira, Menu Circular, Aparencia, Gaveta e Pesquisa, e Geral e Sistema.
- **Menu Radial Pie e Busca Instantanea (`AppPieView`):** toque e segure na tela inicial para abrir o anel circular de aplicativos com fade automatico do relogio, ou toque rapidamente e digite letras para busca com atalhos e lancamento em 1 toque.
- **Leveza Real de Memoria:** consumo medido via `dumpsys meminfo` de **31,4 MB a 35,3 MB PSS** no Redmi A2 (2 GB RAM) e **46,2 MB PSS** em emulador Android 11 FHD+ `1080x2400`.

---

## Capturas Reais (Android 11 FHD+ em PT-BR)

| Relogio Gigante com Segundos | Modo Cabeceira 90 Graus |
| :---: | :---: |
| ![PieLauncher Home Relogio Gigante](./docs/prints/01_home_relogio_gigante.png) | ![PieLauncher Modo Cabeceira 90 Graus](./docs/prints/02_modo_mesa_cabeceira.png) |

| Configuracoes em 6 Categorias (24dp) | Menu Radial Pie Aberto na Tela |
| :---: | :---: |
| ![PieLauncher Configuracoes Categorizadas](./docs/prints/03_configuracoes_categorizadas.png) | ![PieLauncher Menu Radial Pie](./docs/prints/04_menu_pie_ou_busca.png) |

---

## APK Assinado e Verificacao (v2.0-edvan)

- **Pacote Customizado:** `de.markusfisch.android.pielauncher.edvan` (permite instalar lado a lado com o pacote original, mantendo chave propria de assinatura).
- **Release Direta (`v2.0-edvan`):** disponivel em [Releases do Repositorio](https://github.com/Edvan-Pinheiro/PieLauncher/releases/tag/v2.0-edvan) (`PieLauncher-Edvan-v2.apk`, versionName `2.0`, versionCode `77`).
- **SHA-256 oficial do APK (`PieLauncher-Edvan-v2.apk`):** `008890eb1c3d8b9e58724c052423bd1d2312b45a550c012beafbb29675619ddd`.
- **Assinatura permanente:** `CN=PieLauncher Edvan, OU=Mobile, O=Edvan, L=Brazil, ST=BR, C=BR` (SHA-256 do certificado `6751ee330bfaa866e7c3922d9f91a6902b33aadf34f83bbafa55bf705eca932f`).

---

## Stack Tecnica e Testes

| Camada | Detalhes |
| :--- | :--- |
| **Aplicacao Android** | Java puro, Canvas customizado (`HomeClockView`, `AppPieView`), Zero dependencias de terceiros |
| **Recursos e UI** | Layouts XML nativos, 32 drawables vetoriais 24dp, suporte completo a `values-pt-rBR` |
| **Testes Unitarios** | JUnit (`FrecencyTest`, `MenuItemsTest`, `SearchPickTest`, `HomeClockTest`) |

```bash
# Validar testes unitarios e compilar APK debug na branch master
./gradlew testDebugUnitTest assembleDebug
```

---

## Creditos e Links Oficiais

- **Projeto Upstream Original:** [markusfisch/PieLauncher](https://github.com/markusfisch/PieLauncher) (Markus Fisch)
- **Pull Request Upstream:** [markusfisch/PieLauncher/pull/237](https://github.com/markusfisch/PieLauncher/pull/237) (branch `feat/home-clock-bedside-mode-settings-icons` preservada separadamente)
- **Pagina do Projeto:** [https://edvan.org/projetos/pielauncher/](https://edvan.org/projetos/pielauncher/)
- **Portfolio Oficial:** [https://edvan.org](https://edvan.org)
- **GitLab Oficial:** [https://gitlab.com/edvan.org](https://gitlab.com/edvan.org)
- **Fork GitHub:** [https://github.com/Edvan-Pinheiro/PieLauncher](https://github.com/Edvan-Pinheiro/PieLauncher)

Distribuido sob a licenca **MIT** ([LICENSE](./LICENSE)). Consulte tambem [PRIVACY.md](./PRIVACY.md) e [SECURITY.md](./SECURITY.md).

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** | [oi.edvan.org](https://oi.edvan.org) | [contato@edvan.org](mailto:contato@edvan.org)
