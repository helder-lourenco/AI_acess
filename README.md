# 🏠 SmartAccess Platform

Sistema de Controle de Acesso Inteligente baseado em QR Code, IoT e Automação Residencial.

---

## 📖 Sobre o Projeto

O SmartAccess é uma plataforma de automação residencial focada inicialmente no controle de acesso por QR Code.

A solução permite que moradores e administradores gerem acessos temporários para visitantes através de um portal web.

Os visitantes recebem um QR Code por e-mail e o apresentam em um dispositivo Android fixado na entrada da residência.

O QR Code é validado em tempo real e, caso autorizado, um controlador IoT (ESP32) realiza a abertura do portão ou destravamento da fechadura magnética.

---

## 🎯 Objetivos

### MVP

* Cadastro de moradores
* Cadastro de visitantes
* Geração de QR Code
* Agendamento de acesso
* Envio de QR por e-mail
* Aplicativo Android leitor de QR
* Integração ESP32
* Controle de portão eletrônico
* Controle de fechadura magnética

### Evolução

* Reconhecimento Facial
* NFC
* RFID
* Biometria
* Sensores IoT
* Automação Residencial
* Alexa
* Google Home
* Dashboard Inteligente
* IA Generativa

---

# 🏗 Arquitetura

```text
Visitante
    │
    ▼

QR Code

    │
    ▼

Android Gate App
(Leitor QR)

    │
    ▼

Node.js API

    │
    ▼

MongoDB Atlas

    │
    ▼

MQTT Broker

    │
    ▼

ESP32 Controller

    │
    ▼

Portão / Fechadura
```

---

# 📦 Estrutura do Projeto

```text
smartaccess-platform/

├── backend-api/
│
├── frontend-web/
│
├── mobile-app/
│
├── iot-gateway/
│
├── infrastructure/
│
└── docs/
```

---

# 🖥 Módulos

## Frontend Web

Portal administrativo.

Responsável por:

* Login
* Cadastro de moradores
* Cadastro de visitantes
* Geração de QR Code
* Agenda de acessos
* Dashboard
* Relatórios

Tecnologias:

* React
* Vite
* Material UI
* Axios
* React Router

---

## Backend API

Responsável por:

* Autenticação
* Regras de negócio
* Geração de QR Code
* Validação de acesso
* Integração MQTT
* Integração Email

Tecnologias:

* Node.js
* Express
* JWT
* MongoDB
* Mongoose
* MQTT
* Nodemailer

---

## Mobile App

Aplicativo Android fixo na entrada.

Funções:

* Scanner QR Code
* Validação de acesso
* Feedback visual
* Modo Kiosk

Tecnologias:

* React Native
* Expo
* Expo Camera
* Axios

---

## IoT Gateway

Controlador responsável pela abertura física.

Hardware:

* ESP32
* Relé
* Fechadura Magnética
* Motor de Portão

Protocolos:

* MQTT
* Wi-Fi

---

# 📂 Estrutura Backend

```text
backend-api/src

├── config/
├── controllers/
├── middleware/
├── models/
├── repositories/
├── routes/
├── services/
├── jobs/
├── mqtt/
├── utils/
├── validators/
├── tests/
└── server.js
```

---

# 📂 Estrutura Frontend

```text
frontend-web/src

├── assets/
├── components/
├── contexts/
├── hooks/
├── layouts/
├── pages/
├── routes/
├── services/
├── utils/
└── App.jsx
```

---

# 📂 Estrutura Mobile

```text
mobile-app/src

├── screens/
├── components/
├── services/
├── contexts/
├── hooks/
├── routes/
└── App.js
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
logs
notifications
schedules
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

## Senhas

```text
bcrypt
```

## Comunicação

```text
HTTPS
TLS 1.3
MQTTS
```

## Controle de Acesso

RBAC

```text
ADMIN
RESIDENT
VISITOR
```

---

# 📧 Fluxo de Geração do QR Code

1. Administrador cria visitante.
2. Define data e horário.
3. Sistema gera token.
4. Token é convertido em QR Code.
5. QR é enviado por e-mail.
6. Visitante apresenta QR no Android.
7. API valida acesso.
8. MQTT envia comando.
9. ESP32 libera entrada.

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

Criar arquivo:

```bash
.env
```

Exemplo:

```env
PORT=5000

MONGO_URI=

JWT_SECRET=

EMAIL_USER=

EMAIL_PASS=

MQTT_HOST=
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

# Mobile

```bash
cd mobile-app

npm install

npx expo start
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

* Infraestrutura
* MongoDB Atlas
* Backend Base
* Frontend Base

## Sprint 2

* Login
* JWT
* Perfis

## Sprint 3

* Cadastro de Visitantes

## Sprint 4

* QR Code

## Sprint 5

* Agenda de Acessos

## Sprint 6

* Envio de E-mails

## Sprint 7

* Aplicativo Android

## Sprint 8

* ESP32 MQTT

## Sprint 9

* Integração Completa

## Sprint 10

* Deploy Produção

---

# 🔭 Evolução Planejada

## Controle de Acesso

* QR Code
* NFC
* RFID
* Facial
* Biometria

## Automação Residencial

* Iluminação
* Tomadas Inteligentes
* Sensores
* Câmeras

## Inteligência Artificial

* Assistente Virtual
* Análise de Comportamento
* Alertas Inteligentes

---

# 🤝 Contribuição

1. Fork do projeto
2. Criar branch

```bash
git checkout -b feature/minha-feature
```

3. Commit

```bash
git commit -m "Minha nova feature"
```

4. Push

```bash
git push origin feature/minha-feature
```

5. Abrir Pull Request

---

# 📄 Licença

MIT License

---

# 👨‍💻 Autor

Projeto desenvolvido para estudo, prototipação e futura evolução para plataforma SaaS de automação residencial e controle de acesso inteligente.
