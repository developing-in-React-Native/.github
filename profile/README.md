<div align="center">

<img src="https://avatars.githubusercontent.com/u/237882300?v=4&s=208" alt="Developing in React Native" width="104" />

# Developing in React Native

**Apps mobile em React Native e Expo para educação, carreira, IoT e saúde.** Um app para criar currículos com IA, outro para estudar Arduino, outro para aprender algoritmos, apps que falam com plantas e telescópios por IoT, e as versões mobile dos projetos do LTD e do PetCare AI.

[![Plataformas](https://img.shields.io/badge/Plataformas-Android_%C2%B7_iOS-3DDC84?style=for-the-badge&labelColor=1f2937)](#apps)
[![Framework](https://img.shields.io/badge/Framework-Expo-000020?style=for-the-badge)](#stack)
[![Build](https://img.shields.io/badge/Build-EAS-4630EB?style=for-the-badge)](#do-código-à-loja)
[![NAF](https://img.shields.io/badge/NAF-APK_p%C3%BAblico-0B3D91?style=for-the-badge)](https://naf.ltdestacio.com.br)

[Apps](#apps) · [Em números](#em-números) · [Do código à loja](#do-código-à-loja) · [Stack](#stack) · [Repositórios](#repositórios) · [Padrões](#padrões-dos-apps)

</div>

---

### Apps

| Educação e carreira | IoT | Do ecossistema |
|---|---|---|
| **CurriculoBot**: cria, otimiza e gerencia currículos com IA | **IoT Plant**: umidade do solo, temperatura e luz por MQTT, com histórico e alertas | **SocialDev**: rede social de desenvolvedores do LTD |
| **Arduino Study**: microcontroladores e IoT com IA, trilhas e projetos guiados | **IoT Telescope**: apontamento GOTO, catálogo de objetos e rastreamento de um telescópio motorizado | **NAF Digital**: agendamentos e atendimentos do Núcleo de Apoio Contábil e Fiscal |
| **Algoritmos e Complexidade**: lições, Big O, exemplos e exercícios | | **Consultório**, **LLM Assistant** e **Tasks** do PetCare AI |
| **VagasTI**: vagas de tecnologia, rede de contatos e perfil profissional | | |

### Em números

| | |
|---|---|
| **11** apps | **6** apps próprios e **5** trazidos de outras organizações |
| **2** plataformas a partir do mesmo código: Android e iOS | **2** apps de IoT que falam com hardware de verdade |

### Do código à loja

```mermaid
flowchart LR
  D["Código<br/>React Native + TypeScript"] --> G["Expo Go<br/>teste no aparelho"]
  D --> E["EAS Build"]
  E --> APK["APK<br/>distribuição direta"]
  E --> AAB["AAB<br/>Google Play"]
  E --> IPA["IPA<br/>App Store / TestFlight"]
  D --> U["EAS Update<br/>correções sem nova versão"]
```

### Stack

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![EAS Build](https://img.shields.io/badge/EAS_Build-000020?style=flat-square&logo=expo&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

### Repositórios

#### Apps próprios

| Repositório | O que tem | Acesso |
|---|---|---|
| [CurriculoBot](https://github.com/developing-in-React-Native/CurriculoBot) | CurriculoBot: app em React Native que usa inteligência artificial para criar, otimizar e gerenciar currículos, com modelos, sugestões de texto e exportação. | público |
| [ArduinoStudy](https://github.com/developing-in-React-Native/ArduinoStudy) | Arduino Study App: app de estudo de microcontroladores e IoT com inteligência artificial, trilhas, projetos guiados, quizzes e explicações personalizadas. | privado |
| [algoritmos-complexidade](https://github.com/developing-in-React-Native/algoritmos-complexidade) | App mobile para aprender algoritmos e programação: lições, notação Big O, exemplos de código, exercícios e progresso, em React Native, Expo e TypeScript. | privado |
| [app-disciplina-estacio](https://github.com/developing-in-React-Native/app-disciplina-estacio) | VagasTI: app que conecta profissionais de tecnologia a vagas de emprego, com busca, rede de contatos, perfil profissional e integração com outras plataformas. | privado |
| [iot-plant](https://github.com/developing-in-React-Native/iot-plant) | App de monitoramento de plantas com IoT: lê umidade do solo, temperatura e luz por MQTT, mostra o histórico, envia alertas e sugere cuidados com IA, com firmware para o sensor. | privado |
| [iot-telescope-control](https://github.com/developing-in-React-Native/iot-telescope-control) | App para controlar um telescópio motorizado por IoT: apontamento GOTO, catálogo de objetos, rastreamento e conexão com o controlador, em React Native e Expo. | privado |

#### Apps de outras organizações

Forks das versões mobile do [LTD Estácio](https://github.com/ltd-estacio) e do [PetCare AI](https://github.com/PetCareAi), mantidos aqui junto dos outros apps.

| Repositório | O que tem | Acesso |
|---|---|---|
| [social-dev](https://github.com/developing-in-React-Native/social-dev) | Fork do SocialDev Mobile: rede social para desenvolvedores, designers e estudantes, com feed, conexões, currículo com IA e preparação para entrevistas técnicas. | público · fork de [ltd-estacio/social-dev-app](https://github.com/ltd-estacio/social-dev-app) |
| [naf](https://github.com/developing-in-React-Native/naf) | Fork do NAF Digital: app de gestão do Núcleo de Apoio Contábil e Fiscal, com agendamentos, atendimentos e acompanhamento por estudantes e coordenadores. | público · fork de [ltd-estacio/naf-app](https://github.com/ltd-estacio/naf-app) |
| [consultorio](https://github.com/developing-in-React-Native/consultorio) | Fork do app de gestão de clínicas veterinárias e petshops: autenticação, dashboard, clientes, pets, histórico de consultas e armazenamento local. | público · fork de [PetCareAi/consultorio-app](https://github.com/PetCareAi/consultorio-app) |
| [llm](https://github.com/developing-in-React-Native/llm) | Fork do LLM AI Assistant: assistente virtual mobile para empresas que responde perguntas de funcionários e clientes com base numa base de conhecimento própria, usando Gemini e Supabase. | público · fork de [PetCareAi/llm-app](https://github.com/PetCareAi/llm-app) |
| [tasks](https://github.com/developing-in-React-Native/tasks) | Fork do app de autenticação e navegação em React Native com Expo: login, logout, tela de carregamento, gerenciamento de estado e navegação segura. | público · fork de [PetCareAi/tasks-app](https://github.com/PetCareAi/tasks-app) |

### Padrões dos apps

- **TypeScript** em todo app novo, com navegação por Expo Router ou React Navigation.
- **Segredos fora do bundle**: o app só conhece chaves públicas; chamadas a IA passam por um backend.
- **Dados locais** com AsyncStorage ou SecureStore (tokens sempre no SecureStore).
- **Builds pelo EAS**: `eas build -p android --profile preview` para APK, `production` para AAB.
- **Versão semântica** no `app.json` e changelog por release.
- **pt-BR** na interface e acessibilidade com rótulos em todos os botões.

### Contato

[estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Developing in React Native</sub>
