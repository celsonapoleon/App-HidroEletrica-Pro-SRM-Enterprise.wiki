
# HidroElétrica Pro — SRM Enterprise ⚡🏗️

O **HidroElétrica Pro** é uma solução de **Supplier Relationship Management (SRM)** de alta performance, projetada para gerenciar cadeias de suprimentos complexas nos setores de infraestrutura, hidráulica e elétrica. O foco central é a mitigação de riscos, governança de compliance e otimização de *savings* através de uma arquitetura de dados em tempo real.

## 🎯 Proposta de Valor Estratégica

Diferente de sistemas legados, o HidroElétrica Pro foca na **experiência imersiva de mercado**, eliminando a burocracia acadêmica e entregando uma interface *Data-Driven* que simula o dia a dia das grandes corporações globais.

* **Visibilidade 360º:** Gestão centralizada de fornecedores e RFQs.
* **Compliance Rigoroso:** Automação da verificação de documentos e homologação.
* **Decisão Baseada em Dados:** Dashboards analíticos com KPIs de performance (IDF) e economia gerada.

---

## 🛠️ Stack Tecnológica (Enterprise Grade)

| Camada | Tecnologia | Propósito |
| --- | --- | --- |
| **Frontend** | React / React Native | Interface responsiva e multiplataforma. |
| **Styling** | Tailwind CSS / NativeWind | Design System corporativo e escalável. |
| **Backend** | Firebase (BaaS) | Autenticação, Banco de Dados NoSQL e Storage. |
| **Analytics** | Recharts / Lucide | Visualização de dados de alta densidade. |
| **Build** | Expo / EAS | Compilação nativa para Android. |

---

## 📂 Arquitetura do Sistema

A estrutura de pastas segue o padrão de **Clean Architecture**, facilitando a manutenção e a auditoria do código:

```text
src/
├── components/     # Componentes reutilizáveis (Cards, Tables, Badges)
├── context/        # Gerenciamento de Estado Global e Auth RBAC
├── hooks/          # Lógica de negócio e conexões customizadas
├── screens/        # Dashboards de Sourcing e Portais de KAMs
├── services/       # Integração direta com Firebase API
└── utils/          # Formatadores de moeda, datas e validação de CNPJ

```

---

## 📊 Governança e Funcionalidades

### 1. Módulo de Strategic Sourcing

Gerenciamento completo do ciclo de compras, desde a abertura da **RFQ (Request for Quotation)** até a adjudicação da proposta vencedora baseada em critérios técnicos e financeiros.

### 2. Portal do KAM (Key Account Manager)

Interface dedicada ao fornecedor para submissão de lances, monitoramento de concorrência e upload de certidões de conformidade técnica e fiscal.

### 3. Engine de Auditoria (Scorecards)

Cálculo automatizado do **IDF (Índice de Desempenho do Fornecedor)**, processando dados de pontualidade, qualidade e conformidade pós-entrega.

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
```bash
git clone https://github.com/celsonapoleon/App-HidroEletrica-Pro-SRM-Enterprise.git

```


2. **Instale as dependências:**
```bash
npm install

```


3. **Configure o Firebase:**
Crie um projeto no Firebase Console e adicione suas credenciais no arquivo `src/services/firebaseConfig.ts`.
4. **Inicie a aplicação:**
```bash
npx expo start

```

---

# 🚀 Guia de Publicação: Distribuição Multiplataforma via GitHub
1. **Preparação dos Artefatos (Arquivos)**
Antes de ir ao GitHub, você deve gerar os arquivos finais. O seu repositório deve conter os binários prontos para uso:

Para Android: O arquivo hidroeletrica-pro-v1.apk (gerado via EAS Build ou Android Studio).

Para Windows: O arquivo hidroeletrica-pro-setup.exe (gerado via comando npm run desktop:build que configuramos no Electron).

Para Web (Opcional): A URL do GitHub Pages onde o sistema está hospedado.

2. **Criando a "Release" no GitHub (Passo a Passo)**
Acesse seu repositório no GitHub pelo navegador.

No menu lateral direito, clique em "Releases" e depois em "Create a new release".

Tag version: Digite v1.0.0 (Siga o padrão de versionamento semântico).

Release Title: HidroElétrica Pro — v1.0.0 (Enterprise GA).

Description: Utilize um resumo executivo:

"Lançamento da versão estável do SRM HidroElétrica Pro. Inclui módulos de Strategic Sourcing, Portal do KAM e Auditoria de Compliance. Suporte completo para Android e Windows."

Assets (O Pulo do Gato): Arraste e solte o seu .apk e o seu .exe para a área de upload.

3. **Como Obter e Compartilhar o Link Direto**
Assim que você clicar em "Publish release", o GitHub gerará links permanentes. O formato padrão que você deve compartilhar com seus usuários é:

Link de Download Android: https://github.com/celsonapoleon/App-HidroEletrica-Pro-SRM-Enterprise/releases/download/v1.0.0/hidroeletrica-pro-v1.apk

Link de Download Windows: https://github.com/celsonapoleon/App-HidroEletrica-Pro-SRM-Enterprise/download/v1.0.0/hidroeletrica-pro-setup.exe

## 🛡️ Guia de Instalação para o Usuário (Importante)
Como o app é distribuído fora da Play Store (Sideloading), é essencial incluir este pequeno manual no seu repositório ou na mensagem de envio, para evitar que os usuários pensem que há um erro:

No Android:
Clique no link de download do .apk.

Se o sistema alertar sobre "Fontes Desconhecidas", vá em Configurações > Segurança e autorize a instalação pelo navegador/gerenciador de arquivos.

Abra o arquivo e clique em Instalar.

No Windows:
Execute o arquivo .exe.

O Microsoft Defender SmartScreen pode exibir um aviso por ser um software novo.

Clique em "Mais informações" e depois em "Executar assim mesmo".

---


---

## 🛡️ Segurança e Compliance (RBAC)

O sistema utiliza **Role-Based Access Control**, garantindo que Stakeholders de Sourcing nunca tenham acesso a dados sensíveis de outros fornecedores, mantendo a ética concorrencial exigida em processos de auditoria externa.

---

## 📄 Licença

Este projeto está sob a licença MIT. O uso de sua arquitetura é recomendado para fins de demonstração técnica de competência em desenvolvimento Full Stack e Supply Chain Management.

---
