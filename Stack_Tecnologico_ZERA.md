# Stack Tecnológico | ZERA

> **Projeto:** ZERA — Cofre Inteligente de Fotos para iOS
> **Versão:** 1.0
> **Data base:** 2026-04-28
> **Status:** Definições aprovadas pré-MVP
> **Audiência:** engenharia, DevOps, segurança, gestão técnica.

---

## 1. Resumo Executivo

Documento consolida as escolhas tecnológicas para desenvolvimento do MVP do ZERA, alinhadas com o `SDD_ZERA.md` e `Documentacao_Tecnica_ZERA.md`. As decisões priorizam: privacidade nativa do iOS, custo competitivo de nuvem, time-to-market via ecossistema Firebase/GCP, e zero dependência de SDKs de tracking.

### 1.1 Decisões-chave

| Área | Decisão |
| :--- | :--- |
| Plataforma cliente | iOS nativo (Swift 6 + SwiftUI), iOS 17+ |
| Backend | Google Cloud Platform + Firebase |
| Linguagem das Cloud Functions | **TypeScript (Node.js 20)** |
| Formato de imagem comprimida | **AVIF preferencial; WebP fallback** |
| Persistência local de metadados | **SwiftData** |
| Cache local cifrado de thumbnails | **SQLCipher** |
| Modo de criptografia padrão | CMEK gerenciado (Cloud KMS) |
| Modo opt-in | E2EE com chave em Secure Enclave |
| Distribuição & pagamentos | TestFlight → App Store + StoreKit 2 |
| Região GCP | `southamerica-east1` (São Paulo) |

---

## 2. Stack do Cliente iOS

### 2.1 Linguagem e Frameworks Base

| Camada | Tecnologia | Versão Mínima | Justificativa |
| :--- | :--- | :--- | :--- |
| Linguagem | **Swift** | 6.0+ | Strict concurrency, data-race safety nativa. |
| UI | **SwiftUI** | iOS 17+ | Baseline `@Observable` macro, melhor perf. |
| Reatividade | **Observation framework** | iOS 17+ | Substitui `ObservableObject`, menor overhead. |
| Navegação | **NavigationStack** | iOS 16+ | Type-safe, deep-link ready. |
| Concorrência | **async/await + Actors** | Swift 5.5+ | Garantia de safety em uploads paralelos. |
| Build system | **Swift Package Manager (SPM)** | Nativo | Sem CocoaPods. |
| Geração de projeto | **XcodeGen** | 2.40+ | `project.yml` versionável; evita merge-conflict no `.xcodeproj`. |

### 2.2 Acesso à Galeria e Mídia

| Componente | Uso |
| :--- | :--- |
| `PhotosUI` / `PHPhotoLibrary` | Listagem e leitura de assets. |
| `PHAsset` / `PHAssetResource` | Acesso ao binário original (full-res). |
| `PHAssetChangeRequest` | Deleção segura **com consentimento explícito**. |
| `PHCachingImageManager` | Pré-aquecimento de thumbnails durante scan. |

### 2.3 Pipeline de Imagem

| Etapa | Tecnologia | Observação |
| :--- | :--- | :--- |
| Decode | **Image I/O** (`CGImageSource`) | Suporte HEIC/JPEG/PNG. |
| Resize | **vImage (Accelerate)** | Hardware-acelerado. |
| Encode AVIF | **libavif** via SPM wrapper | Codec primário. |
| Encode WebP | **libwebp** via SPM wrapper | Fallback / dispositivos antigos. |
| Verificação visual | **SSIM ≥ 0,95** | Garantia de perda imperceptível. |
| Hash | **CryptoKit** (SHA-256) | Idempotência de upload. |

### 2.4 Inteligência Artificial Local

| Componente | Uso |
| :--- | :--- |
| **Core ML** | Execução de modelos quantizados de classificação. |
| **Vision** (`VNClassifyImageRequest`) | Categorização (recibo, comida, print, paisagem, pessoal). |
| **Create ML** (offline) | Treino/fine-tuning de classificadores próprios. |

> **Princípio:** Toda triagem de "baixa importância" roda 100% on-device. Vertex AI só é acionado em cenários explícitos (futuro pós-MVP), nunca para classificação de privacidade sensível.

### 2.5 Persistência Local

| Camada | Tecnologia | Conteúdo |
| :--- | :--- | :--- |
| Metadados de assets, sessões, billing | **SwiftData** | Native iOS 17+. Substitui Core Data citado em versões anteriores. |
| Cache cifrado de thumbnails | **SQLCipher** | DB com chave derivada via Secure Enclave. |
| Chaves criptográficas | **Keychain** | `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`. |
| Hardware key store | **Secure Enclave** | Geração e proteção de chaves P-256. |

### 2.6 Autenticação

| Componente | Uso |
| :--- | :--- |
| **Sign in with Apple** | Provedor primário de identidade. |
| **AuthenticationServices (Passkeys)** | `ASAuthorizationPlatformPublicKeyCredentialProvider`. |
| **Firebase Auth iOS SDK** | Bridge entre identidade Apple e Firebase JWT. |
| **LocalAuthentication** (`LAContext`) | Face ID / Touch ID obrigatório a cada abertura. |

### 2.7 Criptografia

| Função | Tecnologia |
| :--- | :--- |
| Hash | **CryptoKit** — `SHA256` |
| Encriptação simétrica | **CryptoKit** — `ChaCha20-Poly1305` |
| Chaves assimétricas (E2EE) | **Secure Enclave** — `P-256` (key wrapping) |
| Envelope encryption (E2EE) | Chave de dados (DEK) ChaCha20 + KEK no Secure Enclave |

### 2.8 Pagamentos

| Componente | Uso |
| :--- | :--- |
| **StoreKit 2** | Compras in-app, gerenciamento de assinaturas. |
| **JWS Transaction** | Validação server-side em Cloud Function. |

### 2.9 Networking

| Componente | Uso |
| :--- | :--- |
| **URLSession** com `URLSessionConfiguration.background` | Uploads em background, retomáveis. |
| **TrustKit** ou pinning manual via `URLSessionDelegate` | Certificate pinning de Cloud Functions e GCS. |
| **App Transport Security (ATS)** | Modo estrito; sem exceções. |

### 2.10 Observabilidade do Cliente

| Componente | Uso |
| :--- | :--- |
| **Firebase Crashlytics** | Crashes e ANRs do app. |
| Métricas customizadas | Latência de scan, taxa de erro de upload, tempo até primeira limpeza. |

> **Não usado:** Nenhum SDK de marketing/analytics de terceiros (Facebook, Google Analytics, Branch, Adjust, Mixpanel, etc.). Conformidade com a promessa de privacidade.

### 2.11 Injeção de Dependências e Qualidade

| Item | Tecnologia |
| :--- | :--- |
| DI | **Factory** ou injeção via inicializador (puro Swift). |
| Lint | **SwiftLint** |
| Format | **SwiftFormat** |
| Testes unitários | **XCTest** + **Swift Testing** (novo framework). |
| Snapshot tests | **ViewInspector** ou `swift-snapshot-testing`. |

---

## 3. Stack Backend (Google Cloud Platform + Firebase)

### 3.1 Identidade e Atestação

| Componente | Uso |
| :--- | :--- |
| **Firebase Auth** | Identidade unificada. Bridges Sign in with Apple. |
| **Firebase App Check** (DeviceCheck/AppAttest) | Atestação que requisições vêm do app oficial assinado. |

### 3.2 API Mediadora

| Componente | Detalhes |
| :--- | :--- |
| **Cloud Functions 2nd gen** | Runtime serverless gerenciado. |
| **Linguagem:** Node.js 20 + TypeScript | Ecossistema Firebase Admin SDK maduro; bibliotecas de imagem (`sharp` / `libvips`) para thumbnails. |
| **Versionamento de API:** prefixo `/v1/` | Em todas as rotas HTTP. |

#### Endpoints principais (MVP)

| Rota | Método | Função |
| :--- | :--- | :--- |
| `/v1/signed-url` | POST | Emite Signed URLs V4 (TTL ≤ 10min) para upload/download. |
| `/v1/upload-confirm` | POST | Atualiza status do asset, recalcula cota. |
| `/v1/verify-receipt` | POST | Valida JWS Transaction do StoreKit 2, atualiza `/billing`. |
| `/v1/quota` | GET | Retorna cota atual do usuário. |
| `/v1/export` | POST | Inicia exportação ZIP (LGPD). |
| `/v1/account/delete` | POST | Eliminação total sob demanda (LGPD). |

#### Triggers Eventarc

| Evento | Função |
| :--- | :--- |
| `google.cloud.storage.object.v1.finalized` no `zera-originals-*` | Gera thumbnail via `sharp`/`libvips`, grava no `zera-thumbs-*`. |

### 3.3 Armazenamento

#### Cloud Storage (GCS) — Buckets

| Bucket | Camada | TTL | Versionamento | Lifecycle |
| :--- | :--- | :--- | :--- | :--- |
| `zera-originals-{env}` | Standard → Archive (30d) | — | habilitado | Lifecycle Standard→Archive automático. |
| `zera-thumbs-{env}` | Standard | 365d | desabilitado | TTL para limpeza após inatividade. |
| `zera-trash-{env}` | Standard | 30d (soft delete) | habilitado | Bucket Lock 24–72h (anti-ransomware). |

Convenção de objeto: `users/{uid}/assets/{assetId}/{original|thumb}.{ext}`.

#### Firestore (Native mode)

Coleções principais:

```
/users/{uid}
/users/{uid}/assets/{assetId}
/users/{uid}/sessions/{sessionId}
/billing/{uid}
```

### 3.4 Criptografia e Segredos

| Componente | Uso |
| :--- | :--- |
| **Cloud KMS (CMEK)** | Chaves gerenciadas; rotação automática a cada 90 dias. |
| **Secret Manager** | Service-account keys, segredos de StoreKit, chaves de assinatura JWS. |

### 3.5 Inteligência Artificial (Servidor)

| Componente | Uso |
| :--- | :--- |
| **Vertex AI** / **Cloud Vision** | Apenas para casos opt-in pós-MVP. Nunca para triagem de privacidade. |

### 3.6 Observabilidade

| Componente | Uso |
| :--- | :--- |
| **Cloud Logging** | Logs estruturados em JSON (`severity`, `uid`, `assetId`, `requestId`). |
| **Cloud Monitoring** | SLOs e alertas. |
| **Error Reporting** | Captura automática de erros das CFs. |
| **BigQuery** (sink opcional) | Análise de logs longos. |

#### SLOs alvo

| Métrica | Alvo |
| :--- | :--- |
| Disponibilidade da CF de Signed URL | ≥ 99,9% mensal |
| Latência P95 da listagem de thumbs | ≤ 500ms |
| Taxa de erro de upload | < 1% |
| Disponibilidade GCS (leitura thumbs) | ≥ 99,5% mensal |

### 3.7 Região

| Item | Decisão |
| :--- | :--- |
| Região primária | `southamerica-east1` (São Paulo) |
| Fallback | `southamerica-west1` (Santiago) — apenas se latência BR degradar |
| Justificativa | Latência mínima para usuários BR + conformidade LGPD com armazenamento local. |

---

## 4. Segurança — Implementação Concreta

### 4.1 Cliente

- Face ID / Touch ID obrigatório a cada abertura, com timeout configurável de inatividade.
- Passkeys via `ASAuthorizationPlatformPublicKeyCredentialProvider`.
- Chaves locais em Keychain com `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`.
- DB local com SQLCipher; chave derivada via Secure Enclave.
- ATS estrito + certificate pinning (Cloud Functions e GCS).
- Modo E2EE opt-in: DEK ChaCha20-Poly1305 envelopada por KEK P-256 no Secure Enclave.

### 4.2 Servidor

| Recurso | Configuração |
| :--- | :--- |
| **IAM** | Princípio do menor privilégio. Service accounts dedicadas por função (uma por CF). |
| **App Check** | Bloqueia chamadas que não venham do app oficial assinado. |
| **Signed URLs V4** | TTL ≤ 10 min, escopo por método (`GET`/`PUT`). |
| **Bucket policy** | `Uniform Bucket-Level Access` + `Public Access Prevention`. |
| **Encryption** | CMEK via Cloud KMS, rotação automática (90d). |
| **Object Versioning** | Habilitado em `originals` e `trash`. |
| **Bucket Lock / Retention** | 24–72h em `zera-trash-*`. |
| **CORS** | Restrito; chamadas vêm via SDK nativo, não browser. |
| **Auditoria** | Cloud Audit Logs + Security Command Center (alertas de download anômalo). |
| **VPC Service Controls** | Perímetro envolvendo Storage + KMS quando GA permitir. |

### 4.3 Headers obrigatórios em chamadas HTTP

```
X-App-Check-Token: <token>
Authorization: Bearer <Firebase JWT>
```

---

## 5. Infraestrutura como Código e DevOps

| Item | Tecnologia |
| :--- | :--- |
| IaC | **Terraform** (provider `google` + `google-beta`) |
| CI/CD app iOS | **GitHub Actions** + **Fastlane** (`gym`, `pilot`, `match`) |
| CI/CD CFs | **GitHub Actions** → `firebase deploy --only functions` |
| CI/CD Terraform | **GitHub Actions** com `plan` automático e `apply` manual em `prod` |
| Secrets em CI | **GitHub OIDC** → **GCP Workload Identity Federation** (zero service-account keys de longa duração) |
| Distribuição app | **TestFlight** → App Store phased release (1% → 10% → 100%) |
| Feature flags | **Firebase Remote Config** |
| Rollback | Versão anterior no TestFlight + Remote Config para desligar features |

### 5.1 Ambientes

`dev`, `staging`, `prod` — cada um em um projeto GCP isolado, com Terraform workspace dedicado.

### 5.2 Estrutura de repositório (proposta)

```
ZERA/
├── ios/                          # Xcode project (gerado via XcodeGen)
│   ├── project.yml
│   ├── ZERA/
│   │   ├── App/
│   │   ├── Features/             # Onboarding, Scan, Vault, Swipe, Paywall
│   │   ├── Core/                 # Auth, Photos, Crypto, Upload, ML, Storage
│   │   └── Resources/
│   └── ZERATests/
├── functions/                    # Cloud Functions 2nd gen — TypeScript
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts
│       ├── signedUrl.ts
│       ├── verifyReceipt.ts
│       ├── confirmUpload.ts
│       ├── thumbGen.ts
│       └── lib/
├── infra/                        # Terraform
│   ├── main.tf
│   ├── buckets.tf
│   ├── kms.tf
│   ├── iam.tf
│   ├── functions.tf
│   ├── firestore.tf
│   └── envs/{dev,stg,prod}/
├── .github/workflows/
│   ├── ios.yml
│   ├── functions.yml
│   └── terraform.yml
└── firestore.rules
```

---

## 6. Bibliotecas de Imagem — Detalhamento

### 6.1 Cliente iOS

| Biblioteca | Uso | Distribuição |
| :--- | :--- | :--- |
| **libavif** | Encode/decode AVIF | SPM wrapper (`SwiftAVIF` ou bind manual) |
| **libwebp** | Encode/decode WebP (fallback) | SPM wrapper (`SDWebImageWebPCoder` para refer.) |
| **vImage** (Accelerate) | Resize/colorspace conversion | Nativo |
| **Image I/O** | Decode HEIC/JPEG/PNG | Nativo |

### 6.2 Servidor (Cloud Functions)

| Biblioteca | Uso |
| :--- | :--- |
| **sharp** (libvips bindings) | Geração de thumbnails. |
| Codec AVIF via libvips | Encode AVIF nativo (libvips ≥ 8.10 já inclui). |

---

## 7. Testes e Qualidade

| Nível | Ferramenta | Cobertura |
| :--- | :--- | :--- |
| Unitário | XCTest + Swift Testing | Domain, repositórios, criptografia. |
| Snapshot | ViewInspector / swift-snapshot-testing | Telas críticas (onboarding, scan, paywall). |
| Integração | Firebase Local Emulator Suite | Fluxo upload → thumb → download. |
| E2E (UI) | XCUITest | Onboarding, primeira limpeza, compra. |
| Carga | **k6** | Cloud Functions (signed URL, verify receipt). |
| SAST/SCA | GitHub Advanced Security + Dependabot | Dependências do app e funcs. |
| DAST | Trimestral | Endpoints públicos das CFs. |
| Revisão IAM | Trimestral | Auditoria do menor privilégio. |

---

## 8. Privacidade, LGPD e Conformidade

| Item | Implementação |
| :--- | :--- |
| Base legal | Execução de contrato + consentimento explícito (sensíveis). |
| Direitos do titular | Exportação ZIP (`/v1/export`) + deleção total (`/v1/account/delete`). |
| Retenção | TTL nos buckets + logs de auditoria mantidos por 12 meses. |
| DPA | Contrato com Google Cloud em vigor. |
| Privacy Manifest (iOS) | Declaração de APIs reservadas; ausência de trackers. |
| App Store Nutrition Labels | Honestos: "Data not collected" exceto crash logs anonimizados. |
| Diretrizes 5.1.1 / 5.1.2 | Consentimento explícito para acesso a fotos. |

---

## 9. Premissas e Pontos de Atenção

1. **AVIF como default** depende de iOS 16+ para encode/decode hardware-acelerado em alguns chips. Fallback automático para WebP em casos não suportados.
2. **SwiftData** ainda é jovem (introduzido iOS 17) — bugs conhecidos exigem monitoramento. Estratégia de migração documentada caso necessário voltar a Core Data.
3. **E2EE estrito** elimina recuperação de chave: se o usuário perder o iPhone sem ter exportado a chave de recuperação, as fotos são irrecuperáveis. Fluxo opt-in com avisos triplos antes da ativação.
4. **Custo de egress** é o maior risco financeiro: mitigado por thumbnails agressivos, lifecycle Archive, alertas de orçamento no Cloud Billing.
5. **Cold start de Cloud Functions** em Node.js 20: aceitável para o MVP. Migração para Go será reavaliada se P95 da CF de signed URL ultrapassar 800ms sustentadamente.

---

## 10. Stack Definitivo — Tabela Mestra

| Camada | Tecnologia |
| :--- | :--- |
| **Linguagem cliente** | Swift 6 |
| **UI cliente** | SwiftUI + Observation |
| **Build cliente** | XcodeGen + SPM |
| **Persistência local** | SwiftData (metadados) + SQLCipher (cache cifrado) |
| **Crypto cliente** | CryptoKit + Secure Enclave |
| **Auth cliente** | Sign in with Apple + Passkeys + Firebase Auth |
| **Pagamentos** | StoreKit 2 |
| **Imagem cliente** | Image I/O + vImage + libavif (+ libwebp fallback) |
| **ML cliente** | Core ML + Vision |
| **Net cliente** | URLSession background + TrustKit |
| **Crash cliente** | Firebase Crashlytics |
| **Backend runtime** | Cloud Functions 2nd gen — Node.js 20 + TypeScript |
| **Imagem servidor** | sharp / libvips |
| **DB servidor** | Firestore (Native mode) |
| **Storage servidor** | GCS (Standard + Archive lifecycle) |
| **Crypto servidor** | Cloud KMS (CMEK) + Secret Manager |
| **Atestação** | Firebase App Check |
| **Observabilidade** | Cloud Logging + Monitoring + Crashlytics |
| **Região** | `southamerica-east1` |
| **IaC** | Terraform |
| **CI/CD** | GitHub Actions + Fastlane + Firebase CLI |
| **Distribuição** | TestFlight → App Store phased release |
| **Feature flags** | Firebase Remote Config |

---

## 11. Próximas Entregas Técnicas

1. Scaffold do repositório (`ios/`, `functions/`, `infra/`, `.github/workflows/`).
2. `project.yml` (XcodeGen) com Targets `ZERA`, `ZERATests`, `ZERAUITests`.
3. Skeleton TypeScript das Cloud Functions com `signedUrl`, `verifyReceipt`, `thumbGen`.
4. Terraform inicial: buckets, KMS, IAM, Firestore rules.
5. Workflows GitHub Actions com OIDC para GCP.
6. Documento de threat model expandido (anexo a `Documentacao_Tecnica_ZERA.md`).

---

## 12. Aprovação

| Papel | Nome | Decisão | Data |
| :--- | :--- | :--- | :--- |
| Product Owner | — | — | — |
| Tech Lead | — | — | — |
| Security Reviewer | — | — | — |
