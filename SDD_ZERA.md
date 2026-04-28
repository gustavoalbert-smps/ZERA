# SDD — Spec Driven Development | ZERA

> **Projeto:** ZERA — Cofre Inteligente de Fotos para iOS
> **Versão do documento:** 1.0
> **Data base:** 2026-04-26
> **Status:** Discovery aprovado | Pré-MVP

---

## 1. Identidade do Produto

| Campo | Valor |
| :--- | :--- |
| Nome | **ZERA** |
| Origem semântica | "Zerar" o armazenamento / contador de espaço cheio |
| Plataforma alvo (MVP) | iOS (iPhone) |
| Categoria App Store | Utilitários / Produtividade |
| Posicionamento | Cofre inteligente que libera espaço real no iPhone, fora do ecossistema iCloud |
| Público primário | Usuários de iPhone com armazenamento lotado, frustrados com o iCloud |

---

## 2. Problema (Problem Statement)

O recurso "Otimizar Armazenamento" da Apple é uma caixa preta: o iOS decide o que apagar/manter por algoritmos opacos, e o iCloud opera por **espelhamento** (apagou no iPhone, apagou na nuvem). O usuário fica sem espaço local mesmo pagando iCloud, com a falsa sensação de que ainda há fotos originais no aparelho. Não existe um fluxo confiável de **arquivamento real** com **desvinculação total** da galeria.

### 2.1 Restrições de plataforma identificadas
- **Sandbox iOS:** Não é possível alterar o comportamento interno do sistema de arquivos do iOS nem do iCloud.
- **`PHPhotoLibrary`:** Substituições silenciosas não são permitidas — qualquer remoção/alteração exige consentimento explícito do usuário.
- **Custos de nuvem em USD** com receita em BRL → margem altamente sensível a câmbio e egress.

---

## 3. Visão e Proposta de Valor

ZERA é o **"Cofre Inteligente"** que o iCloud não consegue ser. O app retira fotos da galeria do iOS, armazena-as em nuvem própria (Google Cloud Storage) com criptografia, e permite que o usuário **delete de verdade** os originais do iPhone — mantendo apenas miniaturas locais para visualização.

> Slogan funcional: *"Privacidade e espaço livre que o iCloud não te dá."*

---

## 4. Pilares Funcionais (Capability Model)

### 4.1 Pilar 1 — Vault (Desvinculação Total)
- Mover foto/vídeo da galeria iOS para o GCS.
- Confirmar upload íntegro (hash + verificação).
- Solicitar deleção definitiva da galeria via `PHPhotoLibrary` com consentimento explícito.
- Preservar localmente apenas metadados + miniatura comprimida (WebP/AVIF).

### 4.2 Pilar 2 — Downsampling Seletivo
- Análise via IA local para classificar "baixa importância" (prints, recibos, fotos de comida, prints de redes sociais).
- Pipeline de redução de resolução/qualidade (ex.: 5MB → 300KB).
- Salvar versão otimizada + pedir permissão para deletar o original.

### 4.3 Pilar 3 — Gamificação do Descarte ("Tinder de Fotos")
- Sessão diária de ~1 minuto: swipe para esquerda (lixo) ou direita (Vault).
- Foco prioritário em **vídeos longos** e mídia repetida (maiores "vilões" de espaço).
- Ranking semanal dos 10 maiores ofensores de armazenamento.

### 4.4 Pilar 4 — IA de Triagem Real
- Classificação por categorias: foto pessoal, comida, comprovante, print, documento, paisagem.
- Sugestão automática: deletar, comprimir, converter para PDF.
- Conversão lote → PDF para comprovantes/documentos.

### 4.5 Pilar 5 — Transparência de Armazenamento
- Painel detalhado: quanto cada origem ocupa (WhatsApp, prints, vídeos longos, fotos duplicadas).
- Simulação de economia: "se você deletar X, libera Y GB".
- Relatório de privacidade: log de acessos do próprio usuário.

---

## 5. Especificação por Funcionalidade

### EPIC 1 — Onboarding e Autenticação

#### F-1.1 Autenticação biométrica
- **Como** usuário,
- **Quero** entrar no app via Face ID / Touch ID,
- **Para** garantir que minhas fotos não sejam acessadas se alguém pegar meu iPhone desbloqueado.
- **Aceitação:**
  - [ ] Face ID/Touch ID obrigatório a cada abertura do app.
  - [ ] Fallback via Passkey (não senha tradicional).
  - [ ] Sign-in with Apple disponível como provedor de identidade.

#### F-1.2 Permissões iOS
- **Aceitação:**
  - [ ] Solicitar permissão completa de `PHPhotoLibrary` com texto justificativo claro.
  - [ ] Tratar negativa parcial (acesso limitado) com fluxo degradado.
  - [ ] Solicitar notificações para reportar progresso de upload em background.

---

### EPIC 2 — Scan e Diagnóstico (Free Tier)

#### F-2.1 Scan inicial
- Listar todos os ativos da galeria, agrupando por categoria, tamanho e data.
- **Aceitação:**
  - [ ] Tempo de scan ≤ 60s para bibliotecas até 20.000 itens.
  - [ ] Identificar duplicadas, similares, vídeos > 1min, prints, recibos.
  - [ ] Mostrar projeção de economia em GB **antes** do paywall.

#### F-2.2 Painel de "Vilões"
- **Aceitação:**
  - [ ] Top 10 maiores arquivos da semana.
  - [ ] Quebra por origem (Câmera, WhatsApp, Screenshots, etc.).
  - [ ] Cálculo de "ganho potencial" por ação sugerida.

---

### EPIC 3 — Cofre / Vault

#### F-3.1 Upload seguro para GCS
- **Aceitação:**
  - [ ] Upload chunked com retry automático.
  - [ ] Verificação de integridade (hash SHA-256) antes de marcar como "salvo".
  - [ ] Estado idempotente: re-upload nunca duplica objeto no bucket.
  - [ ] Funciona em background (`URLSession` background config).

#### F-3.2 Deleção segura da galeria
- **Aceitação:**
  - [ ] Só executa `PHAssetChangeRequest.deleteAssets` após confirmação de upload + integridade.
  - [ ] Lote configurável; usuário aprova explicitamente.
  - [ ] Log auditável local (e remoto cifrado) de cada deleção.

#### F-3.3 Visualização via miniaturas
- **Aceitação:**
  - [ ] Toda navegação pós-upload usa thumbnails (≤ 50KB cada).
  - [ ] Original só baixa sob demanda explícita ("Baixar qualidade total").
  - [ ] Miniatura local fica em DB criptografado (SQLCipher ou equivalente).

---

### EPIC 4 — Compressão Inteligente

#### F-4.1 Pipeline de downsampling
- **Aceitação:**
  - [ ] Conversão JPEG/HEIC → WebP/AVIF antes do upload.
  - [ ] Redução média ≥ 50% sem perda visível em itens classificados como baixa importância.
  - [ ] Usuário sempre vê o "antes/depois" antes de aprovar substituição local.

#### F-4.2 Conversão lote para PDF
- **Aceitação:**
  - [ ] Converter N comprovantes/prints em 1 PDF.
  - [ ] Oferecer deleção dos originais após confirmação do PDF.

---

### EPIC 5 — Gamificação (Swipe)

#### F-5.1 Sessão diária
- **Aceitação:**
  - [ ] Fila priorizada: maiores arquivos, vídeos longos, similares.
  - [ ] Esquerda = lixo / Direita = Vault / Cima = pular.
  - [ ] Resumo final da sessão com economia obtida.

---

### EPIC 6 — Monetização

#### F-6.1 Paywall de Ação (Freemium)
- **Aceitação:**
  - [ ] Scan + diagnóstico são 100% gratuitos.
  - [ ] Acima de 2GB de limpeza/upload, exige assinatura ativa.
  - [ ] Free trial de 7 dias após o usuário visualizar o "ganho potencial".

#### F-6.2 Tiered Storage
- **Plano Básico — 50GB:** R$ 7,90/mês.
- **Plano Médio — 200GB:** R$ 17,90/mês.
- (Planos futuros: 500GB Pro, Anual com desconto.)
- **Aceitação:**
  - [ ] Compras gerenciadas via StoreKit 2.
  - [ ] Validação server-side de receipt.
  - [ ] Bloqueio de upload quando cota é excedida (sem perder dados existentes).

---

### EPIC 7 — Privacidade e Conformidade

- [ ] Sem SDKs de marketing/tracking de terceiros (Facebook, Google Analytics, etc.).
- [ ] Nutrition Labels da App Store: declaração mínima honesta.
- [ ] Política de privacidade pública e clara.
- [ ] LGPD: portabilidade (export ZIP) e eliminação total sob demanda.

---

## 6. Requisitos Não-Funcionais (NFRs)

| Categoria | Requisito |
| :--- | :--- |
| **Disponibilidade** | 99,5% mensal para leitura de thumbnails. |
| **Latência** | Listagem de thumbnails ≤ 500ms (P95). Download de original ≤ 3s para arquivos ≤ 10MB em 4G. |
| **Escalabilidade** | Suportar 100 usuários no MVP, com rota arquitetural para 10.000 sem reescrita. |
| **Segurança** | Criptografia em trânsito (TLS 1.3) e repouso (CMEK). Signed URLs ≤ 10 min. |
| **Privacidade** | Zero-knowledge opcional (chave no Keychain do iPhone). |
| **Resiliência** | Upload retomável. Versionamento de objetos no GCS. Bucket Lock para janela mínima. |
| **Custo** | Custo por usuário ≤ US$ 0,35/mês na faixa de 100 usuários. |

---

## 7. Fora de Escopo (Non-Goals) — MVP

- Versão Android.
- Versão Web/desktop.
- Compartilhamento social entre usuários.
- Edição de fotos (apenas otimização).
- Backup de outros tipos de mídia (documentos arbitrários, áudio).
- Família/contas multi-usuário em um mesmo plano.

---

## 8. Premissas

1. Usuário aceita migrar fotos para fora do iCloud em troca de espaço real.
2. App Store Small Business Program ativo (taxa Apple 15%).
3. Câmbio de referência R$ 5,00/USD na modelagem inicial.
4. 90% das fotos do usuário são "frias" e podem ir para Archive.
5. Compressão WebP/AVIF reduz armazenamento em ~50% em média.

---

## 9. Riscos e Mitigações

| Risco | Severidade | Mitigação |
| :--- | :--- | :--- |
| Custo de egress descontrolado | Alta | Thumbnails agressivos; download original sob demanda; cache local. |
| Perda de chave E2EE pelo usuário | Alta | Modo "gerenciado" como default; E2EE estrito como opt-in com avisos claros. |
| Rejeição na App Review (deleção da galeria) | Média | Consentimento explícito por lote; copy alinhado às guidelines da Apple. |
| Câmbio adverso (USD↑) | Média | Plano anual antecipa caixa; reavaliar preços trimestralmente. |
| Concorrência de "limpadores" baratos | Média | Diferenciação via Vault real + privacidade auditável. |

---

## 10. Métricas de Sucesso (MVP — 100 primeiros usuários)

| Métrica | Meta |
| :--- | :--- |
| Conversão Free → Trial | ≥ 35% |
| Conversão Trial → Pago | ≥ 25% |
| Churn mensal | ≤ 5% |
| GB médio liberado por usuário no 1º uso | ≥ 5GB |
| NPS pós-30 dias | ≥ 50 |
| Custo de infra por usuário | ≤ US$ 0,35 |
| Tempo até primeira limpeza concluída | ≤ 10 min após instalar |

---

## 11. Roadmap Resumido

| Fase | Entregáveis |
| :--- | :--- |
| **F0 — Discovery** *(concluído)* | Levantamento técnico + financeiro. |
| **F1 — Protótipo (4–6 sem)** | Telas core (onboarding, scan, vault, paywall). |
| **F2 — MVP TestFlight (8–10 sem)** | Vault + Compressão + Paywall + 50/200GB. |
| **F3 — Lançamento App Store (12 sem)** | Submissão + campanhas para 100 primeiros usuários. |
| **F4 — Pós-MVP** | IA de triagem avançada, Gamificação completa, Conversão PDF. |

---

## 12. Estratégia de Aquisição (100 primeiros usuários)

1. **Conteúdo curto (TikTok / Reels):** vídeos com gancho na notificação "armazenamento cheio".
2. **Comunidades (Reddit, grupos Facebook):** abordagem como dev resolvendo dor própria + convite TestFlight.
3. **Beta fechado / Lista de espera:** 50% off vitalício para fundadores.
4. **Micro-influenciadores (5k–15k):** licença Lifetime em troca de review honesta.

---

## 13. Glossário (resumido)

- **Vault:** cofre digital — armazenamento externo desvinculado da galeria.
- **Thumbnail:** miniatura comprimida usada para navegação local.
- **Signed URL:** link temporário e assinado para acesso a objeto na nuvem.
- **CMEK:** Customer-Managed Encryption Keys.
- **Egress:** tráfego de saída da nuvem (custo de download).
- **Cold Storage / Archive:** camada barata para arquivos raramente acessados.

---

## 14. Aprovação do Spec

| Papel | Nome | Decisão | Data |
| :--- | :--- | :--- | :--- |
| Product Owner | — | — | — |
| Tech Lead | — | — | — |
| Security Reviewer | — | — | — |
