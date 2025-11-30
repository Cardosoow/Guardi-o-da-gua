## 4.4 Documentação

### 1. Descrição do Problema

O projeto "Guardião da Água" foi motivado pela ineficiência e falta de acessibilidade dos canais tradicionais de denúncia relacionados à infraestrutura hídrica e saneamento.

> **Motivação:** Grandes volumes de água tratada são perdidos diariamente devido a vazamentos não reportados ou de lenta identificação, enquanto problemas de poluição por esgoto e descarte irregular persistem. Os canais de denúncia existentes são muitas vezes burocráticos e carecem de ferramentas de geolocalização e anexo de evidências visuais rápidas. Esta situação compromete a sustentabilidade dos recursos hídricos e a saúde pública. O app visa fornecer um canal rápido e empoderador para que o cidadão possa agir.

### 2. Justificativa (Relevância Social e Vínculo ODS/Meta)

O desenvolvimento deste aplicativo tem uma clara relevância social, pois alinha a tecnologia móvel ao **Objetivo de Desenvolvimento Sustentável 6 (ODS 6) — Água Potável e Saneamento**.

> **Relevância Social:** O "Guardião da Água" transforma o cidadão em um agente de fiscalização ambiental. Ao agilizar a denúncia de vazamentos, ele contribui diretamente para a **Meta 6.4 (Eficiência do Uso da Água)**, reduzindo perdas e o desperdício. Ao mapear a poluição (esgoto), contribui para a **Meta 6.3 (Redução da Poluição)**, melhorando as condições sanitárias das comunidades.
>
> **Qualidade Técnica:** O projeto aplica os requisitos de qualidade de software, com foco na **Usabilidade (ISO 9241)** e na **Confiabilidade (ISO/IEC 25010)**, garantindo um sistema que é não apenas eficaz, mas também intuitivo e robusto para o uso diário.

### 3. Público-Alvo

O aplicativo foi desenvolvido para ser uma ferramenta de uso massivo e inclusivo.

> **Público-Alvo Primário:** Cidadãos comuns e engajados (usuários de *smartphones*) que se preocupam com a qualidade da água e com a conservação ambiental em suas áreas urbanas.
>
> **Público-Alvo Secundário:** Órgãos de saneamento básico, secretarias de meio ambiente e ONGs, que podem utilizar os dados georreferenciados e validados pelo usuário (com foto) para otimizar a resposta a ocorrências.

### 4. Objetivos do App (Metas Mensuráveis do MVP)

O Mínimo Produto Viável (MVP) do "Guardião da Água" tem como metas mensuráveis:

1.  **Funcionalidade Principal:** Implementar um fluxo de denúncia que permita o registro georreferenciado e o anexo de foto em **quatro interações ou menos** após o acesso à tela principal.
2.  **Usabilidade:** Garantir que as interfaces sigam as diretrizes de contraste e tamanho de toque da **WCAG 2.1** para promover acessibilidade a um público amplo.
3.  **Persistência:** Utilizar um serviço **BaaS (Backend as a Service)** como o Firebase para garantir a persistência dos dados e a exibição em tempo real (ou simulada) das denúncias no Mapa de Ocorrências.

### 5. Tipo de Aplicação

> **Escolha:** **Híbrido / Cross-Platform**
>
> **Framework:** **Flutter**
>
> **Justificativa:** Esta abordagem foi escolhida para maximizar o alcance do aplicativo, permitindo o desenvolvimento eficiente de uma única base de código para distribuição tanto para **Android** quanto para **iOS**, otimizando recursos e tempo.

---

### 6. Instruções de Instalação e Uso

#### 6.1. Requisitos de Ambiente (Pré-requisitos)

Certifique-se de que o ambiente de desenvolvimento esteja configurado com:

* **Flutter SDK 3.0+** instalado e configurado (verifique com `flutter doctor`).
* **Git** instalado.
* Um IDE (Integrated Development Environment) configurado para Flutter/Dart (Ex: VS Code ou Android Studio).
  
#### 6.2. Passo a Passo para Execução

1.  **Clonar o Repositório:**
    ```bash
    git clone [COLOQUE A URL DO SEU REPOSITÓRIO AQUI]
    cd guardiao_da_agua
    ```
2.  **Instalar Dependências:**
    ```bash
    flutter pub get
    ```
3.  **Configuração de Backend (Firebase):**
    * Este projeto utiliza o Firebase (Firestore e Storage). É necessário configurar seu projeto Firebase e adicionar o arquivo de configuração (`google-services.json` para Android ou `GoogleService-Info.plist` para iOS) nas pastas apropriadas.
4.  **Rodar o Aplicativo:**
    * Certifique-se de que um emulador ou dispositivo físico esteja conectado e ativo.
    * Execute o comando:
        ```bash
        flutter run
        ```
        
#### 6.3. Credenciais de Teste

Para demonstrar a funcionalidade de denúncia no MVP:

* **Usuário (Simulação):** `[INSIRA UM EMAIL DE TESTE AQUI]`
* **Senha (Simulação):** `[INSIRA UMA SENHA DE TESTE AQUI]`

### 7. 💻 Requisitos do Sistema

| Item | Especificação Mínima |
| :--- | :--- |
| **Sistema Operacional de Destino** | Android 7.0 (Nougat) ou superior / iOS 13.0 ou superior |
| **Versão do Framework** | Flutter SDK 3.0+ |
| **Dependências Chave** | `firebase_core`, `cloud_firestore`, `firebase_storage`, `geolocator`, `camera` |
