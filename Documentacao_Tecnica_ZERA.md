# Documentação Técnica | ZERA

> **Audiência:** engenharia, DevOps, segurança e revisores técnicos.
> **Versão:** 1.0 — 2026-04-26
> **Plataforma alvo (MVP):** iOS 17+ (iPhone) | Backend serverless no Google Cloud.

---

## 1. Visão Arquitetural

### 1.1 Diagrama lógico (alto nível)

```
┌────────────────────────────────────────────┐
│            iPhone (App ZERA)               │
│  ┌──────────────────────────────────────┐  │
│  │ UI (SwiftUI)                         │  │
│  │ Domain (Swift, Combine/async-await)  │  │
│  │ Persistência local: SQLCipher / CoreData│
│  │ Keychain (chaves) | Secure Enclave   │  │
│  │ PHPhotoLibrary  | StoreKit 2         │  │
│  │ URLSession (background)              │  │
│  └──────────────────────────────────────┘  │
└─────────────┬──────────────────────────────┘
              │ TLS 1.3
              ▼
┌────────────────────────────────────────────┐
│              Firebase / GCP                │
│ ┌──────────────────────────────────────┐   │
│ │ Firebase Auth (Sign in with Apple,   │   │
│ │ Passkeys) + App Check                │   │
│ ├──────────────────────────────────────┤   │
│ │ Cloud Functions (mediator API)       │   │
│ │  - emite Signed URLs                 │   │
│ │  - valida receipts StoreKit          │   │
│ │  - gera thumbnails / classifica IA   │   │
│ ├──────────────────────────────────────┤   │
│ │ Firestore: metadados, cota, índices  │   │
│ ├──────────────────────────────────────┤   │
│ │ Cloud Storage (GCS)                  │   │
│ │  - bucket-originais (Standard/Archive)│  │
│ │  - bucket-thumbs   (Standard)        │   │
│ │  - bucket-trash    (Soft delete TTL) │   │
│ ├──────────────────────────────────────┤   │
│ │ Cloud KMS (CMEK) | Secret Manager    │   │
│ │ Cloud Logging | Cloud Monitoring     │   │
│ └──────────────────────────────────────┘   │
└────────────────────────────────────────────┘
```

### 1.2 Decisões arquiteturais (ADRs resumidos)

| # | Decisão | Justificativa |
| :--- | :--- | :--- |
| ADR-01 | Backend em **Google Cloud + Firebase** | Custo competitivo em "hot read", IA pronta (Vertex AI), Firebase Auth + App Check reduzem boilerplate. |
| ADR-02 | Apenas **iOS nativo (Swift/SwiftUI)** no MVP | Acesso pleno a `PHPhotoLibrary`, Secure Enclave, StoreKit 2 e background uploads. |
| ADR-03 | **Thumbnails server-side** via Cloud Functions | Reduz egress (download original sob demanda), padroniza tamanhos, simplifica cliente. |
| ADR-04 | **Signed URLs efêmeros** (≤ 10min) | Evita exposição pública e elimina chaves longas no cliente. |
| ADR-05 | **Camadas Standard + Archive** no GCS | 90% dos ativos são "frios" → Archive. Thumbnails ficam Standard para latência baixa. |
| ADR-06 | Compressão **WebP/AVIF** antes do upload | Reduz armazenamento e egress em ~50%. |
| ADR-07 | **Criptografia gerenciada (CMEK)** como default; **E2EE** como opt-in | Equilíbrio entre suporte a recovery e oferta de zero-knowledge. |

---

## 2. Stack Tecnológico

### 2.1 App iOS

| Camada | Tecnologia |
| :--- | :--- |
| Linguagem | Swift 5.10+ |
| UI | SwiftUI + Combine (com `async/await`) |
| Persistência local | Core Data + SQLCipher (DB cifrado) |
| Acesso a fotos | `PhotosUI` / `PHPhotoLibrary` / `PHAssetChangeRequest` |
| Imagem | `Accelerate`, `Image I/O`, `libwebp`, `libavif` |
| IA local | Core ML (modelos quantizados para classificação) |
| Auth | Firebase Auth, Sign in with Apple, Passkeys (`AuthenticationServices`) |
| Pagamentos | StoreKit 2 |
| Networking | `URLSession` com configuração background |
| Segurança | Keychain, Secure Enclave, ATS, certificate pinning |
| Observabilidade | Firebase Crashlytics + métricas próprias (sem trackers de terceiros) |

### 2.2 Backend / Infra (GCP + Firebase)

| Componente | Uso |
| :--- | :--- |
| **Firebase Auth** | Identidade (Apple, Passkeys). |
| **Firebase App Check** | Atestação do app oficial (DeviceCheck/AppAttest). |
| **Cloud Functions (2nd gen)** | API mediadora: signed URLs, validação de receipts, triggers. |
| **Cloud Storage (GCS)** | Armazenamento de originais e thumbnails. |
| **Firestore** | Metadados (asset, cota, faturamento). |
| **Cloud KMS** | CMEK para criptografia em repouso. |
| **Secret Manager** | Service-account keys, segredos de StoreKit. |
| **Vertex AI / Cloud Vision** | Triagem (comprovante, comida, print, paisagem). |
| **Cloud Logging + Monitoring** | Observabilidade e alertas. |
| **Eventarc** | Disparo de funções em uploads (geração de thumb). |

### 2.3 Ferramentas e processos

- **CI/CD:** GitHub Actions → Fastlane → TestFlight → App Store.
- **Gestão de configuração:** Terraform (infra como código) para GCP.
- **Qualidade:** SwiftLint, SwiftFormat, XCTest, snapshot tests.
- **Segurança contínua:** dependabot, scan SCA, revisão IAM trimestral.

---

## 3. Modelo de Dados (resumo)

### 3.1 Firestore — coleções principais

```
/users/{uid}
  email, plan, storageQuotaBytes, storageUsedBytes,
  encryptionMode ("managed"|"e2ee"), createdAt, updatedAt

/users/{uid}/assets/{assetId}
  origin ("camera"|"whatsapp"|"screenshot"|...),
  category ("personal"|"receipt"|"food"|"meme"|...),
  originalSize, storedSize, mime, hash,
  thumbPath, originalPath, storageClass,
  status ("uploading"|"stored"|"trashed"|"deleted_local"),
  createdAt, archivedAt

/users/{uid}/sessions/{sessionId}
  swipeStats, freedBytes, startedAt, endedAt

/billing/{uid}
  subscriptionId, planId, lastVerifiedAt, status
```

### 3.2 GCS — convenções de bucket

| Bucket | Camada | TTL | Versionamento |
| :--- | :--- | :--- | :--- |
| `zera-originals-{env}` | Standard → Archive (lifecycle 30d) | — | habilitado |
| `zera-thumbs-{env}` | Standard | 365d | desabilitado |
| `zera-trash-{env}` | Standard | 30d (soft delete) | habilitado |

Caminho dos objetos: `users/{uid}/assets/{assetId}/{original|thumb}.{ext}`.

---

## 4. Fluxos Principais

### 4.1 Upload + desvinculação ("Vault")

```
[App] selecionar PHAsset
   │
   ├─ comprimir (WebP/AVIF) localmente
   ├─ calcular SHA-256
   ├─ pedir Signed URL (POST) → Cloud Function
   │     ↳ valida App Check + Auth + cota
   ├─ PUT direto no GCS (bucket-originals)
   ├─ confirmar upload → Cloud Function
   │     ↳ Firestore: status=stored, atualiza cota
   ├─ trigger (Eventarc) → gera thumbnail
   └─ exibir confirmação → solicitar PHAssetChangeRequest.deleteAssets
```

**Garantias:**
- Idempotência por `assetId` + hash.
- Retry com backoff exponencial.
- Background upload via `URLSession`.
- Deleção da galeria nunca ocorre antes de `status == stored`.

### 4.2 Visualização

```
[App] abrir grade
   │
   ├─ ler Firestore (metadados paginados)
   ├─ pedir Signed URLs em lote para thumbs (TTL 5–10 min)
   └─ renderizar thumbs (cache local cifrado)

[App] tocar em uma foto
   ├─ pedir Signed URL para original
   └─ download sob demanda (cache LRU local com tamanho máximo)
```

### 4.3 Compressão Inteligente

```
[App] scan local
   ├─ Core ML classifica (personal | receipt | screenshot | meme)
   ├─ se baixa importância e usuário opt-in:
   │     - gerar versão WebP/AVIF
   │     - apresentar diff "antes/depois"
   │     - PHAssetChangeRequest substitui (criar+deletar com consentimento)
```

### 4.4 Pagamento / cota

```
[App] StoreKit 2 compra → recebe JWS Transaction
   ├─ POST /verifyReceipt → Cloud Function
   │     ↳ valida assinatura JWS, atualiza /billing e /users
   └─ libera UI premium e nova cota
```

---

## 5. Segurança

### 5.1 Cliente (iOS)

- Face ID / Touch ID **obrigatório** a cada abertura (com timeout configurável).
- Passkeys via `ASAuthorizationPlatformPublicKeyCredentialProvider`.
- Chaves locais em **Keychain** (acessibilidade `whenUnlockedThisDeviceOnly`).
- DB local com **SQLCipher** (chave derivada via Secure Enclave).
- **App Transport Security (ATS)** estrito + **certificate pinning** das CFs e GCS.
- Nenhum SDK de tracking/marketing.
- Modo E2EE (opt-in): chave derivada localmente; servidor jamais a recebe.

### 5.2 Servidor / GCP

| Recurso | Configuração |
| :--- | :--- |
| **IAM** | Princípio do menor privilégio. Service accounts dedicadas por função. |
| **App Check** | Bloqueia chamadas que não venham do app oficial assinado. |
| **Signed URLs** | TTL ≤ 10 min, escopo por método (`GET`/`PUT`), restrição por IP quando viável. |
| **Bucket policy** | `Uniform Bucket-Level Access` + `Public Access Prevention`. |
| **Encryption** | CMEK via Cloud KMS, rotação automática (90d). |
| **Object Versioning** | Habilitado em buckets de originals e trash. |
| **Bucket Lock / Retention** | 24–72h em `zera-trash-*` (anti-ransomware). |
| **VPC SC** | Perímetro envolvendo Storage + KMS quando GA permitir. |
| **CORS** | Restrito a origem do app (chamadas vêm via SDK, não browser). |
| **Auditoria** | Cloud Audit Logs + alertas de download anômalo (GuardDuty equivalente em GCP via Security Command Center). |

### 5.3 Modelagem de ameaças (resumo)

| Ameaça | Mitigação |
| :--- | :--- |
| Vazamento de chaves no app | Não há chaves estáticas; tudo via Firebase Auth + App Check + Signed URLs efêmeros. |
| Replay de Signed URL | TTL curto + nonce por solicitação + log centralizado. |
| Roubo de iPhone desbloqueado | Face ID/Touch ID a cada abertura; sessão zera após inatividade. |
| Conta sequestrada | MFA via Passkeys + alertas de novo dispositivo. |
| Ransomware/exclusão maliciosa | Versionamento + retention + soft-delete TTL. |
| Insider threat (operação) | Acesso humano a dados protegido por CMEK + auditoria; modo E2EE elimina acesso operacional. |

---

## 6. Privacidade e LGPD

- **Base legal:** execução de contrato + consentimento explícito (sensíveis).
- **Direitos do titular:** exportação ZIP completa, deleção total irreversível.
- **Retenção:** dados deletados saem dos buckets após TTL; logs de auditoria mantidos por 12 meses.
- **DPA:** contrato com Google Cloud em vigor; Brasil suportado nas regiões `southamerica-east1` (São Paulo) ou `southamerica-west1`.
- **Privacy Manifest (iOS):** declaração das APIs reservadas usadas, sem trackers.

---

## 7. Pipeline de Compressão

| Etapa | Ferramenta | Observação |
| :--- | :--- | :--- |
| Decode | `Image I/O` | Suporta HEIC/JPEG/PNG. |
| Resize | `vImage` (Accelerate) | Hardware-acelerado. |
| Encode | `libwebp` / `libavif` | AVIF preferencial; fallback WebP. |
| Verificação visual | SSIM mínimo (≥ 0,95) | Garante perda imperceptível. |
| Hash | `CryptoKit` SHA-256 | Identificação idempotente. |

---

## 8. Estimativa de Custo (referencial — 100 usuários, ~12,5TB)

| Item | Estimativa USD/mês |
| :--- | :--- |
| Archive Storage (~12 TB) | $14,40 |
| Standard Storage (thumbs ~500 GB) | $10,00 |
| Egress moderado | $8,00 |
| Cloud Functions / Vertex AI (uso leve) | ~$5,00 |
| Firebase Auth (Spark) | $0,00 |
| **Total estimado** | **~$37–40 USD/mês** |

> Créditos iniciais GCP (US$ 300) costumam cobrir os primeiros ~8–10 meses nessa escala.

---

## 9. Observabilidade

- **Crashlytics** para crashes do app.
- **Cloud Logging** com sinks para BigQuery (logs estruturados de Cloud Functions).
- **Cloud Monitoring** com SLOs:
  - Disponibilidade da CF de Signed URL ≥ 99,9%.
  - Latência P95 da listagem de thumbs ≤ 500ms.
  - Taxa de erro de upload < 1%.
- **Alertas:** Pub/Sub → e-mail/Slack para custo anormal, taxa de erro, downloads atípicos.

---

## 10. Estratégia de Testes

| Nível | Cobertura |
| :--- | :--- |
| Unitário (XCTest) | Domain, repositórios, serviços de criptografia. |
| Snapshot | Telas críticas (onboarding, scan, paywall). |
| Integração | Fluxo upload → thumb → download via emuladores Firebase. |
| E2E (UI Tests) | Onboarding completo, primeira limpeza, compra. |
| Carga | Cloud Functions com k6 (signed URLs / verifyReceipt). |
| Segurança | SAST/SCA em CI; revisão IAM e DAST trimestral. |

---

## 11. Plano de Deploy

1. **Ambientes:** `dev`, `staging`, `prod` (cada um com projeto GCP isolado).
2. **Infra:** Terraform aplicado via GitHub Actions com aprovação manual em `prod`.
3. **App:** TestFlight para `staging`; release na App Store em fases (1% → 10% → 100%).
4. **Migrações Firestore:** scripts versionados; janelas curtas; nunca destrutivos sem backup.
5. **Rollback:** versão anterior no TestFlight; flags remotas (Remote Config) para desligar features problemáticas.

---

## 12. Compliance App Store

- Diretrizes 5.1.1 / 5.1.2 (privacidade, dados sensíveis).
- Consentimento explícito para acesso a fotos com texto claro de uso.
- Deleção de assets da biblioteca apenas após confirmação do usuário.
- Justificativa para uso de APIs reservadas (Privacy Manifest).
- Cobrança exclusivamente via StoreKit 2 (sem links externos para pagamento).

---

## 13. Roadmap Técnico

| Sprint | Entregáveis |
| :--- | :--- |
| 1–2 | Esqueleto SwiftUI, Firebase Auth, App Check, Firestore, scaffolding Terraform. |
| 3–4 | Pipeline de upload com signed URL + integridade SHA-256. |
| 5–6 | Geração de thumbs (Eventarc + CF) + grade com cache local. |
| 7 | StoreKit 2 + verificação server-side + planos 50/200GB. |
| 8 | Compressão WebP/AVIF local + fluxo de substituição opt-in. |
| 9 | Sessão de swipe (gamificação) + relatórios de economia. |
| 10 | Hardening (pinning, auditoria), submissão TestFlight. |
| 11–12 | Beta fechado com 100 usuários + ajustes; submissão App Store. |

---

## 14. Riscos Técnicos

| Risco | Mitigação |
| :--- | :--- |
| Custo de egress sair do controle | Thumbs agressivos, lifecycle Archive, alertas de orçamento. |
| Latência de Archive ao recuperar original | Pré-aquecer (mover para Standard) quando o usuário clica em "Baixar". |
| Falha de upload em redes ruins | URLSession background + retomada por chunk + fila idempotente. |
| Corrupção de DB local | Backups locais incrementais + reidratação a partir de Firestore. |
| Rejeição na App Review | Consentimentos explícitos, sem deleção silenciosa, política clara. |

---

## 15. Apêndice — Convenções

- **Nomes de buckets:** `zera-{role}-{env}` (`originals|thumbs|trash`, `dev|stg|prod`).
- **Headers obrigatórios em chamadas:** `X-App-Check-Token`, `Authorization: Bearer <Firebase JWT>`.
- **IDs:** UUIDv7 para `assetId` (ordenável temporalmente).
- **Versionamento de API:** prefixo `/v1/` em todas as Cloud Functions HTTP.
- **Logs:** sempre em JSON estruturado (`severity`, `uid`, `assetId`, `requestId`).
