# Kite Ninja no iPhone — diagnóstico, xtool e plano técnico

> **Estado:** plano aprovado para documentação (17/11/2026). **Nada foi
> implementado.** Nenhuma dependência instalada, nenhum código do app alterado,
> nenhum deploy. Cada etapa da seção 12 só começa com autorização do dono.
>
> Base: repositório no commit `0448411` (16/11/2026). Fontes externas na
> seção 15, com o que foi confirmado e o que ainda precisa ser conferido.

---

## 1. Resumo executivo

- O Kite Ninja **é um site** (Next.js 16 + React 19 na Vercel). O app Android é
  uma casca Capacitor que só abre `https://kiteninja.vercel.app`
  (`capacitor.config.ts:7-8`), com **uma** peça nativa: o rastreamento de
  downwind com a tela apagada (1.518 linhas de Java).
- No iPhone o app **já roda** como PWA instalada pela tela de início
  (`app/layout.tsx:43-107`), com push. O que falta é **GPS com a tela
  bloqueada** — limite da plataforma, registrado em
  `docs/PUSH-E-RASTREIO-NO-IPHONE.md`.
- **Decisão:** não usar xtool para compilar. Manter Next.js + Capacitor e
  criar o lado iOS do Capacitor, compilado num Mac **na nuvem** (GitHub Actions
  `macos-26`, gratuito porque o repositório é público), com um plugin Swift de
  rastreamento que expõe **a mesma interface** do plugin Android.
- Reaproveitamento: interface, APIs, banco e armazenamento **100%**; a lógica de
  decisão do rastreamento e a interface TypeScript do plugin **100%**; o código
  nativo novo é só o equivalente iOS do serviço Java.
- O xtool tem um uso possível e restrito: **instalar** no iPhone, pelo Windows e
  com Apple ID gratuito, o app compilado na nuvem (validade de 7 dias), para os
  testes de GPS antes de pagar a conta Apple. É opcional (seção 5.4).

---

## 2. Estado atual do projeto

| Item | O que existe | Evidência |
|---|---|---|
| Objetivo | previsão de vento por spot, mapa, diário de velejos com trilha GPS, feed, chat, eventos, downwind ao vivo, SOS, anúncios, painel admin | `views/`, `app/api/` |
| Plataformas | Web/PWA; Android (casca Capacitor + rastreamento nativo); **sem pasta `ios/`** | `android/`, `capacitor.config.ts` |
| Código | ~60 mil linhas TS: `app` 16,5k, `components` 18,7k, `lib` 15,5k, `views` 6,8k, `context` 2,8k | contagem em 16/11 |
| Testes | 1.381 (vitest; rotas reais contra PGlite); CI só Ubuntu | `lib/*.test.ts`, `.github/workflows/ci.yml` |
| Distribuição Android | APK por download direto (fora da Play Store) | `app/api/download/android/route.ts` |
| iPhone hoje | PWA com push; GPS só com a tela acesa (status amarelo) | `docs/PUSH-E-RASTREIO-NO-IPHONE.md` |

## 3. Stack tecnológica real

- **Interface/servidor:** Next.js 16.4.6, React 19.2, TypeScript, Tailwind; estado em React Context (`context/KiteDataContext.tsx`, `AuthContext.tsx`, `DownwindContext.tsx`).
- **Dados:** Neon Postgres (`@neondatabase/serverless`); fotos no Vercel Blob.
- **Login:** senha (bcrypt) + cookie de sessão httpOnly (`lib/auth.ts`); token de rastreio separado, Bearer, 24 h, guardado como hash (`lib/trackingToken.ts:38-57`).
- **Push:** Web Push/VAPID (`web-push`) e Firebase Admin para o Android (`lib/push.ts:233`).
- **Mapas:** Leaflet. **Previsão:** Open-Meteo.
- **Nativo (só Android):** Capacitor 8.5.3, `@capacitor/push-notifications` 8.0.1, e o rastreador:
  `RastreioDownwindService.java` (601), `TrackingQueueDatabase.java` (258),
  `TrackingStateStore.java` (171), `TrackingRetryPolicy.java` (68),
  `DownwindTrackerPlugin.java` (384).

## 4. Diagnóstico do Windows

Não executado: a análise rodou num servidor na nuvem, sem acesso ao computador
do dono. Comandos **só de leitura** para o dono rodar e enviar o resultado:

```powershell
winver; Get-ComputerInfo -Property OsName,OsVersion,CsProcessors,CsTotalPhysicalMemory
Get-PSDrive C | Select-Object Used,Free
wsl --status; wsl -l -v
node -v; npm -v; git --version
Get-Service "Apple Mobile Device Service" -ErrorAction SilentlyContinue
usbipd --version
```

```bash
# dentro do WSL, se existir
lsb_release -a; nproc; free -h; df -h ~
swift --version; which usbmuxd ideviceinfo xtool
```

Para o plano recomendado o Windows **não precisa de nada novo**: o build
acontece no GitHub. Só a rota opcional da seção 5.4 exige WSL + usbipd + xtool.

## 5. Viabilidade do xtool

### 5.1 O que ele é (código-fonte, commit `5318ebc`, 16/11/2026)

- Compila **pacote SwiftPM** (`Package.swift` + `xtool.yml`) em app iOS, assina
  e instala, em Linux ou WSL (`Documentation/xtool.docc/Installation-Linux.md`).
- Requer Swift 6.4, `usbmuxd`, USB repassado ao WSL (`usbipd`) e o
  **`Xcode.xip` 27.1 baixado com Apple ID** (de onde extrai o SDK).
- Login: chave de API (conta paga) ou e-mail+senha via **APIs privadas** da Apple
  (o próprio doc sugere Apple ID descartável).
- Não lê `.xcodeproj`; sem ibtool (storyboards); erro aberto do actool no WSL
  (issue #310); `.xcframework` com correções em aberto (#198). Não envia para a
  App Store.

### 5.2 Com o Kite Ninja

**Incompatível para compilar.** O lado iOS do Capacitor é um projeto Xcode, e o
Capacitor 8 declara: "To build iOS apps, you will need macOS", Xcode ≥ 26.

### 5.3 Por que não uma casca SwiftUI via xtool

Funcionaria tecnicamente (WKWebView abrindo o site), mas seria um **segundo
app nativo**, sem a ponte Capacitor que o Android já usa — duas cascas
diferentes para manter, e o plugin de rastreio teria de ser escrito para uma
ponte própria. Rejeitada.

### 5.4 Uso opcional: só para INSTALAR

`xtool install App.ipa` reassina qualquer `.ipa` com a conta salva e instala
via USB (`Sources/XKit/Integration/IntegratedInstaller.swift:195-306`,
`AutoSigner`). Assim:

1. o GitHub Actions compila um `.ipa` de dispositivo **sem assinatura**;
2. no Windows (WSL), `xtool install KiteNinja.ipa` assina com Apple ID gratuito
   e instala no iPhone.

Limites: validade de **7 dias**, até 3 apps/3 aparelhos, prefixo no bundle ID
(`XTL-…`), login por APIs privadas. O modo de segundo plano de localização é
chave do `Info.plist`, não *entitlement*, então **em princípio** funciona com
conta gratuita — **a validar**; push (`aps-environment`) não deve funcionar.
Serve para os testes de GPS da seção 9 antes de pagar a conta Apple; não é
caminho de distribuição.

---

## 6. Compilar, instalar, assinar, distribuir — quatro coisas diferentes

| | O que é | Precisa de | Instala no iPhone? | Kite Ninja |
|---|---|---|---|---|
| **Build de simulador** | `xcodebuild -sdk iphonesimulator`, sem assinatura (`CODE_SIGNING_ALLOWED=NO`) | macOS + Xcode (o do GitHub) | **Não** — só roda no Simulador, dentro do Mac | Etapa 1: prova que o projeto compila e abre |
| **Build de dispositivo** | `-sdk iphoneos`, arquitetura arm64 | macOS + Xcode | só depois de **assinado** | Etapa 1b: `.ipa` sem assinatura |
| **Assinatura** | certificado + perfil de provisionamento + *entitlements* | Apple ID gratuito (7 dias) **ou** Apple Developer Program | — | Gratuita via xtool (5.4) ou paga no CI (chave da App Store Connect) |
| **Instalação no aparelho** | colocar o app assinado no iPhone | cabo + Mac (Xcode), **ou** cabo + WSL (xtool), **ou** TestFlight | sim | TestFlight não precisa de cabo nem de Mac |
| **TestFlight** | distribuição de teste pela Apple | conta paga; build enviado à App Store Connect | sim, pelo app TestFlight | interno: sem revisão; externo: 1ª build passa por revisão beta |
| **App Store** | publicação | conta paga + revisão completa | sim | Etapa 5 |

---

## 7. GPS com a tela bloqueada — iOS × serviço Java do Android

### 7.1 O que o Android faz hoje

| Comportamento | Implementação | Evidência |
|---|---|---|
| Continua com tela apagada e app fechado | Foreground Service tipo `location`, `START_STICKY` | `RastreioDownwindService.java:203,223` |
| Continua se o app for removido dos recentes | `onTaskRemoved` mantém o serviço | `:233-236` |
| Frequência | Fused Location, alta precisão, 45 s (mín. 30 s) | `:78-79,357-361` |
| Fila offline persistente | SQLite `pending_positions` | `TrackingQueueDatabase.java:25-32` |
| Esvazia ao voltar a rede | `NetworkCallback` + lotes de 20, um POST por ponto | `:313-327,467` |
| Repetição | backoff 5 s → 60 s; não desiste por falha comum | `TrackingRetryPolicy.java:12-14,66` |
| Envio | `POST /api/downwind/{id}/posicoes`, Bearer (token de rastreio), `registradoEm` original | `:517-540` |
| Para sozinho | usuário, 401/403 (token revogado) ou 8 h | `:61-75,82,487` |
| Energia | wake lock parcial só durante o POST | `:520-528` |

### 7.2 Como o iOS se comporta

> Fatos desta subseção vêm da documentação de Core Location; a página de
> referência não carregou na pesquisa e **devem ser conferidos** na Etapa 3
> (ver seção 15).

| Comportamento | iOS | Consequência para o Kite Ninja |
|---|---|---|
| Serviço em primeiro plano | **não existe**. O equivalente é `CLLocationManager` com `UIBackgroundModes: location` e `allowsBackgroundLocationUpdates = true` | o app continua recebendo posições com a tela bloqueada enquanto o processo estiver vivo |
| Autorização | iOS 17+: rastreio iniciado em primeiro plano continua em segundo plano com "Durante o uso" se houver `CLBackgroundActivitySession`; "Sempre" não é necessário | pedir só "Durante o uso" simplifica a revisão da Apple |
| Indicador | barra/ícone azul de localização em segundo plano, sempre visível | aceitável e até desejável (segurança) |
| Pausa automática | `pausesLocationUpdatesAutomatically` é `true` por padrão | **definir `false`**, senão o iOS pausa em trechos lentos (deriva parada) |
| Tipo de atividade | `activityType` (`.otherNavigation` ou `.fitness`) | escolher no teste; afeta filtragem |
| Intervalo | não há "a cada 45 s"; o iOS entrega por distância | filtrar no Swift: aceitar no máx. 1 ponto a cada 30–45 s, `distanceFilter` ~10–20 m |
| JavaScript | o WKWebView **é suspenso** em segundo plano | **toda** a lógica (fila, envio, repetição) tem de ser Swift — como o Android já faz em Java |
| **Usuário fecha o app no seletor** | o iOS **encerra o rastreio** e não reabre | diferença real para o Android: a interface precisa avisar "não feche o app pelo seletor durante a travessia" |
| Sistema mata o app por memória | possível; "significant-change" pode reabrir em baixa precisão | opcional: retomar a fila e o rastreio ao reabrir |
| Envio em segundo plano | `URLSession` funciona enquanto o app roda em segundo plano por localização | um POST por ponto, como o Android; `NWPathMonitor` para esvaziar a fila quando a rede volta |
| Arquivos com tela bloqueada | proteção de dados padrão (`completeUntilFirstUserAuthentication`) permite ler/gravar com o aparelho bloqueado | fila em SQLite/arquivo e token no Keychain com `kSecAttrAccessibleAfterFirstUnlock` — **nunca** `complete` |
| Modo Pouca Energia | pode reduzir a frequência | medir no teste |
| Reinício do aparelho | rastreio para | igual ao Android na prática; documentar |

### 7.3 Paridade esperada

| Cenário | Android hoje | iPhone com o plugin | iPhone PWA hoje |
|---|---|---|---|
| Tela acesa | rastreia | rastreia | rastreia |
| Tela bloqueada | rastreia | **rastreia** | para |
| Outro app em primeiro plano | rastreia | **rastreia** | para |
| App fechado no seletor | rastreia | **para** (avisar) | para |
| Sem rede | guarda e envia depois | **guarda e envia depois** | perde |

### 7.4 O servidor já está pronto

- `POST /api/downwind/[id]/posicoes` aceita Bearer de rastreio
  (`route.ts:60-65,277-283`) e `registradoEm` de até **9 h** atrás
  (`route.ts:246-267`); rejeita hora no futuro (relógio adiantado usa a hora do
  servidor).
- Limite de 120 posições/min por usuário (`lib/rateLimit.ts:338-339`): 120 min
  offline ≈ 160 pontos, drenados em ~2 min. O Swift deve enviar em série, como o
  Java.
- Token de rastreio de 24 h, revogável (`lib/trackingToken.ts`).

---

## 8. Reaproveitamento máximo

| Camada | iOS reaproveita | Mudança |
|---|---|---|
| Interface Next.js | 100% (carregada de `server.url`, igual ao Android) | só textos/estados por plataforma (8.2) |
| APIs | 100% | push: rota aceita `platform: 'ios'` (8.4) |
| Banco Neon / Blob | 100% | nenhuma tabela nova (`fcm_tokens` já tem `platform`) |
| `decidirTracking()` | 100% | o gate de plataforma muda (8.2) |
| Interface TS do plugin `DownwindTracker` | 100% — mesmo nome e métodos | nenhuma; o Swift implementa o mesmo contrato |
| Testes | 100% | + testes de plataforma |
| Nativo | 0% (Java não roda no iOS) | plugin Swift novo (estimativa 600–900 linhas) |

### 8.1 Contrato que o Swift precisa implementar (`lib/downwindTracker.ts:31-62`)

`startTracking({downwindId, authToken, baseUrl})`, `stopTracking()`,
`isTracking()`, `getTrackingStatus()` (mesmos 17 campos de `TrackingStatus`),
`openBatteryOptimizationSettings()` (no iOS: `{success:false}`),
`setAuthToken({token})`.

### 8.2 Separar plugins Android e iOS (alterações previstas, não feitas)

1. **Gate do rastreio** — hoje `estaNoAppNativo()` usa
   `Capacitor.isNativePlatform()` (`lib/downwindTracker.ts:81-83`), que também é
   `true` no iOS e faria o app chamar um plugin inexistente. Trocar por
   `Capacitor.isPluginAvailable('DownwindTracker')`. Assim cada etapa é segura:
   iOS sem o plugin se comporta como a PWA (status amarelo); com o plugin, igual
   ao Android. `decidirTracking()` não muda.
2. **Bateria** — o botão de otimização de bateria só aparece com
   `Capacitor.getPlatform() === 'android'`.
3. **Push** — `createChannel` (`lib/usePushNotifications.ts:135`) só no Android
   (hoje falha em silêncio no iOS, pelo `try`). O registro envia `platform`
   (`'android' | 'ios'`); `app/api/push/fcm/route.ts` deixa de gravar
   `'android'` fixo.
4. **Status na tela** — o verde "compartilhando" passa a depender de
   `getTrackingStatus().isServiceRunning`, não da plataforma.
5. **Aviso de instalar** — `AndroidAppPromptModal` já filtra Android; nada a
   fazer.
6. **Config** — `capacitor.config.ts` ganha bloco `ios` (cor de fundo,
   `contentInset`); `server.url` fica igual.
7. **CI existente** — `.github/workflows/ci.yml:239` roda `npx cap sync` **sem
   plataforma**; com uma pasta `ios/` ele tentaria sincronizar o iOS no Linux.
   Trocar para `npx cap sync android`. É a **única** mudança no CI atual.

### 8.3 Ponte Swift ↔ JavaScript (Capacitor 8)

Como o plugin é do próprio app (não pacote npm), segue o modelo "custom code"
do Capacitor:

```swift
// ios/App/App/DownwindTrackerPlugin.swift  (esboço — não criado)
import Capacitor
import CoreLocation

@objc(DownwindTrackerPlugin)
public class DownwindTrackerPlugin: CAPPlugin, CAPBridgedPlugin {
    public let identifier = "DownwindTrackerPlugin"
    public let jsName = "DownwindTracker"          // = registerPlugin('DownwindTracker')
    public let pluginMethods: [CAPPluginMethod] = [
        CAPPluginMethod(name: "startTracking", returnType: CAPPluginReturnPromise),
        CAPPluginMethod(name: "stopTracking", returnType: CAPPluginReturnPromise),
        CAPPluginMethod(name: "isTracking", returnType: CAPPluginReturnPromise),
        CAPPluginMethod(name: "getTrackingStatus", returnType: CAPPluginReturnPromise),
        CAPPluginMethod(name: "openBatteryOptimizationSettings", returnType: CAPPluginReturnPromise),
        CAPPluginMethod(name: "setAuthToken", returnType: CAPPluginReturnPromise),
    ]
    @objc func startTracking(_ call: CAPPluginCall) { /* pede autorização, liga o rastreador */ }
    // ...
}
```

```swift
// ios/App/App/MainViewController.swift — registra o plugin local
class MainViewController: CAPBridgeViewController {
    override open func capacitorDidLoad() {
        bridge?.registerPluginInstance(DownwindTrackerPlugin())
    }
}
```

Módulos Swift previstos (espelhando o Java): `RastreadorDownwind`
(CLLocationManager + filtro de 45 s), `FilaDePosicoes` (SQLite),
`EstadoDoRastreio` (equivale ao `TrackingStateStore`), `PoliticaDeRepeticao`
(5 s → 60 s), `EnviadorDePosicoes` (URLSession, um POST por ponto), token no
Keychain. O JS (`lib/downwindTracker.ts`) **não muda**.

### 8.4 Push no iPhone

O `@capacitor/push-notifications` entrega no iOS um token **APNs**, mas o
servidor só envia pelo Firebase. Duas saídas:

| | APNs direto (recomendado) | Firebase no iOS |
|---|---|---|
| Servidor | HTTP/2 nativo do Node + JWT ES256 com `jose` (já é dependência) | nada muda no envio |
| App | nada além do plugin atual | SDK do Firebase iOS + `GoogleService-Info.plist` |
| Dependência nova | nenhuma | sim (nativa) |
| Segredos (o dono cadastra na Vercel) | chave `.p8`, Key ID, Team ID, bundle ID | chave APNs enviada ao Firebase |

---

## 9. Testes de localização (30, 60 e 120 min)

**Preparação:** downwind **privado** de teste em produção; um único velejador
de teste; iPhone com bateria ≥ 90%; registro manual de horários de cada evento.
Conta: com o plano gratuito do Neon, os três testes mantêm o banco acordado por
~3,5 h — dentro da cota (≈ 400 h/mês).

**Medidas:** pontos recebidos no servidor (consulta ao `downwind_posicoes` pelo
dono, ou pela tela ao vivo), `getTrackingStatus()` no fim, bateria inicial e
final.

**Esperado:** 1 ponto a cada ~45 s → 30 min ≈ 40; 60 min ≈ 80; 120 min ≈ 160.

| Teste | Roteiro | Aprovado se |
|---|---|---|
| **T30 — base** | iniciar no app, bloquear a tela, celular no bolso/colete, andar ou navegar 30 min | ≥ 95% dos pontos esperados; maior intervalo ≤ 3 min; status verde |
| **T60 — rede e interrupções** | bloquear a tela; aos 10 min, **modo avião 15 min**; aos 35 min, abrir outro app (câmera) por 5 min; aos 45 min, receber/simular uma ligação | ≥ 95% dos pontos fora do apagão; os pontos **do apagão** chegam em até 5 min após a rede voltar, com a hora original (`registradoEm`); sem duplicata visível no mapa |
| **T120 — resistência** | tela bloqueada o tempo todo; aos 30 min, **sem rede 30 min**; aos 80 min, ligar o Modo Pouca Energia | ≥ 95% dos pontos; fila zerada no fim (`pendingCount = 0`); bateria: registrar o consumo por hora (meta proposta ≤ 12%/h — ajustar após o 1º teste); app não encerrado pelo sistema |
| **Negativos** (em qualquer teste) | (a) fechar o app pelo seletor; (b) revogar a localização nos Ajustes no meio; (c) encerrar o downwind pelo organizador | (a) para e a interface **avisou antes** de que isso aconteceria; (b) para com motivo registrado em `lastStopReason`; (c) token revogado → para sozinho (401/403) |

**Reprovado** se: perder > 5% dos pontos com rede; perder pontos do apagão; o
app parar com a tela bloqueada sem ação do usuário; ou consumo de bateria
inviável para 3 h de travessia.

---

## 10. App Store, permissões, privacidade e custos

### 10.1 Regras de revisão relevantes

- **4.2 / 4.2.2 — "beyond a repackaged website" / "web clippings".** Risco
  real para app com `server.url` remoto. Mitigação: o app iOS terá recursos
  nativos que o site não tem (rastreio com tela bloqueada, push nativo); notas
  de revisão explicando a função de segurança da travessia; vídeo demonstrando.
- **2.5.4 — segundo plano só para o propósito declarado (location).** Usar só
  durante o downwind ativo; parar ao encerrar; justificar nas notas.
- **5.1.1 — dados e privacidade.** Exclusão de conta **já existe**
  (`app/excluir-conta/page.tsx` + `DELETE /api/profile`); política em
  `app/privacidade/page.tsx` — revisar para citar localização em segundo plano,
  quem vê e o tempo de guarda (expurgo de posições já existe, `lib/expurgos.ts`).
- **Login com Apple:** não exigido (o app não usa login de terceiros).
- **SOS (1.4, dano físico):** recomendável deixar claro no app que o SOS não
  substitui os serviços de emergência (193/185).

### 10.2 Permissões e arquivos do iOS

- `Info.plist`: `NSLocationWhenInUseUsageDescription` (texto específico: "para
  o grupo ver sua posição durante o downwind, inclusive com a tela bloqueada");
  `UIBackgroundModes`: `location` e `remote-notification`;
  `NSCameraUsageDescription` e `NSPhotoLibraryUsageDescription` se o envio de
  foto usar a câmera.
- `PrivacyInfo.xcprivacy` (manifesto de privacidade): declarar os motivos de APIs
  sensíveis do app (o Capacitor traz o próprio).
- Rótulos de privacidade na App Store Connect: localização precisa (vinculada
  ao usuário, funcionalidade), contato (nome, e-mail), conteúdo (fotos),
  identificadores (ID do usuário), diagnóstico (registro de erros).

### 10.3 Custos

| Item | Custo |
|---|---|
| Build na nuvem (`macos-26` padrão) | **zero** enquanto o repositório for público. Se ficar privado: ~US$ 0,062/min → os US$ 12 do plano gratuito cobrem ~190 min/mês |
| Apple Developer Program | **anuidade paga** (valor de referência US$ 99/ano — **conferir** o preço em reais na Apple) — obrigatória para TestFlight e App Store |
| TestFlight / App Store (app grátis) | sem custo adicional |
| Vercel / Neon | sem mudança: o app iOS abre o mesmo site |
| xtool (opcional) | zero; Apple ID gratuito, validade de 7 dias |

---

## 11. Workflow GitHub Actions (macOS, manual)

Arquivo novo e separado (`.github/workflows/ios-manual.yml`), **só**
`workflow_dispatch` — nunca roda em push, PR ou agenda; os workflows atuais não
mudam (exceto a linha 239 do `ci.yml`, seção 8.2).

```yaml
# Esboço — não criado. Caminhos do projeto iOS a confirmar após `cap add ios`.
name: iOS (manual)
on:
  workflow_dispatch:
    inputs:
      tipo:
        description: 'simulador | ipa-sem-assinatura | testflight'
        required: true
        default: simulador
concurrency: { group: ios-manual, cancel-in-progress: true }
jobs:
  ios:
    runs-on: macos-26            # padrão (gratuito em repo público); nunca -large/-xlarge
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx cap sync ios
      - run: xcodebuild -version  # registra a versão do Xcode da imagem
      - name: Simulador
        if: inputs.tipo == 'simulador'
        run: |
          xcodebuild -project ios/App/App.xcodeproj -scheme App \
            -sdk iphonesimulator -configuration Debug -derivedDataPath build \
            CODE_SIGNING_ALLOWED=NO build
          # smoke: sobe um simulador, instala, abre e tira um print
      - name: IPA sem assinatura (para xtool install)
        if: inputs.tipo == 'ipa-sem-assinatura'
        run: |
          xcodebuild -project ios/App/App.xcodeproj -scheme App \
            -sdk iphoneos -configuration Release -derivedDataPath build \
            CODE_SIGNING_ALLOWED=NO build
          # empacota build/.../App.app em Payload/ → KiteNinja.ipa
      - name: TestFlight
        if: inputs.tipo == 'testflight'
        env:   # segredos cadastrados pelo dono no GitHub; nunca lidos pelo agente
          ASC_KEY_ID: ${{ secrets.ASC_KEY_ID }}
          ASC_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
          ASC_KEY_P8: ${{ secrets.ASC_KEY_P8 }}
        run: |
          # xcodebuild archive -allowProvisioningUpdates (assinatura automática
          # pela chave da App Store Connect) e -exportArchive com destino upload
      - uses: actions/upload-artifact@v4
        with: { name: ios-${{ inputs.tipo }}, path: '*.ipa', retention-days: 7 }
```

- `retention-days: 7` respeita os 500 MB de artefatos do plano gratuito.
- Nenhum certificado é exportado manualmente: a assinatura usa a chave da App
  Store Connect (papel App Manager), cadastrada **pelo dono** nos *secrets*.

---

## 12. Plano de implementação (risco crescente)

Cada etapa termina com um commit próprio, verificação completa (tsc, eslint,
vitest, verify-sql, verify-sos, build) e entrada no diário.

| Etapa | O que | Precisa de | Aprovada se | Reversão | Estimativa |
|---|---|---|---|---|---|
| **0 — Preparar o código** | gates de plataforma (8.2 itens 1–4), `cap sync android` no CI (8.2 item 7), testes do gate | nada | todos os testes verdes; APK Android do CI igual (mesmo comportamento); PWA e Android sem mudança visível | reverter o commit | 1 dia |
| **1 — iOS no simulador** | `npx cap add ios` num ramo; workflow manual (seção 11), modo `simulador` | só GitHub | workflow verde; app abre o site no simulador; print anexado; nenhum erro de plugin Android no log | apagar `ios/` e o workflow | 1–2 dias |
| **1b — IPA + xtool (opcional)** | modo `ipa-sem-assinatura`; dono instala com `xtool install` | WSL + usbipd + xtool + Apple ID gratuito | app abre no iPhone; login funciona | desinstalar o app | 0,5 dia + preparo do Windows |
| **2 — Conta Apple e TestFlight interno** | dono assina o programa e cria a chave; modo `testflight` | Apple Developer Program | build no TestFlight; instala no iPhone do dono sem cabo | remover o build; nada em produção muda | 1 dia + aprovação da Apple |
| **3 — Plugin Swift de rastreio** | seções 7 e 8.3; testes T30/T60/T120 (seção 9) | etapa 1b ou 2 | critérios da seção 9 cumpridos | gate volta a esconder o plugin (iOS = PWA) | 5–8 dias + testes de campo |
| **4 — Push nativo** | APNs direto (8.4); rota aceita `platform` | chave APNs (dono, na Vercel) | push de chat e de SOS chegam com a tela bloqueada | remover o token iOS; push web continua | 2–3 dias |
| **5 — Revisão e loja** | privacidade, textos de permissão, notas de revisão, TestFlight externo, App Store | conta paga | aprovado na revisão | não publicar; TestFlight continua | 2–4 dias + revisão |

Total estimado de trabalho técnico: **13–20 dias**, sem contar as esperas da
Apple. O Android e a PWA não são afetados em nenhuma etapa.

---

## 13. Riscos

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Rejeição pela regra 4.2 (site reempacotado) | média | alto | recursos nativos reais (rastreio, push), notas e vídeo de revisão |
| iOS encerra o rastreio ao fechar o app no seletor | certa | médio | aviso claro antes e durante a travessia; acompanhante com o link de apoio |
| Revisão do uso de localização em segundo plano | média | médio | só "Durante o uso"; só no downwind ativo; justificativa de segurança |
| Consumo de bateria | média | médio | filtro de 45 s, `distanceFilter`, medir no T120 |
| Imagem do macOS no GitHub muda de Xcode | baixa | baixo | `xcodebuild -version` no log; fixar a imagem `macos-26` |
| Repositório ficar privado | baixa | médio | macOS passa a custar (~190 min/mês nos US$ 12) |
| xtool (rota opcional) quebrar por mudança da Apple | média | baixo | é só atalho de teste; o caminho oficial é TestFlight |
| Push iOS exige mudança no servidor | certa | baixo | APNs direto, sem dependência nova |

## 14. Questões pendentes (decisão do dono)

1. O rastreio com a tela bloqueada no iPhone é essencial? Quantos velejadores usam iPhone?
2. Vai assinar o Apple Developer Program? Pessoa física ou CNPJ (muda o nome exibido na loja)?
3. Quer usar a rota opcional do xtool (1b) para testar o GPS antes de pagar?
4. Push no iPhone: APNs direto (recomendado) ou Firebase?
5. Publicar na App Store, ou só TestFlight para o grupo?
6. Resultado dos comandos de diagnóstico do Windows (seção 4).

## 15. Fontes e o que foi confirmado

| Afirmação | Fonte | Situação |
|---|---|---|
| Capacitor 8 exige macOS e Xcode ≥ 26; SPM é o padrão | capacitorjs.com/docs/getting-started/environment-setup | confirmado (16/11) |
| Plugin local Swift: `CAPBridgedPlugin`, `registerPluginInstance` em `capacitorDidLoad` | capacitorjs.com/docs/ios/custom-code | confirmado (17/11) |
| xtool: SwiftPM, Linux/WSL, Xcode.xip 27.1, login por API ou senha | github.com/xtool-org/xtool `Documentation/xtool.docc` (commit `5318ebc`) | confirmado no código |
| `xtool install` reassina qualquer IPA | `Sources/XKit/Integration/IntegratedInstaller.swift:195-306` | confirmado no código |
| Conta gratuita: 7 dias, 3 apps, 3 aparelhos | developer.apple.com/support/compare-memberships | confirmado |
| Push/segundo plano com conta gratuita | developer.apple.com/help/account/reference/supported-capabilities-ios | **a confirmar** (tabela sem marcações na extração) |
| Regras 4.2, 4.2.2, 2.5.4 | developer.apple.com/app-store/review/guidelines | confirmado (texto citado) |
| Comportamento de Core Location em segundo plano (seção 7.2) | developer.apple.com/documentation/corelocation | **a confirmar** (página não carregou; conhecimento consolidado) |
| Preço do Apple Developer Program | developer.apple.com/programs | **a confirmar** (referência US$ 99/ano) |
| Imagens `macos-26` / `macos-latest` | github.com/actions/runner-images | confirmado; versão do Xcode a registrar no 1º run |
| Runners padrão gratuitos em repositório público | docs.github.com — billing de Actions | confirmado |

## 16. Recomendação final

Seguir a **Etapa 0** (preparar o código, sem iOS ainda) e a **Etapa 1**
(compilar no simulador na nuvem), que custam zero e não tocam no Android nem na
PWA. Com isso funcionando, decidir entre testar o GPS pela rota gratuita do
xtool (1b) ou assinar o programa da Apple e ir direto ao TestFlight (2). O
plugin Swift (3) é o coração do projeto e só deve ser considerado pronto depois
dos testes T30, T60 e T120 no mar.
