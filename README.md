# 🔌📡 SmartNetworkSwitch

**Dashboard NOC que faz failover automático entre Ethernet e Wi-Fi com base na qualidade real da conexão.**

Monitora a sua rede em tempo real, identifica quedas e oscilações ao longo do dia e troca sozinho para a conexão mais estável — sem intervenção manual e sem perda de conectividade nos momentos em que você mais precisa.

[![Download](https://img.shields.io/badge/Download-v5.0.0-blue?style=for-the-badge&logo=github)](https://github.com/ralfdiass/SmartNetworkSwitch/releases/latest)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet)

---

## ✨ Recursos

- 🔄 **Failover automático e inteligente** entre cabo e Wi-Fi, com tolerância a falhas e *cooldown* anti-oscilação (evita o efeito ping-pong).
- 📊 **Gráfico de latência em tempo real**, com escala autoajustável e marcação de *timeouts*.
- 📐 **Classificação de qualidade** segundo a norma ITU-T G.114 (latência e perda de pacotes).
- 🔔 **Notificações nativas do Windows** a cada troca de conexão.
- 📜 **Histórico de eventos** com filtro por severidade, para diagnosticar problemas recorrentes.
- 🚀 **Iniciar com o Windows** (opcional).
- ⚙️ **Configuração externa** via `appsettings.json`, sem necessidade de recompilar.

---

## 🎯 Para quem é

Para quem **não pode ter queda de conexão**: videochamadas, streaming, plantões, trabalho remoto e ambientes de monitoramento de rede.

---

## 💻 Requisitos

- Windows 10 ou 11 (64 bits)
- **Privilégios de administrador** — o aplicativo altera as métricas de rede via PowerShell
- **Não requer .NET instalado** — o executável é autocontido

---

## 📦 Instalação

1. Baixe a versão mais recente em **[Releases](https://github.com/ralfdiass/SmartNetworkSwitch/releases/latest)**.
2. Extraia **todo** o conteúdo do ZIP para uma pasta de sua escolha.
3. Mantenha o `appsettings.json` na **mesma pasta** do `SmartNetworkSwitch.exe`.
4. Clique com o botão direito no executável e escolha **Executar como administrador**.

> ⚠️ **Aviso do Windows SmartScreen:** por o executável não possuir assinatura digital paga, o Windows pode exibir uma tela de aviso na primeira execução. Clique em **Mais informações → Executar assim mesmo**.

---

## ⚙️ Configuração

As principais opções ficam no `appsettings.json`:

| Opção | Descrição |
|-------|-----------|
| `DnsTarget` | Endereço usado para testar a conexão |
| `MonitorIntervalMs` | Intervalo entre verificações (ms) |
| `MaxConsecutiveFailures` | Falhas antes de trocar de interface |
| `Notifications` | Ativar/desativar notificações |
| `Startup` | Iniciar com o Windows / minimizado |

Após editar, salve o arquivo e reinicie o aplicativo.

---

## 🛠️ Stack técnica

`C#` · `.NET 10` · `WinForms` · `LiveCharts2` (SkiaSharp)

Arquitetura em 4 camadas: **Models**, **Services**, **Infrastructure** e **UI**.

---

## 👤 Autor

Desenvolvido por **Rafael Dias**.

Sugestões e problemas: abra uma [issue](https://github.com/ralfdiass/SmartNetworkSwitch/issues).

