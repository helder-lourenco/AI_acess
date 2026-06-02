# 🏠 SmartAccess Platform

> Plataforma de Controle de Acesso Inteligente baseada em QR Code, Android Scanner, ESP32 e IoT.

---

# 📌 Visão Geral

O SmartAccess é uma plataforma de automação residencial e controle de acesso desenvolvida para gerenciar visitantes, moradores e dispositivos de entrada através de QR Codes temporários.

O sistema utiliza um dispositivo Android fixado na entrada da residência como terminal de leitura de QR Code, eliminando a necessidade de leitores dedicados ou Raspberry Pi.

Após a validação do QR Code, um controlador ESP32 recebe o comando através de MQTT e realiza a abertura do portão ou destravamento da fechadura magnética.

---

# 🎯 Objetivos do Projeto

## MVP

* Cadastro de moradores
* Cadastro de visitantes
* Agenda de acesso
* Geração de QR Code
* Envio de QR por e-mail
* Aplicativo Android Scanner
* Integração MQTT
* Controle de portão
* Controle de fechadura magnética
* Histórico de acessos

## Evolução Futura

* Reconhecimento Facial
* NFC
* RFID
* Aplicativo do Morador
* Automação Residencial
* Sensores IoT
* Dashboard Inteligente
* IA Generativa

---

# 🏗 Arquitetura da Solução

```text
                      CLOUD

              React Admin Portal
                       │
                       ▼

                 Node.js API
                       │
                       ▼

                 MongoDB Atlas
                       │
                       ▼

                  MQTT Broker

                  ▲        ▼

          Android Scanner   ESP32 Controller

                  │                │

                  │                ▼

                  │        Relé Industrial

                  │                │

                  ▼                ▼

            Leitura QR      Portão / Fechadura
```

---

# 🔄 Fluxo de Funcionamento

## Cadastro

Administrador cria um visitante.

```text
Nome
Email
Data
Hora Inicial
Hora Final
```

---

## Geração

Sistema gera um QR Code único.

```text
QR Code + Token Assinado
```

---

## Envio

Visitante recebe:

```text
E-mail
QR Code
Período de Validade
```

---

## Utilização

```text
Visitante

↓

Apresenta QR

↓

Android Scanner

↓

Backend API

↓

Validação

↓

MQTT

↓

ESP32

↓

Portão Abre
```

---

# 📦 Estrutura do Projeto

```text
smartaccess-platform

├── backend-api
│
├── frontend-web
│
├── mobile-scanner
│
├── mobile-resident
│
├── esp32-controller
│
├── docs
│
└── infrastructure
```

---

# 🖥 Módulos

## frontend-web

Portal administrativo.

Funcionalidades:

* Login
* Dashboard
* Cadastro de Moradores
* Cadastro de Visitantes
* Agenda
* QR Codes
* Relatórios
* Logs

Tecnologias:

* React
* Vite
* Material UI
* Axios
* React Router
* React Hook Form

---

## backend-api

API principal da plataforma.

Responsável por:

* Autenticação
* Geração de QR
* Validação de acesso
* Regras de negócio
* Integração MQTT
* Integração Email
* Auditoria

Tecnologias:

* Node.js
* Express
* JWT
* MongoDB
* Mongoose
* MQTT.js
* Nodemailer

---

## mobile-scanner

Aplicativo Android instalado na entrada.

Responsável por:

* Ler QR Code
* Validar acesso
* Exibir status
* Operar em modo Kiosk

Tecnologias:

* React Native
* Expo
* Expo Camera
* Expo Barcode Scanner
* Axios

---

## mobile-resident

Aplicativo futuro para moradores.

Funcionalidades planejadas:

* Criar visitantes
* Abrir portão remotamente
* Receber notificações
* Consultar histórico

---

## esp32-controller

Controlador físico de acesso.

Responsável por:

* Receber comandos MQTT
* Acionar relé
* Controlar fechadura
* Controlar portão

Hardware:

* ESP32
* Relé
* Fonte 12V
* Fechadura Magnética
* Motor de Portão

---

# 📂 Estrutura Backend

```text
backend-api/src

├── config
├── controllers
├── middleware
├── models
├── repositories
├── routes
├── services
├── mqtt
├── jobs
├── utils
├── validators
├── tests
└── server.js
```

---

# 📂 Estrutura Frontend

```text
frontend-web/src

├── assets
├── components
├── contexts
├── hooks
├── layouts
├── pages
├── routes
├── services
├── utils
└── App.jsx
```

---

# 📂 Estrutura Mobile Scanner

```text
mobile-scanner/src

├── screens
├── components
├── services
├── contexts
├── hooks
├── routes
└── App.js
```

---

# 📂 Estrutura ESP32

```text
esp32-controller

├── src
│
├── include
│
├── lib
│
├── test
│
└── platformio.ini
```

---

# 🗄 Banco de Dados

MongoDB Atlas

Collections:

```text
users
residences
visitors
accesses
devices
schedules
notifications
logs
audit
```

---

# 🔒 Segurança

## Autenticação

JWT

```text
Access Token
Refresh Token
```

---

## Senhas

```text
bcrypt
```

---

## Comunicação

```text
HTTPS
TLS 1.3
MQTTS
```

---

## Controle de Permissões

```text
ADMIN
RESIDENT
VISITOR
```

---

# 📧 Processo de Geração de QR

```text
Administrador

↓

Cadastrar Visitante

↓

Definir Data e Hora

↓

Gerar Token

↓

Gerar QR

↓

Enviar Email

↓

Aguardar Utilização
```

---

# 📡 MQTT

## Tópicos

```text
smartaccess/access/open

smartaccess/access/close

smartaccess/device/status

smartaccess/logs
```

---

## Payload

```json
{
  "action": "OPEN_GATE",
  "deviceId": "ESP001",
  "timestamp": "2026-06-15T10:00:00"
}
```

---

# 🚀 Instalação

## Clonar Projeto

```bash
git clone https://github.com/seuusuario/smartaccess-platform.git

cd smartaccess-platform
```

---

# Backend

```bash
cd backend-api

npm install
```

Criar:

```env
PORT=5000

MONGO_URI=

JWT_SECRET=

EMAIL_USER=

EMAIL_PASS=

MQTT_HOST=

MQTT_PORT=

MQTT_USER=

MQTT_PASSWORD=
```

Executar:

```bash
npm run dev
```

---

# Frontend

```bash
cd frontend-web

npm install

npm run dev
```

---

# Android Scanner

```bash
cd mobile-scanner

npm install

npx expo start
```

---

# ESP32

Instalar:

```text
PlatformIO
```

Compilar:

```bash
pio run
```

Enviar para placa:

```bash
pio run --target upload
```

---

# 🧪 Testes

Backend

```bash
npm test
```

Frontend

```bash
npm run test
```

---

# 📅 Roadmap

## Sprint 1

Infraestrutura

* Repositórios
* MongoDB Atlas
* Backend Base
* Frontend Base

---

## Sprint 2

Autenticação

* Login
* JWT
* Controle de Perfis

---

## Sprint 3

Visitantes

* CRUD
* Agenda

---

## Sprint 4

QR Code

* Geração
* Validação

---

## Sprint 5

Email

* Templates
* Disparo

---

## Sprint 6

Android Scanner

* Leitura QR
* Modo Kiosk

---

## Sprint 7

ESP32

* MQTT
* Relé

---

## Sprint 8

Integração Completa

* Fluxo ponta a ponta

---

## Sprint 9

Produção

* Deploy
* Observabilidade
* Monitoramento

---

# 🔭 Evolução Planejada

## Controle de Acesso

* QR Code
* NFC
* RFID
* Reconhecimento Facial
* Biometria

## Automação Residencial

* Luzes
* Sensores
* Tomadas
* Câmeras

## Inteligência Artificial

* Assistente Virtual
* Análise de Eventos
* Alertas Inteligentes

---

# 🤝 Contribuição

```bash
git checkout -b feature/nova-feature

git commit -m "Nova funcionalidade"

git push origin feature/nova-feature
```

Abrir Pull Request.

---

# 📄 Licença

MIT License

---

# 👨‍💻 Projeto

SmartAccess Platform

Arquitetura baseada em:

* React
* Node.js
* MongoDB
* Android Scanner
* ESP32
* MQTT

Projetado para evoluir de um sistema de controle de acesso para uma plataforma completa de automação residencial e IoT.
