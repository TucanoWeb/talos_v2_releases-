# Talos V2 — Monitoramento Operacional P3

[![Última Versão](https://img.shields.io/github/v/release/TucanoWeb/talos_v2_releases-?label=Baixar%20%C3%BAltima%20vers%C3%A3o&color=0F766E&style=for-the-badge)](https://github.com/TucanoWeb/talos_v2_releases-/releases/latest)
![Plataformas](https://img.shields.io/badge/Plataformas-Windows%20%7C%20Linux-0E2428?style=for-the-badge)
![Privacidade](https://img.shields.io/badge/Privacidade-LGPD%20%7C%20Local--First-D4A13E?style=for-the-badge)

Repositório oficial de distribuição dos instaladores assinados do **Talos V2** — aplicativo desktop de apoio operacional, monitoramento automatizado de rotinas, controle de reincidências, indicadores gerenciais e colaboração para as **Seções P3 da PMMG**.

> [!TIP]
> **Quer instalar agora?** Clique no link abaixo para ir direto para a versão mais recente:
> 👉 **[Baixar a versão mais recente do Talos V2](https://github.com/TucanoWeb/talos_v2_releases-/releases/latest)**

---

## 📦 Qual arquivo devo baixar?

Ao abrir a página de **[Releases](https://github.com/TucanoWeb/talos_v2_releases-/releases/latest)**, role até a seção **Assets** no final da versão marcada como **Latest** e clique no arquivo correspondente ao seu computador:

| Sistema Operacional | Arquivo para Baixar | Indicação |
| :--- | :--- | :--- |
| **Windows 10 / 11 (64 bits)** | `Talos-V2-X.Y.Z-windows-x64-setup.exe` | **Recomendado para a maioria dos usuários.** Instalador em português; não exige senha de administrador do Windows. |
| **Linux (Ubuntu / Debian / Mint)** | `Talos-V2-X.Y.Z-linux-x64.deb` | Pacote oficial para distribuições baseadas em Debian/Ubuntu. |
| **Linux (Fedora / Red Hat / Rocky)** | `Talos-V2-X.Y.Z-linux-x64.rpm` | Pacote oficial para distribuições da família Red Hat. |
| **Linux (Qualquer distribuição)** | `Talos-V2-X.Y.Z-linux-x64.AppImage` | Versão portátil executável sem precisar instalar pacotes. |

> [!NOTE]
> **Ignore arquivos terminados em `.sig`** (ex.: `...setup.exe.sig`). Eles são usados apenas pelo atualizador automático do aplicativo para validar a assinatura digital de integridade.

---

## 🖥️ Como Instalar (Passo a Passo)

### Windows 10 / 11

1. Baixe o arquivo `Talos-V2-X.Y.Z-windows-x64-setup.exe` na página de **[Releases](https://github.com/TucanoWeb/talos_v2_releases-/releases/latest)**.
2. Abra a pasta **Downloads** e dê um duplo clique no instalador.
3. **Se aparecer a tela azul *"O Windows protegeu o computador"* (SmartScreen):**
   - Clique em **Mais informações**;
   - Clique em **Executar assim mesmo**.
   *(Esse aviso ocorre apenas por se tratar de um aplicativo institucional sem certificado comercial de grandes fabricantes.)*
4. Leia os **Termos de Uso e Política de Privacidade (LGPD)** e clique em **Eu concordo**.
5. Mantenha a pasta padrão sugerida, clique em **Instalar** e aguarde cerca de 30 segundos até concluir.
6. Clique em **Concluir** — o aplicativo abrirá automaticamente com atalho criado na Área de Trabalho e no Menu Iniciar.


### Linux

Abra o Terminal na pasta **Downloads** e execute o comando da sua distribuição:

**Ubuntu, Debian ou Linux Mint (`.deb`):**
```bash
sudo apt install ./Talos-V2-*-linux-x64.deb
```

**Fedora, Rocky Linux ou Red Hat (`.rpm`):**
```bash
sudo dnf install ./Talos-V2-*-linux-x64.rpm
```

**Portátil (`.AppImage`):**
```bash
chmod +x ./Talos-V2-*-linux-x64.AppImage && ./Talos-V2-*-linux-x64.AppImage
```

---

## 🚀 Primeiros Passos (em menos de 10 minutos)

1. **Configuração Inicial:** na primeira abertura, escolha sua **Unidade / Batalhão PMMG**, crie sua conta de administrador local (login sem espaços + senha forte) e aceite os Termos LGPD.
2. **Checklist Guiado:** na tela **Visão Geral**, acompanhe o **Checklist de Configuração (To-Do)** que separa itens obrigatórios e opcionais.
3. **Conectar Base BISP:** acesse **Configurações → Conexão BISP** e cadastre seu acesso **somente-leitura** (fora da VPN você já pode testar tudo usando o Modo Sintético Offline).
4. **Parear WhatsApp (1 clique):** acesse **Configurações → WhatsApp (QR Code)**, gere o QR Code (ou Código de 8 dígitos) e conecte o aparelho institucional da seção P3.
5. **Escolher ou Criar Regras:** instale regras oficiais prontas em **Marketplace** ou crie regras personalizadas em português no **Construtor de Regras** (com assistente passo a passo, Agente de IA opcional com chave própria e Teste ao Vivo obrigatório).
6. **Agendar Rotinas 24/7:** em **Rotinas & Fila**, cadastre os grupos destinatários, crie sua Ação e agende a Rotina diária, semanal ou por intervalo.

---

## ✨ Principais Recursos do Talos V2

- **Painel Analítico P3:** indicadores de conformidade, tendência diária, ranking por Companhia, acompanhamento de metas, destaque automático de **reincidências por dias em aberto** e exportação de relatórios em **PDF e CSV**.
- **Rotinas Automatizadas 24/7:** funciona discretamente na **bandeja perto do relógio** mesmo após fechar a janela no **X**, mantendo os alertas sempre pontuais.
- **Construtor Guiado + Agente de IA:** crie novas verificações sem saber programar — descreva em português o que precisa monitorar ou cole consultas prontas com validação automática e trava territorial da unidade.
- **Marketplace de Regras PMMG:** catálogo colaborativo com 24 regras oficiais pré-homologadas, selos **Oficial PMMG** e **Verificada**, instalação e atualização em 1 clique, favoritos e derivações.
- **Comunidade PMMG & Conquistas:** chat em tempo real e fórum entre seções P3 (com bloqueio automático anti-PII) e sistema de patentes e medalhas por boas práticas e colaboração.
- **Central de Documentação Integrada:** guias organizados por coleção, busca instantânea e módulo de logs rastreáveis em 1 clique dentro do próprio aplicativo.

---

## 🔒 Segurança, Privacidade e LGPD

- **Processamento Local Prioritário (*Privacy by Design*):** credenciais institucionais, resultados de ocorrências, relatórios, chaves pessoais de IA e backups permanecem criptografados exclusivamente na estação da unidade.
- **Política Zero-Log em Mensageria:** cada unidade possui instância isolada; o conteúdo textual dos alertas operacionais nunca é gravado no servidor central.
- **Controle de Acesso e Auditoria:** contas individuais com 4 perfis, 16 permissões granulares, suporte a **Dupla Autenticação (2FA)** e mascaramento padrão de dados pessoais sensíveis (PII).
- **Consultas Somente-Leitura com Trava Territorial:** todas as verificações respeitam automaticamente a unidade configurada na estação.
- **Atualizações Verificadas:** atualizações automáticas dentro do próprio aplicativo (menu **Novidades & versão**) com verificação criptográfica de integridade antes da instalação.

---

## 💬 Suporte e Contato

Dúvidas sobre instalação, configuração ou implantação na sua unidade?

- **WhatsApp de Suporte Direto:** [+55 31 99293-6042](https://wa.me/5531992936042)
- **Responsável Técnico:** Eric Ricielle — [LinkedIn](https://www.linkedin.com/in/eric-ricielle-2aa1ba237/) · [GitHub](https://github.com/TucanoWeb)
- **Central de Ajuda:** disponível diretamente no menu **Suporte & Ajuda** dentro do Talos V2.

---

<sub>Talos V2 · Distribuição oficial de releases · Consulte os Termos de Uso e a Política de Privacidade (LGPD) diretamente no instalador ou no menu Suporte & Ajuda do aplicativo.</sub>