# Domaine: Payment (PSP / payment processing — "Stripe et compagnie")

<!-- DDD-NOMENCLATURE-NOTE -->
> **Nomenclature DDD cross-BC** (2026-05-08) : ce fichier emploie historiquement le terme **"FK cross-BC"** comme nomenclature legacy. À interpréter selon les **termes DDD officiels** :
> - **Soft-ref + Open Host Service (OHS)** [TPB : "FK cross-BC hot-path read" / "Pattern S1"] — pour infrastructure layer (auth, secrets, blobs)
> - **Customer/Supplier + Conformist Mirror + Domain Events** [TPB : "Pattern S2 Mirror managed"]
> - **Projections bidirectionnelles + ACL + Domain Events** [TPB : "Pattern S3 bidir"]
> - **Conformist + Local Cache + Domain Events Sync** [TPB : "Pattern S4 soft FK + cache + outbox sync"] — **pattern par défaut TPB** pour Person canonical et concepts métier multi-projetés
> - **Separate Ways** [TPB : "Pattern S5 Bounded Autonomy Same Shape"] — pour Schedule et autres cas Same Shape Independent BCs
>
> ⚠️ **Les vraies FK SQL cross-BC n'existent PAS techniquement** (Cloudflare D1 multi-database isolées). Ce qu'on appelle "FK cross-BC" dans les ERDs = **soft-ref** (ID opaque stocké) + résolution via pattern DDD officiel. Le terme "FK" reste valide pour les **FKs intra-BC** (intra-D1, vraie FK SQL légitime).
>
> **Synchronisation cross-BC** : pattern canonique TPB = **Webhook Outbox/Inbox point-à-point** entre publisher et chaque subscriber. **Anti-pattern explicite** : Event Bus central / broker custom comme bus de domain events business — délocalise le couplage au lieu de l'éliminer.
>
> Référence canonique : [`frontier_control_patterns.md`](../../../skills_managed/the_play_button/engineering/development/reality-driven-design/references/frontier_control_patterns.md) (Partie B) + [`references/ddd_cross_bc_structural_patterns.md`](../../../skills_managed/the_play_button/engineering/development/reality-driven-design/references/ddd_cross_bc_structural_patterns.md).


Date: 2026-05-07
Priority: **P1 — nouveau domaine, support du flow de paiement (PSP) côté TPB et clients TPB**
Sources :
- **CONSUMER (P0)** : unified.to `payment` SDK — `PaymentPayment`, `PaymentLink`, `PaymentRefund`, `PaymentPayout`, `PaymentSubscription` + value object `PaymentLineitem`
  - SDK refresh : `git -C Apps/external/unified/unified-python-sdk pull` → "Déjà à jour" (2026-05-07)
- **PRODUCER (P1) — Stripe canonical (GOAT du secteur, coefficient ×3)** : OpenAPI officiel `Apps/external/rdd-market-research/stripe-openapi/openapi/spec3.json` (Stripe API `2026-04-22.dahlia`, **1385 schemas, 414 paths** — vs 101 tables Fivetran). Stripe **définit le standard** que les autres PSPs rattrapent. Toute entité Stripe-only est canoniquement promue (cf. § 10 Stripe deep-dive).
- **PRODUCER (P1) — autres** : Fivetran ERDs — Stripe (101t, 247 rels — vue warehouse), Square (72t, 110 rels), Braintree (29t, 35 rels), Recurly (28t, 53 rels), Adyen (15t, reporting-only — pas de transactional state, intégration Adyen est webhook-driven)
  - Stockés dans `tpb-agentic-framework/rdd/erds/payment/{stripe,square,braintree,recurly,adyen}.json`
- **CONSUMER (P0) — Shopify Admin GraphQL `Order.refunds` (2026-04)** : la source du `PaymentRefund` d'une commande d'une boutique
  Shopify, lue en direct par `tpb-payment` sur la connexion du locataire ; schéma introspecté et réalité mesurée sur PXP le 2026-11-11
  (§ 2.3.1, tpb-genai-agents sub-08 plan 05.1.1.1.1.1.1).
- **PRODUCER cités hors ERD Fivetran** (couverts par doc API officielle / inference de marché) : Checkout.com, GoCardless (SEPA/ACH spécialisé), PayPal, Mollie, Worldline, Stancer, Razorpay
- Code existant : aucun BC Payment dans TPB. `Apps/the-play-button/tpb-payment-hunting/` est un projet **AR collection / dunning humain** (Michel relance les factures impayées), PAS un BC PSP — c'est un consumer downstream futur du Payment BC (et plus encore d'Accounting AR + ENGINE Dunning). Ne PAS confondre.

Cible : **nouveau repo `tpb-payment`** (D1 propre, Worker CF propre, API HTTP). Source-of-truth pour customers PSP, payment methods tokenisés, payment intents/charges, refunds, disputes, payouts, balance entries, subscriptions/plans/prices, coupons/discounts/promotion codes, credit notes, checkout sessions / payment links — avec layer ENGINE TPB par-dessus (multi-PSP routing, dunning, reconciliation Accounting↔Payment, fraud aggregation).

**Skill RDD appliqué** : `reality-driven-design/01-domain-analysis` couvre CONSUMER + PRODUCER. ENGINE = HORS scope skill (collaboration utilisateur), documenté en § 4 uniquement pour préserver le mapping bidirectionnel CONSUMER/PRODUCER ⇆ ENGINE (garde-fou reality-driven).

---

## ⚠ Limites de cette analyse (à lire AVANT d'implémenter)

Ce RDD est un **livrable d'analyse**, pas un schema de production. Avant tout `init` de repo `tpb-payment`, les zones suivantes demandent une 2ème passe ou une décision utilisateur :

1. **Mapping field-by-field cross-vendor non re-vérifié** sur les entités les plus volumineuses (Subscription 47 props, PaymentMethod 66 props, CheckoutSession 68 props, Invoice 77 props). § 3 cross-vendor a été produit en première passe — possibles "(n/a)" qui sont en fait des champs enfouis dans un sub-schema vendor. Compter **~1 jour-homme par entité volumineuse** pour audit field-by-field avant impl.
2. **Champs Stripe `x-deprecated-since`** non filtrés. Le PRODUCER schema importé brut peut contenir des champs marqués deprecated (ex. `Source` legacy, `Token` legacy). À filtrer avant migration D1 — sinon on importe de la dette upstream.
3. **Specs `spec3.beta.json` et `spec3.private_preview.json`** non inspectées. Stripe pousse des features en preview (nouvelles methods, billing modes flexibles 2026, managed_payments) susceptibles de changer le PRODUCER schema avant GA.
4. **Versions API non-Stripe** : ERDs Square / Braintree / Recurly viennent de Fivetran (warehouse-side, retard possible vs API live). Adyen API transactionnelle live (Checkout API, Payments API) n'a PAS été scrapée — Fivetran Adyen = reporting-only. Si un PSP devient priorité TPB, fetcher son OpenAPI/spec officiel dans `Apps/external/rdd-market-research/{vendor}-openapi/`.
5. **PSPs cités hors ERD effectif** : PayPal, Mollie, GoCardless, Checkout.com, Worldline, Razorpay sont mentionnés par doc API officielle / inference de marché. Aucun ERD scrapé. À faire ssi priorité produit.
6. **Frontières cross-BC** auditées en § 12 — la principale entité à **dégraisser** est `PaymentCustomer` (ne doit pas dupliquer email/name de CrmContact). Note : la fausse reclasse "PaymentTaxRate canonical = Accounting" du premier audit a été **annulée** (cf. § 12.2bis 2026-05-07) — TaxRate/TaxId/TaxCode restent owner Payment, c'est leur lieu de vie naturel (utilisés au moment du calcul de la charge, Accounting est consumer via FK pour ses écritures journal).
7. **Decoupage en plans d'implémentation** : ~2550 fichiers est trop gros pour un seul plan. Découpage suggéré § 10.8 / § 11.6 (8-9 plans logiques par cluster d'entités) à valider avec utilisateur avant kickoff.

**Aucune de ces limites ne bloque la valeur d'analyse du RDD** — elles cadrent juste le passage analyse → implémentation. On ne va pas recoder Stripe demain matin.

---

## 1. Resume

Le domaine **Payment** couvre le **traitement du paiement digital** : tokenisation d'un instrument de paiement (carte, compte bancaire, wallet), autorisation/capture d'une somme, remboursement, gestion des chargebacks, settlement vers le compte bancaire du marchand, et facturation récurrente (subscriptions). C'est la couche entre **l'expérience d'achat** (où l'acheteur déclenche un paiement — frontend e-commerce, hosted checkout, embedded form) et **le ledger comptable** (où le mouvement de fonds devient une écriture).

**Sous-segments du marché couverts par ce RDD** (un seul domaine RDD, projections produit différentes — cf. § 7) :
- **PSP généraliste online** : Stripe, Adyen, Checkout.com, Braintree, PayPal, Mollie, Worldline
- **Subscription billing pure-play** : Recurly, Chargebee, Zuora (sur top d'un PSP, abstraction recurring)
- **POS / omnichannel** : Square, Adyen POS, SumUp (face-à-face + online unifié)
- **SEPA / ACH spécialisé** : GoCardless, Stancer (mandats récurrents bank-to-bank)
- **Marketplace / Connect** : Stripe Connect, Adyen MarketPay, Square (couche transfer/application_fee/destination)

**Frontière CONSUMER / PRODUCER / ENGINE** :

| Layer | Contenu | Garantie d'interchangeabilité |
|---|---|---|
| **CONSUMER** (§ 2) | 5 entités unified.to : `PaymentPayment`, `PaymentLink`, `PaymentRefund`, `PaymentPayout`, `PaymentSubscription` + 1 VO `PaymentLineitem`. Surface CRUD stable, simplifiée. | Un consumer qui parle au broker `unified.to/payment` ou à `tpb-payment` doit lire la **même shape**. Aucun champ engine TPB ne fuite dans cette layer. Note : unified.to scope son `PaymentPayment.type` à `INVOICE \| BILL` (vue accounting de la transaction, settlement d'un invoice/bill) — voir § 2.2 pour la collision frontière CONSUMER ↔ Accounting BC. |
| **PRODUCER** (§ 3) | Projection cross-vendor des warehouses ETL (Stripe, Square, Braintree, Recurly + reporting Adyen). 17 entités enrichies + 5 value objects. Capture les états machine (PaymentIntent), le ledger atomique (PaymentBalanceEntry), les attributs réseau (3DS, processor codes, gateway responses), les liens marketplace (Connect transfer, application fee). | Un connecteur `tpb-payment ⇆ Stripe` (ou Square, Braintree, Recurly, Adyen, Checkout.com, PayPal, Mollie, GoCardless) doit pouvoir mapper bijectivement chaque table warehouse vers l'entité PRODUCER correspondante, **sans toucher la layer ENGINE**. |
| **ENGINE** (§ 4) | TPB-specific : multi-PSP routing (Stripe primary, Adyen fallback, GoCardless pour SEPA récurrent), dunning campaigns, reconciliation `PaymentBalanceEntry ⇆ AccountingJournalEntry`, fraud aggregation cross-vendor, refund eligibility policy, mandate consent ledger. | Mapping bidirectionnel obligatoire vers CONSUMER + PRODUCER. Si on désactive le layer ENGINE, le BC reste fonctionnel via CONSUMER + PRODUCER (mode "vendor passthrough" — TPB devient un thin proxy unifié, comme unified.to lui-même). |

**Note clé** : la layer CONSUMER reste **identique** à unified.to (zéro divergence). La layer PRODUCER absorbe la richesse cross-vendor sans pollution engine. La layer ENGINE est opt-in et n'altère JAMAIS les contrats CONSUMER/PRODUCER — elle vit en surcouche, avec ses propres tables.

**Frontière vs Accounting BC (`d_accounting.md`)** : Payment owns la **mécanique du flux d'argent** (auth/capture/refund/payout/balance) ; Accounting owns le **ledger métier** (Invoice, Bill, JournalEntry, Account chart). Quand une transaction PSP impacte le ledger, c'est un FK cross-BC `PaymentBalanceEntry.accounting_journal_entry_id → accounting.AccountingJournalEntry.id` (rempli par le réconciliateur ENGINE) — PAS une fusion d'entités.

**Frontière vs CRM BC (`d_crm.md`)** : Payment a son propre `PaymentCustomer` (projection PSP, avec `default_payment_method_id`, `balance`, `currency_default`, `tax_exempt`, `delinquent` flag) — distinct de `CrmContact` (projection sales/marketing, avec `lifecycle_stage`, `lead_source`, `owner_id`). Lien via FK cross-BC `PaymentCustomer.crm_contact_id → crm.CrmContact.id` (NULLABLE — un PaymentCustomer peut exister sans contrepartie CRM, ex. checkout one-shot anonyme).

**Frontière vs Commerce BC (`d_commerce.md`)** : Stripe expose `Product` + `Price` natifs (catalogable item + pricing strategy) — **overlap total avec Commerce, aucun attribut PSP-pur**. Décision (cf. § 12.7 doctrine universaliste) : `commerce.CommerceItem` (cf. `d_commerce.md` § 2.1, 18/18 props Stripe Product couvertes) et `commerce.CommercePrice` (cf. `d_commerce.md` § 3.23, 21/21 props Stripe Price couvertes) sont **masters canoniques**. `payment.PaymentProduct` (§ 3.17) et `payment.PaymentPrice` (§ 3.16) sont des **thin mirrors** Stripe-managed : ~11 fields chacun (FK NOT NULL vers master Commerce + sync metadata `external_id`, `livemode`, `sync_status`, `last_synced_at`, `last_sync_error`, `raw`). Aucune duplication des attributs catalog côté Payment. Sens canonical : Commerce → Payment (push). Mirror sans master = illégal → fail loud DRIFT_DETECTED.

---

## 2. CONSUMER ERD (unified.to projection — contrat d'intégration vers les vendors)

> **Cette section décrit ce que `tpb-payment` expose et ce que `unified.to/payment` expose. Identique. Branchable directement.**

unified.to Payment définit **5 entités** + **1 value object**. Aucune ne contient d'invention TPB. Tout consumer (frontend, agent, retrieval layer, accounting reconciler) qui parle à `tpb-payment` voit cette shape.

### 2.1. PaymentLink (CONSUMER)

URL hébergée partageable qui collecte un paiement one-shot. Branche CRUD côté TPB. CRUD complet : `create`, `get`, `list`, `update`, `patch`, `remove`.

| Champ | Type | Description |
|---|---|---|
| id | str | PK |
| amount | float? | montant total à collecter (si fixed-amount) |
| currency | str? | code ISO 4217 |
| contact_id | str FK? | acheteur cible (PSP-side) — réf cross-domain CRM (cf. § 7) |
| is_active | bool? | link actif (vs disabled) |
| is_chargeable_now | bool? | true si charge immédiate, false si scheduled |
| lineitems | PaymentLineitem[] | items détaillés (cf. § 2.6) |
| payment_id | str FK? | PaymentPayment résultant après collection |
| success_url | str? | redirect URL post-paiement réussi |
| url | str? | URL hosted checkout (générée par PSP) |
| created_at | datetime? | |
| updated_at | datetime? | |
| raw | json? | provider-specific passthrough |

**Mapping vendor** : Stripe `payment_link` + `checkout_session` (Stripe a une distinction interne mais unified.to les fusionne sous PaymentLink) ; Square `invoice` (mode hosted-checkout) ; Braintree (n/a — Braintree n'a pas de hosted checkout natif) ; Recurly `hosted_pages_*` champs sur Plan + Account.

### 2.2. PaymentPayment (CONSUMER)

Paiement settlé d'une facture ou d'un bill. **CONSUMER unified.to scope cette entité à la VUE accounting du paiement** (`type=INVOICE | BILL`). C'est la trace côté livre comptable que de l'argent a réglé une obligation. La mécanique PSP sous-jacente (charge / payment_intent / capture) est **PRODUCER-only** — voir § 3.3.

| Champ | Type | Description |
|---|---|---|
| id | str? | PK |
| total_amount | float? | montant payé |
| currency | str? | ISO 4217 (default USD côté unified.to) |
| type | enum? | `INVOICE` (AR — receivable settlement) / `BILL` (AP — payable settlement) |
| invoice_id | str FK? | accounting.AccountingInvoice (cross-BC) — populé si `type=INVOICE` |
| bill_id | str FK? | accounting.AccountingBill (cross-BC) — populé si `type=BILL` |
| account_id | str FK? | accounting.AccountingAccount (compte ledger impacté) |
| contact_id | str FK? | crm.CrmContact / accounting.AccountingContact (le payeur ou le bénéficiaire) |
| payment_method | str? | label libre du mode (cheque, wire, card, etc.) — distinct de l'entité PRODUCER `PaymentMethod` qui est un instrument tokenisé |
| reference | str? | référence externe (numéro de chèque, wire reference, ...) |
| notes | str? | mémo libre |
| created_at | datetime? | |
| updated_at | datetime? | |
| raw | json? | |

**Collision frontière** : cette entité côté unified.to a un pied dans Payment (quand le PSP exécute le paiement) et un pied dans Accounting (quand le paiement est saisi à la main pour réconcilier un chèque, un virement, du cash). Décision RDD :
- **Côté `tpb-payment` BC** : `PaymentPayment` est gardée (passthrough unified.to) avec `invoice_id` / `bill_id` en FK cross-BC vers `tpb-accounting`. Quand un PaymentIntent (cf. § 3.3) succeeds, le ENGINE émet un event `payment.payment_settled` qui crée le PaymentPayment correspondant et notifie Accounting pour matcher l'invoice/bill.
- **Pas de duplication** : si l'utilisateur a déjà du flow comptable manuel dans `tpb-accounting` (chèque saisi à la main pour clôturer un AccountingInvoice), ce flow continue de vivre dans Accounting. Le PaymentPayment unified.to expose **uniquement** les paiements générés par le PSP (Stripe et co.).

CRUD CONSUMER : `create`, `get`, `list`, `update`, `patch`, `remove`.

### 2.3. PaymentRefund (CONSUMER)

Remboursement total ou partiel d'un PaymentPayment précédent. CRUD `get`, `list` uniquement côté unified.to (création se fait via SDK PSP-specifique côté broker — write-side asymétrie). Côté TPB, on expose `create` aussi.

| Champ | Type | Description |
|---|---|---|
| id | str? | PK |
| payment_id | str FK | PaymentPayment remboursé (REQUIRED) |
| total_amount | float | montant remboursé (REQUIRED, ≤ payment.total_amount restant) |
| currency | str? | ISO 4217 |
| status | enum? | `SUCCEEDED` / `PENDING` / `FAILED` / `CANCELED` |
| reference | str? | référence externe PSP |
| notes | str? | raison du refund |
| created_at | datetime? | |
| updated_at | datetime? | |
| raw | json? | |

#### 2.3.1. Source Shopify : `Order.refunds` (Admin GraphQL 2026-04, introspecté et mesuré le 2026-11-11)

Un remboursement Shopify (`Refund`) appartient à une commande ; il porte ses lignes (`RefundLineItem`), ses lignes de livraison
(`RefundShippingLine`), le retour qui l'a causé (`return`) et ses transactions (`OrderTransaction` de `kind: REFUND`). Lecture seule
(`read_orders` du jeton de la boutique) ; aucune création côté TPB.

| `PaymentRefund` | Shopify | Note |
|---|---|---|
| id | `Refund.id` (gid) | |
| payment_id | `Refund.transactions.nodes[].parentTransaction.id` | la transaction de vente remboursée (`SALE` sur les 74 de PXP) |
| total_amount / currency | `Refund.totalRefundedSet.shopMoney.{amount,currencyCode}` | jamais 0 sur PXP |
| status | `OrderTransaction.status` de la transaction `REFUND` | `SUCCESS` / `PENDING` / `FAILURE` / `ERROR` / `AWAITING_RESPONSE` / `UNKNOWN` → `SUCCEEDED` / `PENDING` / `FAILED` / `FAILED` / `PENDING` / état non lu (fail hard) |
| reference | `OrderTransaction.gateway` | `shopify_payments`, `Payplug (paiement redirigé)`, `Scalapay`, et les places de marché `Zalando`, `Veepee` |
| notes | `Refund.note` | texte libre du marchand |
| created_at | `Refund.createdAt` | |
| processed_at | `Refund.processedAt` | |
| updated_at | `Refund.updatedAt` | |
| (lignes) | `RefundLineItem.{quantity, restockType, restocked, subtotalSet}` | `restockType` : `RETURN` / `CANCEL` / `LEGACY_RESTOCK` / `NO_RESTOCK` |
| (retour) | `Refund.return.id` | soft-ref vers `ReturnsOrderReturn` de tpb-returns |

**Réalité mesurée (PXP, 250 commandes créées du 2026-09-11 au 2026-10-11, des comptes seulement)** : 72 commandes remboursées
(57 `REFUNDED`, 15 `PARTIALLY_REFUNDED`), 74 remboursements (70 commandes en ont un, 2 en ont deux). `processedAt` est rempli et égal
à `createdAt` sur les 74 : la date du remboursement est celle de sa saisie. Toutes les transactions sont `REFUND` / `SUCCESS`. Les
passerelles : `Zalando` 60, `shopify_payments` 8, `Payplug (paiement redirigé)` 4, `Scalapay` 1, `Veepee` 1 — **81 % des
remboursements sont ceux d'une place de marché**, saisis par le marchand quand la place de marché a remboursé son client. 11 seulement
sont liés à un retour Shopify ; 59 portent une note ; aucun ne rembourse une ligne de livraison ; les lignes sont `NO_RESTOCK` 92,
`RETURN` 3. Conséquence pour un lecteur : le remboursement d'une commande se lit par la commande (`Order.refunds`), pas par le retour ;
une commande de place de marché a pour client celui de la place de marché.

### 2.4. PaymentPayout (CONSUMER)

Versement de fonds depuis le solde marchand (PSP balance) vers le compte bancaire du marchand. **N'est pas un refund au customer** — c'est un settlement.

| Champ | Type | Description |
|---|---|---|
| id | str? | PK |
| total_amount | float | montant viré (REQUIRED) |
| currency | str? | ISO 4217 |
| status | enum? | `SUCCEEDED` / `PENDING` / `FAILED` / `CANCELED` |
| notes | str? | mémo |
| created_at | str? | |
| updated_at | str? | |
| raw | json? | |

CRUD CONSUMER : `get`, `list` uniquement (création est PSP-side — auto ou triggered). Côté TPB on expose un endpoint manuel `POST /payouts` pour Connect-style platforms.

### 2.5. PaymentSubscription (CONSUMER)

Abonnement récurrent pré-paid ou post-paid avec facturation périodique automatique.

| Champ | Type | Description |
|---|---|---|
| id | str? | PK |
| contact_id | str FK? | acheteur — réf crm.CrmContact / payment.PaymentCustomer |
| invoice_id | str FK? | dernière AccountingInvoice générée (cross-BC) |
| lineitems | PaymentLineitem[] | items facturés à chaque cycle |
| status | enum? | `ACTIVE` / `INACTIVE` / `CANCELED` / `PAUSED` |
| currency | str? | |
| interval | float? | nombre d'unités (e.g. 1, 3, 12) |
| interval_unit | enum? | `YEAR` / `MONTH` / `WEEK` / `DAY` |
| start_at | datetime? | début souscription |
| end_at | datetime? | fin prévue (NULL = open-ended) |
| canceled_at | datetime? | timestamp d'annulation effective |
| current_period_start_at | datetime? | début période en cours |
| current_period_end_at | datetime? | fin période en cours = prochain billing |
| day_of_month | float? | jour du mois pour billing mensuel ancré |
| day_of_week | float? | jour de la semaine pour billing weekly |
| month | float? | mois ancré pour billing yearly |
| description | str? | |
| created_at | datetime? | |
| updated_at | datetime? | |
| raw | json? | |

CRUD CONSUMER : `create`, `get`, `list`, `update`, `patch`, `remove` (cancel).

### 2.6. PaymentLineitem (CONSUMER, value object)

Ligne d'un PaymentLink ou d'une PaymentSubscription. **Pas de CRUD propre** — manipulé via parent.

| Champ | Type | Description |
|---|---|---|
| id | str? | PK (assigné par le PSP) |
| item_id | str? | réf produit / SKU côté Commerce / catalog |
| item_name | str? | label affiché à l'acheteur |
| item_description | str? | |
| item_sku | str? | SKU code |
| unit_amount | float? | prix unitaire HT (ou TTC selon convention vendor) |
| unit_quantity | float? | quantité |
| total_amount | float? | unit_amount × unit_quantity (avant remises/taxes) |
| discount_amount | float? | |
| tax_amount | float? | |
| taxrate_id | str FK? | `payment.PaymentTaxRate.id` (intra-BC — TaxRate est owner Payment depuis § 12.2bis 2026-05-07) |
| refund_amount | float? | remboursé sur cette ligne |
| refunded_at | datetime? | |
| account_id | str FK? | accounting.AccountingAccount (compte ledger impacté) |
| notes | str? | |
| created_at | datetime? | |
| updated_at | datetime? | |

**Note** : ce VO sert aussi à représenter les line items d'un Stripe `invoice_line_item` côté PRODUCER — pas besoin de séparer.

### 2.7. CRUD CONSUMER (matrice)

| Entité | create | get | list | update | patch | remove |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| PaymentLink | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| PaymentPayment | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| PaymentRefund | ➕ TPB | ✅ | ✅ | ❌ | ❌ | ❌ |
| PaymentPayout | ➕ TPB | ✅ | ✅ | ❌ | ❌ | ❌ |
| PaymentSubscription | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

➕ TPB = unified.to ne supporte pas, mais `tpb-payment` étend pour cohérence (idempotent côté PSP).

---

## 3. PRODUCER ERD (cross-vendor warehouse projection — contrat depuis les vendors)

> **Cette section décrit ce que les warehouses ETL des vendors exposent. Un connecteur `tpb-payment ⇆ {Stripe, Square, Braintree, Recurly, Adyen, Checkout.com, PayPal, Mollie, GoCardless}` mappe bijectivement chaque table vendor → entité PRODUCER. Aucune invention engine ici.**

Pour chaque entité, le mapping cross-vendor donne la table source par producer. Producer cross-ref noté `N/M` = N producers exposent cette entité sur M producers analysés (Stripe, Square, Braintree, Recurly = 4 producers transactionnels Fivetran ; Adyen = reporting-only, mappe vers PaymentBalanceEntry / Payout / Dispute / RiskAssessment).

### 3.1. PaymentCustomer (PRODUCER) — slim, cross-cut vers CRM via FK

Buyer profile **PSP-side**, scope strictement limité aux attributs PSP-specific. Les champs cross-cutting (email, name, phone, address, shipping, birthday, description) **vivent en `crm.CrmContact`** — accédés par FK `crm_contact_id` (read-path hot panel UI = cas légitime FK cross-BC du skill RDD).

**Audit frontières § 12.2 🟡** : version initiale du § 3.1 dupliquait 15 champs cross-cutting de `CrmContact` / `AccountingContact`. Test skill "mêmes champs partout = single owner + FK" → cleanup appliqué. Schéma D1 final = ci-dessous (PSP-specific only).

| Champ | Type | Stripe `customer` | Square `customer` | Braintree | Recurly `account_history` |
|---|---|---|---|---|---|
| id | str PK | id | id | id | id |
| external_id | str | id (Stripe customer id) | id | id | id / uuid |
| crm_contact_id | str FK? | (engine sync via email match) | (engine sync) | (engine sync) | (engine sync) |
| default_payment_method_id | str FK? | invoice_settings_default_payment_method | (n/a — single card per customer in Square model) | (via subscription.payment_method_token) | payment_method_object (via billing_info_history) |
| default_card_id | str FK? | default_card_id | (via customer_card join) | (via credit_card) | (n/a) |
| default_source_id | str FK? | source_id (legacy) | (n/a) | (n/a) | (n/a) |
| default_bank_account_id | str FK? | bank_account_id | (n/a) | (n/a) | (n/a) |
| balance | float? | account_balance / balance | (n/a) | (n/a) | (via account_balance_history) |
| currency_default | str? | currency | (n/a) | (n/a) | currency (via subscription) |
| delinquent | bool? | delinquent | (n/a) | (n/a) | (via state on account) |
| invoice_prefix | str? | invoice_prefix | (n/a) | (n/a) | (n/a) |
| invoice_settings_default_payment_method_id | str FK? | invoice_settings_default_payment_method | (n/a) | (n/a) | (n/a) |
| invoice_settings_footer | str? | invoice_settings_footer | (n/a) | (n/a) | (n/a) |
| invoice_settings_custom_fields | json? | invoice_settings.custom_fields | (n/a) | (n/a) | (n/a) |
| invoice_settings_rendering_options | json? | invoice_settings.rendering_options | (n/a) | (n/a) | (n/a) |
| tax_exempt | enum? | tax_exempt (none / exempt / reverse) | (n/a) | tax_exempt (on transaction) | tax_exempt (via plan_history) |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a — Recurly has separate envs) |
| metadata | json? | metadata | (n/a) | (n/a) | custom_* (via subscription_history) |
| is_deleted | bool? | is_deleted | (via updated_at convention) | (via deleted_at convention) | deleted_at |
| created_at | datetime | created | created_at | (via earliest transaction) | created_at |
| updated_at | datetime | (n/a — implicit) | updated_at | (via latest transaction) | updated_at |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **4/4** sur les attributs PSP-specific universaux (default_payment_method, balance, delinquent, tax_exempt). Adyen reportings n'exposent pas le customer en tant qu'entité (acheteur agrégé via merchant_reference dans `received_payments_report`).

**Champs RETIRÉS** (vivent dans `crm.CrmContact` et accédés via FK `crm_contact_id`) : `email`, `name`, `first_name` / `last_name`, `phone`, `company_name`, `description`, `nickname`, `reference_id`, `address_*` (line_1, line_2, city, postal_code, state, country), `shipping_*` (name, phone, address), `birthday`, `tax_info_tax_id` / `tax_info_type` / `tax_info_verification_status` (déprécié Stripe — ces tax_ids vivent en `payment.PaymentTaxId[]` cross-cut vers `accounting.AccountingContact.tax_id_principal`).

**Pattern read-path UI Payment** : pour afficher "Customer details" dans une UI de Payment, le frontend appelle d'abord `tpb-payment GET /customers/{id}` (champs PSP), puis `tpb-bastion → tpb-crm GET /contacts/{crm_contact_id}` (email/name/address). Coût : 1 hop HTTP additionnel — acceptable pour panel render hot-path. Alternative : endpoint composite `GET /payment/customers/{id}/with-contact` côté Payment qui fait le join cross-BC server-side et renvoie un DTO enrichi (read-only).

**Pattern sync vendor → TPB** : quand Stripe `customer.created` event arrive, l'adapter `StripeProducerAdapter` (a) crée le `PaymentCustomer` slim + (b) fire un outbox event `payment.customer_created { external_id, email, name, phone, address }` consommé par CRM qui upsert un `CrmContact` (idempotent par email) et populate `PaymentCustomer.crm_contact_id` via callback ou re-fetch.

### 3.2. PaymentMethod (PRODUCER)

Instrument de paiement tokenisé. Polymorphic via `kind` enum : carte, compte bancaire, wallet, BNPL, méthode locale (ideal, fpx, sepa_debit, au_becs_debit, etc.).

> 📍 **VOs polymorphes dépliés cross-vendor** : voir § 13.1 `PaymentMethodCard` / § 13.2 `PaymentMethodCardWallet` / § 13.3 `PaymentMethodNetworks` / § 13.4 `PaymentMethodBankAccount` (+ § 13.4bis mandate-flow GoCardless) / § 13.5 `PaymentMethodLocale` (Mollie deep) / § 13.6 `PaymentMethodBnpl` (Klarna 4 sub-products + Afterpay/Affirm).

| Champ | Type | Stripe `payment_method` + variants | Square `card` / `customer_card` | Braintree `credit_card` / `paypal_details` / `apple_pay_card` / `android_pay_details` / `samsung_pay_card_details` / `venmo_details` / `us_bank_account_details` / `local_payment_details` / `masterpass_card_details` / `visa_checkout_details` | Recurly `billing_info_history` |
|---|---|---|---|---|---|
| id | str PK | id | id | (token / id per variant) | id |
| customer_id | str FK | customer_id | (via customer_card.customer_id) | (via subscription.payment_method_token) | account_id |
| kind | enum | type (card / sepa_debit / au_becs_debit / fpx / ideal / bank_account / source / ...) | (always CARD for `card`, expand via additional tables) | (variant table determines kind) | payment_method_object |
| brand | str? | (via payment_method_card) | card_brand | (variant-specific : credit_card.card_type, paypal_details.payer_email's source brand) | payment_method_card_type |
| last4 | str? | (via payment_method_card) | last_4 | (per variant : credit_card.last_4, etc.) | payment_method_last_four |
| first_six | str? | (via payment_method_card) | (n/a) | (per variant : credit_card.bin) | payment_method_first_six |
| exp_month | int? | (via payment_method_card) | exp_month | exp_month per variant | payment_method_exp_month |
| exp_year | int? | (via payment_method_card) | exp_year | exp_year per variant | payment_method_exp_year |
| fingerprint | str? | (via payment_method_card) | fingerprint | (n/a — vendor-specific tokens) | (n/a) |
| cardholder_name | str? | billing_detail_name | cardholder_name | (n/a explicit) | first_name + last_name |
| billing_address_line_1 | str? | billing_detail_address_line_1 | billing_address_line_1 | (via transaction.billing_*) | billing_street_1 |
| billing_address_city | str? | billing_detail_address_city | billing_address_city | (via transaction.billing_*) | billing_city |
| billing_address_postal_code | str? | billing_detail_address_postal_code | billing_address_postal_code | (via transaction.billing_*) | billing_postal_code |
| billing_address_country | str? | billing_detail_address_country | (n/a) | (via transaction.billing_*) | billing_country |
| billing_email | str? | billing_detail_email | (n/a) | (n/a) | (n/a) |
| billing_phone | str? | billing_detail_phone | (n/a) | (n/a) | billing_phone |
| bank_name | str? | (via bank_account.bank_name) | (n/a) | us_bank_account_details.bank_name | (n/a) |
| bank_routing_number | str? | (via bank_account.routing_number) | (n/a) | us_bank_account_details.routing_number | (n/a) |
| paypal_email | str? | (via paypal source) | (n/a) | paypal_details.payer_email | (n/a) |
| wallet_type | enum? | (via payment_method_card.wallet_type) | (n/a) | (apple_pay / google_pay / samsung_pay / venmo via variant table) | (n/a) |
| is_default | bool? | (via customer.invoice_settings_default_payment_method == this.id) | (via customer.default_card) | (via subscription.payment_method_token) | (via account.has_billing_info) |
| is_active | bool? | (n/a — implicit) | (via customer_card.is_active) | (n/a — variant tables don't track active) | valid (via billing_info_history) |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| created_at | datetime | created | created_at | (via earliest transaction) | created_at |
| updated_at | datetime? | (n/a) | (n/a) | (n/a) | updated_at |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **4/4**.

**Polymorphisme `kind` — enum unifié** :

```
CARD                  → credit_card / debit_card (Visa, MC, Amex, Discover, JCB, ...)
BANK_ACCOUNT_ACH      → US ACH debit (Stripe us_bank_account, Braintree us_bank_account_details)
BANK_ACCOUNT_SEPA     → SEPA Direct Debit (Stripe sepa_debit, GoCardless, Mollie sepa)
BANK_ACCOUNT_BACS     → UK BACS (Stripe bacs_debit)
BANK_ACCOUNT_BECS     → AU BECS (Stripe au_becs_debit)
WALLET_APPLE_PAY      → Apple Pay token (Stripe wallet, Square card with wallet_type, Braintree apple_pay_card)
WALLET_GOOGLE_PAY     → Google Pay (Braintree android_pay_details)
WALLET_SAMSUNG_PAY    → Samsung Pay (Braintree samsung_pay_card_details)
WALLET_PAYPAL         → PayPal account (Braintree paypal_details, native PayPal)
WALLET_VENMO          → Venmo (Braintree venmo_details)
LOCAL_IDEAL           → iDEAL Netherlands (Stripe)
LOCAL_FPX             → FPX Malaysia (Stripe)
LOCAL_BANCONTACT      → Bancontact Belgium
LOCAL_SOFORT          → Sofort
LOCAL_GIROPAY         → Giropay Germany
LOCAL_P24             → Przelewy24 Poland
LOCAL_EPS             → EPS Austria
LOCAL_OXXO            → OXXO Mexico
BNPL_KLARNA           → Klarna (Stripe afterpay variant, Adyen)
BNPL_AFTERPAY         → Afterpay/Clearpay
BNPL_AFFIRM           → Affirm
GIFT_CARD             → store gift card (Square gift_card, Recurly gift_card)
CASH                  → in-person cash (Square cash_details, POS)
CHECK                 → manual check (accounting passthrough)
OTHER                 → fallback
```

`kind` est PRODUCER projection — chaque vendor expose un sous-ensemble. Un consumer CONSUMER voit juste `payment_method: str` (label libre — cf. § 2.2 PaymentPayment.payment_method). Le champ `kind` enrichi vit en PRODUCER.

### 3.3. PaymentIntent (PRODUCER)

> 📍 **VOs polymorphes dépliés cross-vendor** : voir § 13.7 `PaymentNextAction` (~20 variants Stripe + cross-vendor Adyen/Braintree/Mollie/GoCardless) / § 13.8 `ChargePaymentMethodDetails` (per-method + 3DS authentication + AVS/CVC + risk_score / processor_codes — critique pour debug declines / fraud forensics).

State machine `requires_payment_method → requires_confirmation → requires_action → processing → requires_capture → succeeded | canceled | failed`. Stripe-native concept ; les autres vendors ont des modèles plus simples mais alignables.

| Champ | Type | Stripe `payment_intent` + `charge` | Square `payment` | Braintree `transaction` | Recurly `transaction` |
|---|---|---|---|---|---|
| id | str PK | id (intent) ; charge linked via charge.payment_intent_id | id | id | id / uuid |
| customer_id | str FK | customer_id | customer_id | customer_id | account_id |
| payment_method_id | str FK? | payment_method_id | (via card_id on card_payment_details) | (via payment_method_token on subscription / on credit_card variant) | (via billing_info_history) |
| amount | float | amount | amount_money_amount | amount | amount |
| amount_capturable | float? | amount_capturable | (n/a — Square is sale-only by default, manual capture via delay_*) | (via authorized vs settled status) | (n/a) |
| amount_received | float? | amount_received | total_money_amount (when succeeded) | (via settlement) | amount (when status=success) |
| currency | str | currency | amount_money_currency | currency_iso_code | currency |
| status | enum | status (requires_payment_method / requires_confirmation / requires_action / processing / requires_capture / succeeded / canceled) | status (APPROVED / COMPLETED / FAILED / CANCELED) | status (authorized / submitted_for_settlement / settled / settlement_pending / settlement_declined / failed / voided / processor_declined / gateway_rejected) | status (pending / success / failed / void / declined) |
| capture_method | enum? | capture_method (automatic / manual) | (via delay_action) | (via type=sale vs type=authorize) | (via type) |
| confirmation_method | enum? | confirmation_method (automatic / manual) | (n/a) | (n/a) | (n/a) |
| description | str? | description | note | descriptor_name | customer_message |
| invoice_id | str FK? | (via charge.invoice_id) | (via order_id → invoice if present) | (via custom_fields) | invoice_id |
| order_id | str FK? | (via metadata) | order_id | order_id | (via invoice_id) |
| transfer_group | str? | transfer_group | (n/a) | (n/a) | (n/a) |
| transfer_data_destination | str? | transfer_data_destination | (n/a) | (via merchant_account_id) | (via payment_gateway_id) |
| application | str? | application | (n/a) | (via merchant_account_id) | (n/a) |
| application_fee_amount | float? | application_fee_amount | app_fee_money_amount | service_fee_amount | (n/a) |
| receipt_email | str? | receipt_email | buyer_email_address | (via billing_email) | (via email on account) |
| receipt_url | str? | (via charge.receipt_url) | receipt_url | (n/a) | (n/a) |
| receipt_number | str? | (via charge.receipt_number) | receipt_number | (n/a) | (n/a) |
| statement_descriptor | str? | statement_descriptor | (via descriptor on POS) | descriptor_name | (n/a) |
| failure_code | str? | last_payment_error_code | (n/a) | processor_response_code | gateway_response_code |
| failure_message | str? | last_payment_error_message | (n/a) | processor_response_text | gateway_response_values |
| failure_decline_code | str? | last_payment_error_decline_code | (n/a) | (via processor_response_type=decline) | status_code |
| canceled_at | datetime? | canceled_at | (via status=CANCELED + updated_at) | voided_at? | voided_at |
| cancellation_reason | enum? | cancellation_reason | (n/a) | (n/a) | (n/a) |
| connected_account_id | str FK? | connected_account_id | location_id | merchant_account_id | payment_gateway_id |
| on_behalf_of | str FK? | on_behalf_of | (n/a) | (n/a) | (n/a) |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (via metadata field) | custom_fields | custom_* |
| payment_method_types | json? | payment_method_types | (via source_type) | payment_instrument_type | payment_method_object |
| risk_assessment | PaymentRiskAssessment VO? | (via charge.outcome_*, fraud_details_*) | (n/a explicit, manual review on dispute) | risk_data_*, three_d_secure_info_* | (via gateway_*) |
| billing_details | PaymentBillingDetails VO? | (via charge.billing_detail_*) | billing_address_* | billing_address_* | billing_* |
| shipping_details | PaymentBillingDetails VO? | (via charge.shipping_*, payment_intent.shipping_*) | shipping_address_* | shipping_address_* | (via shipping_address_id) |
| recurring | bool? | (via setup_future_usage) | (n/a) | recurring | (via type=subscription) |
| network_transaction_id | str? | (via charge.outcome_*) | (n/a) | network_transaction_id | gateway_reference |
| processor_authorization_code | str? | (via charge.balance_transaction_id) | (n/a) | processor_authorization_code | gateway_approval_code |
| created | datetime | created | created_at | created_at | created_at |
| updated_at | datetime? | (via subsequent charges) | updated_at | updated_at | updated_at |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **4/4**.

**Note Stripe charge vs payment_intent** : Stripe maintient les deux. `payment_intent` est le state machine (modern), `charge` est l'attempt finalisé (legacy mais toujours présent). Le PRODUCER projette PaymentIntent comme aggregate root et **inline les champs charge** dans la même row PRODUCER (Stripe charge.id devient `last_charge_id` field NULLABLE). Pour les vendors qui n'ont pas la séparation (Square, Braintree, Recurly), une PaymentIntent row = une transaction.

### 3.4. PaymentSetupIntent (PRODUCER)

Tokenisation d'un payment method **sans charge immédiate** — pour off-session future use (subscription, mandate, MOTO).

| Champ | Type | Stripe `setup_intent` / `setup_attempt` | Square | Braintree | Recurly |
|---|---|---|---|---|---|
| id | str PK | id | (n/a — Square doesn't separate setup from charge) | (via verification — credit_card_verification table) | (via billing_info_history when no charge yet) |
| customer_id | str FK | customer_id | (n/a) | (via subscription as off-session) | account_id |
| payment_method_id | str FK | payment_method_id | (n/a) | (via credit_card.id) | (via billing_info_history) |
| status | enum | status (requires_payment_method / requires_confirmation / requires_action / processing / canceled / succeeded) | (n/a) | (via credit_card_verification.status) | (via billing_info.valid) |
| usage | enum? | usage (on_session / off_session) | (n/a) | (via subscription convention) | (n/a — implicit off_session) |
| description | str? | description | (n/a) | (n/a) | (n/a) |
| mandate | str? | mandate | (n/a) | (n/a) | (n/a) |
| single_use_mandate | str? | single_use_mandate | (n/a) | (n/a) | (n/a) |
| cancellation_reason | enum? | cancellation_reason | (n/a) | (n/a) | (n/a) |
| on_behalf_of | str FK? | on_behalf_of | (n/a) | (n/a) | (n/a) |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| created | datetime | created | (n/a) | (via credit_card_verification.created_at) | created_at |
| raw | json | passthrough | (n/a) | passthrough | passthrough |

PRODUCER cross-ref : **3/4** (Square ne sépare pas setup vs charge).

### 3.5. PaymentCheckoutSession / PaymentLink (PRODUCER richesse)

CONSUMER expose `PaymentLink` (cf. § 2.1). PRODUCER capture la richesse de Stripe `checkout_session` (43 cols) qui est l'engine sous-jacent.

| Champ | Type | Stripe `checkout_session` | Square `invoice` (mode hosted) | Braintree | Recurly hosted_pages |
|---|---|---|---|---|---|
| id | str PK | id | id | (n/a — no hosted) | (via plan_history.hosted_pages_*) |
| customer_id | str FK? | customer_id | (n/a) | (n/a) | (via account_id) |
| payment_intent_id | str FK? | payment_intent_id | (via order_id → payment) | (n/a) | (n/a) |
| setup_intent_id | str FK? | setup_intent_id | (n/a) | (n/a) | (n/a) |
| subscription_id | str FK? | subscription_id | subscription_id | (n/a) | (n/a) |
| mode | enum | mode (payment / setup / subscription) | (always payment) | (n/a) | (n/a) |
| status | enum | status (open / complete / expired) | status (DRAFT / SCHEDULED / UNPAID / PARTIALLY_PAID / PAID / PARTIALLY_REFUNDED / REFUNDED / CANCELED / FAILED) | (n/a) | (n/a) |
| payment_status | enum? | payment_status (paid / unpaid / no_payment_required) | (via status enum) | (n/a) | (n/a) |
| amount | float? | (via line items / total_details) | (via order_id → order.total) | (n/a) | (n/a) |
| currency | str? | currency | (via order) | (n/a) | (n/a) |
| url | str | url | public_url | (n/a) | hosted_pages_success_url |
| success_url | str? | success_url | (via accepted_payment_method_*) | (n/a) | hosted_pages_success_url |
| cancel_url | str? | cancel_url | (n/a) | (n/a) | hosted_pages_cancel_url |
| client_reference_id | str? | client_reference_id | reference_id (on order) | (n/a) | (n/a) |
| expires_at | datetime? | expires_at | (n/a) | (n/a) | (n/a) |
| locale | str? | locale | (via location.timezone for tz, no locale) | (n/a) | (n/a) |
| billing_address_collection | enum? | billing_address_collection | (n/a) | (n/a) | (n/a) |
| phone_number_collection_enabled | bool? | phone_number_collection_enabled | (n/a) | (n/a) | (n/a) |
| tax_id_collection_enabled | bool? | tax_id_collection_enabled | (n/a) | (n/a) | (n/a) |
| automatic_tax_enabled | bool? | automatic_tax_enabled | (n/a) | (n/a) | (n/a) |
| automatic_tax_status | enum? | automatic_tax_status | (n/a) | (n/a) | (n/a) |
| allow_promotion_codes | bool? | allow_promotion_codes | (n/a) | (n/a) | (n/a) |
| consent_promotions | str? | consent_promotions | (n/a) | (n/a) | (n/a) |
| payment_link_id | str FK? | payment_link | (n/a) | (n/a) | (n/a) |
| recovered_from | str? | recovered_from | (n/a) | (n/a) | (n/a) |
| submit_type | enum? | submit_type (auto / pay / book / donate) | (n/a) | (n/a) | (n/a) |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| shipping_line_1 | str? | shipping_line_1 | (n/a) | (n/a) | (n/a) |
| shipping_line_2 | str? | shipping_line_2 | (n/a) | (n/a) | (n/a) |
| shipping_city | str? | shipping_city | (n/a) | (n/a) | (n/a) |
| shipping_postal_code | str? | shipping_postal_code | (n/a) | (n/a) | (n/a) |
| shipping_state | str? | shipping_state | (n/a) | (n/a) | (n/a) |
| shipping_country | str? | shipping_country | (n/a) | (n/a) | (n/a) |
| shipping_name | str? | shipping_name | (n/a) | (n/a) | (n/a) |
| created | datetime | (via expires_at - default_lifetime) | created_at | (n/a) | (n/a) |
| raw | json | passthrough | passthrough | (n/a) | (n/a) |

PRODUCER cross-ref : **2/4** (Stripe + Square partial). Hosted checkout est dominé par Stripe ; Braintree/Recurly utilisent leur propre UI custom, pas une session enregistrée par-PSP.

### 3.6. PaymentRefund (PRODUCER richesse)

CONSUMER cf. § 2.3. PRODUCER ajoute le lien vers la balance entry et l'erreur du gateway.

| Champ | Type | Stripe `refund` | Square `refund` | Braintree (transaction with type=credit) | Recurly (transaction with type=refund) |
|---|---|---|---|---|---|
| id | str PK | id | id | id | id |
| payment_intent_id | str FK? | payment_intent_id | (via payment_id → payment.id → payment_intent_id) | refunded_transaction_id | original_transaction_id |
| charge_id | str FK? | charge_id | payment_id | refunded_transaction_id | original_transaction_id |
| balance_transaction_id | str FK? | balance_transaction_id | (n/a explicit) | (via settlement) | (via invoice_id) |
| failure_balance_transaction_id | str FK? | failure_balance_transaction_id | (n/a) | (n/a) | (n/a) |
| amount | float | amount | amount_amount | amount | amount |
| currency | str | currency | amount_currency | currency_iso_code | currency |
| status | enum | status (pending / succeeded / failed / canceled / requires_action) | status (PENDING / COMPLETED / FAILED / REJECTED) | status (settled / settling / failed / submitted_for_settlement) | status (success / pending / failed / void) |
| reason | enum? | reason (duplicate / fraudulent / requested_by_customer / expired_uncaptured_charge) | reason | (via custom) | (via type) |
| failure_reason | str? | failure_reason | (n/a explicit) | processor_response_text | gateway_response_values |
| receipt_number | str? | receipt_number | (n/a) | (n/a) | (n/a) |
| description | str? | description | (n/a explicit) | (n/a) | customer_message |
| processing_fee | PaymentMoney VO? | (via balance_transaction.fee) | processing_fee_amount + processing_fee_currency | service_fee_amount | (via fee on transaction) |
| connected_account_id | str FK? | connected_account_id | location_id | merchant_account_id | payment_gateway_id |
| metadata | json? | metadata | (n/a) | custom_fields | custom_* |
| created | datetime | created | created_at | created_at | created_at |
| updated_at | datetime? | (n/a) | (n/a) | updated_at | updated_at |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **4/4**.

### 3.7. PaymentDispute (PRODUCER)

> 📍 **VOs polymorphes dépliés cross-vendor** : voir § 13.9 `PaymentDisputeEvidence` (~40 fields Stripe + Visa CE3.0 / Mastercard Compelling Evidence + Square dispute_evidence + Braintree custom).

Chargeback / pre-arbitration / arbitration. Reason codes Visa/MC/Amex/Discover.

| Champ | Type | Stripe `dispute` | Square `dispute` | Braintree `dispute` | Adyen `dispute_report` |
|---|---|---|---|---|---|
| id | str PK | id | id | id | (composite via psp_reference + dispute_psp_reference) |
| charge_id | str FK | charge_id | disputed_payment_id | transaction_id | (via merchant_reference → payment_intent) |
| original_dispute_id | str FK? | (n/a) | (n/a) | original_dispute_id | (n/a) |
| amount | float | amount | amount_money_amount | amount | (via dispute_currency_amount) |
| amount_won | float? | (n/a explicit — via balance_transaction reversal) | (n/a) | amount_won | (via accepted/won outcome amount) |
| currency | str | currency | amount_money_currency | currency_iso_code | dispute_currency |
| reason | enum | reason (bank_cannot_process / check_returned / credit_not_processed / customer_initiated / debit_not_authorized / duplicate / fraudulent / general / incorrect_account_details / insufficient_funds / product_not_received / product_unacceptable / subscription_canceled / unrecognized) | reason | reason | dispute_reason_code |
| reason_code | str? | (via reason) | (via reason mapping) | reason_code | dispute_reason_code |
| reason_description | str? | (n/a) | (via reason mapping) | reason_description | dispute_reason_description |
| status | enum | status (warning_needs_response / warning_under_review / warning_closed / needs_response / under_review / charge_refunded / won / lost) | state (INQUIRY_EVIDENCE_REQUIRED / INQUIRY_PROCESSING / INQUIRY_CLOSED / EVIDENCE_REQUIRED / PROCESSING / WON / LOST / ACCEPTED) | status (open / lost / won / accepted / expired) | dispute_status |
| kind | enum? | (n/a — Stripe doesn't distinguish) | (via state inquiry vs dispute) | kind (CHARGEBACK / PRE_ARBITRATION / RETRIEVAL) | dispute_event_type |
| chargeback_protection_level | str? | (n/a) | (n/a) | chargeback_protection_level | (n/a) |
| pre_dispute_program | str? | (n/a) | (n/a) | pre_dispute_program | (n/a) |
| case_number | str? | (via metadata) | brand_dispute_id | case_number | (via dispute_psp_reference) |
| reference_number | str? | (n/a explicit) | (n/a) | reference_number | (via merchant_reference) |
| network_reason_code | str? | (via evidence_details) | (via brand_dispute_id) | reason_code | dispute_reason_code |
| card_brand | str? | (via charge.card.brand) | card_brand | (via credit_card.card_type) | payment_method_variant |
| reply_by_date | datetime? | evidence_details_due_by | due_at | reply_by_date | dispute_defense_period_end |
| received_date | datetime? | (n/a — uses created) | created_at | received_date | dispute_event_date |
| opened_date | datetime? | (n/a — uses created) | (via state INQUIRY_PROCESSING transition) | opened_date | dispute_event_date |
| won_date | datetime? | (n/a — via status=won + updated) | (via state WON + updated_at) | won_date | (via dispute_status=Won) |
| processor_comments | str? | (n/a) | (n/a) | processor_comments | (n/a) |
| balance_transaction_id | str FK? | balance_transaction | (n/a explicit) | (n/a) | (via batch_id) |
| is_charge_refundable | bool? | is_charge_refundable | (n/a) | (n/a) | (n/a) |
| evidence | PaymentDisputeEvidence[] | evidence_* (inline) + evidence_details_* | (via dispute_evidence table — § 3.8) | (via custom dispute submission API) | (n/a) |
| connected_account_id | str FK? | connected_account_id | location_id | merchant_account_id | merchant_account_code |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| created | datetime | created | created_at | created_date | dispute_event_date |
| updated_at | datetime? | (n/a) | updated_at | updated_date | (n/a) |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **4/4** (Stripe + Square + Braintree transactional ; Adyen reporting).

### 3.8. PaymentDisputeEvidence (PRODUCER, value object)

Évidence soumise pour contester un dispute.

| Champ | Type | Stripe (inline on dispute) | Square `dispute_evidence` | Braintree (custom API) | Adyen |
|---|---|---|---|---|---|
| id | str PK | (n/a — implicit via dispute) | id | (custom) | (n/a) |
| dispute_id | str FK | (parent) | dispute_id | (parent) | (n/a) |
| kind | enum | (40+ fields : access_activity_log / billing_address / cancellation_policy / customer_communication / customer_email_address / customer_name / customer_purchase_ip / customer_signature / duplicate_charge_documentation / duplicate_charge_explanation / duplicate_charge_id / product_description / receipt / refund_policy / refund_policy_disclosure / refund_refusal_explanation / service_date / service_documentation / shipping_address / shipping_carrier / shipping_date / shipping_documentation / shipping_tracking_number / uncategorized_file / uncategorized_text / ...) | evidence_type | (custom) | (n/a) |
| filename | str? | (filenames embedded in field) | evidence_filename | (custom) | (n/a) |
| filetype | str? | (n/a) | evidence_filetype | (custom) | (n/a) |
| value | str? | (text fields directly) | (n/a — file based) | (custom) | (n/a) |
| uploaded_at | datetime? | (n/a) | uploaded_at | (custom) | (n/a) |
| raw | json? | (passthrough subset) | passthrough | (custom) | (n/a) |

CRUD : pas de CRUD propre — manipulé via PaymentDispute submit endpoint.

### 3.9. PaymentPayout (PRODUCER richesse)

CONSUMER cf. § 2.4. PRODUCER ajoute destination (bank account vs card), méthode (standard / instant), reconciliation status, source type breakdown.

| Champ | Type | Stripe `payout` + `payout_balance_transaction` | Square (implicit, inferred via balance) | Braintree (via merchant_account.disbursement) | Adyen `settlement_detail_report` + `external_settlement_detail_report` |
|---|---|---|---|---|---|
| id | str PK | id | (n/a explicit) | (via disbursement_id on transaction) | batch_number |
| destination_bank_account_id | str FK? | destination_bank_account_id | (via merchant.bank_account) | (via merchant_account) | (via merchant_account_code) |
| destination_card_id | str FK? | destination_card_id | (n/a) | (n/a) | (n/a) |
| amount | float | amount | (n/a) | (via disbursement.amount on transaction) | net_settlement_amount |
| currency | str | currency | (n/a) | currency_iso_code | settlement_currency |
| status | enum | status (paid / pending / in_transit / canceled / failed) | (n/a) | (via disbursement_date) | (always settled in report) |
| arrival_date | datetime? | arrival_date | (n/a) | disbursement_date | settlement_date |
| automatic | bool? | automatic | (n/a) | (always automatic) | (always automatic) |
| description | str? | description | (n/a) | (n/a) | (n/a) |
| failure_code | str? | failure_code | (n/a) | (n/a) | (n/a) |
| failure_message | str? | failure_message | (n/a) | (n/a) | (n/a) |
| failure_balance_transaction_id | str FK? | failure_balance_transaction_id | (n/a) | (n/a) | (n/a) |
| balance_transaction_id | str FK? | balance_transaction_id | (n/a) | (n/a) | (n/a) |
| method | enum? | method (standard / instant) | (n/a) | (n/a) | (n/a) |
| reconciliation_status | enum? | reconciliation_status | (n/a) | (n/a) | (n/a) |
| source_type | enum? | source_type (card / bank_account / fpx / bitcoin_receiver / alipay_account) | (n/a) | (n/a) | (n/a) |
| statement_descriptor | str? | statement_descriptor | (n/a) | (n/a) | (n/a) |
| type | enum? | type (bank_account / card) | (n/a) | (n/a) | (n/a) |
| connected_account_id | str FK? | connected_account_id | (via location) | merchant_account_id | merchant_account_code |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| gross_amount | float? | (via balance_transaction breakdown) | (n/a) | (n/a) | gross_settlement_amount |
| fees_amount | float? | (via balance_transaction breakdown) | (n/a) | (via service_fee_amount on transaction) | total_fees |
| created | datetime | created | (n/a) | (n/a) | settlement_date |
| raw | json | passthrough | (n/a) | passthrough | passthrough |

PRODUCER cross-ref : **3/4** (Stripe explicit, Braintree via disbursement, Adyen reporting ; Square implicit).

### 3.10. PaymentTransfer (PRODUCER)

Marketplace / Connect — transfert de fonds entre comptes connectés (platform → marchand-vendeur).

| Champ | Type | Stripe `transfer` + `transfer_reversal` | Square (additional_tender_recipient) | Braintree (n/a — handled via merchant_account split) | Adyen (platform_margins_report) |
|---|---|---|---|---|---|
| id | str PK | id | (n/a explicit, via order.additional_tender_recipient) | (n/a) | (n/a) |
| destination | str | destination | (n/a) | (n/a) | (via destination_account) |
| destination_payment | str FK? | destination_payment | (n/a) | (n/a) | (n/a) |
| destination_payment_id | str FK? | destination_payment_id | (n/a) | (n/a) | (n/a) |
| source_transaction | str FK? | source_transaction | (n/a) | (n/a) | (n/a) |
| source_transaction_id | str FK? | source_transaction_id | (n/a) | (n/a) | (n/a) |
| balance_transaction_id | str FK? | balance_transaction_id | (n/a) | (n/a) | (n/a) |
| amount | float | amount | (via additional_tender amount) | (n/a) | platform_margin |
| amount_reversed | float? | amount_reversed | (n/a) | (n/a) | (n/a) |
| currency | str | currency | (n/a) | (n/a) | platform_margin_currency |
| description | str? | description | (n/a) | (n/a) | (n/a) |
| reversed | bool? | reversed | (n/a) | (n/a) | (n/a) |
| source_type | enum? | source_type | (n/a) | (n/a) | (n/a) |
| transfer_group | str? | transfer_group | (n/a) | (n/a) | (n/a) |
| application_fee | PaymentApplicationFee VO? | (via application_fee.id linking transfer.id) | (n/a) | (n/a) | (n/a) |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| created | datetime | created | (n/a) | (n/a) | (n/a) |
| raw | json | passthrough | passthrough | (n/a) | passthrough |

PRODUCER cross-ref : **2/4** (Stripe explicite ; Adyen via reporting). Marketplace est un Stripe-flavor dominant.

**Note** : `application_fee` (Stripe `application_fee` + `application_fee_refund`) est un sous-cas de Transfer — la commission perçue par la platform sur la transaction du marchand. On l'inline en VO sur PaymentTransfer plutôt qu'entité séparée (3 cols utiles).

### 3.11. PaymentBalanceEntry (PRODUCER)

**Atome accounting du PSP**. Chaque charge / refund / payout / fee / transfer / adjustment qui touche le solde du marchand génère une `balance_transaction` chez Stripe (et équivalent chez Adyen `payments_accounting_report`). C'est le grain fin pour réconcilier le PSP balance avec le ledger comptable interne.

| Champ | Type | Stripe `balance_transaction` | Square (implicit via payment.amount + processing_fee) | Braintree (via transaction settlement_*) | Adyen `payments_accounting_report` + `non_transactional_scheme_fees_report` |
|---|---|---|---|---|---|
| id | str PK | id | (synthetic via payment_id + kind) | (synthetic via transaction_id + kind) | psp_reference + journal_type |
| amount | float | amount | (per-row from payment / refund / processing_fee) | amount or service_fee_amount | gross_debit / gross_credit |
| net | float? | net | (computed amount - fee) | (computed) | net_debit / net_credit |
| fee | float? | fee | processing_fee_amount | service_fee_amount | commission |
| currency | str | currency | amount_money_currency | currency_iso_code | gross_currency |
| exchange_rate | float? | exchange_rate | (n/a) | (n/a) | exchange_rate |
| kind | enum | type (charge / refund / payout / payment / payment_failure_refund / payment_refund / transfer / transfer_failure / transfer_refund / adjustment / application_fee / application_fee_refund / contribution / issuing_authorization_hold / issuing_authorization_release / issuing_dispute / issuing_transaction / network_cost / reserved_funds / stripe_fee / stripe_fx_fee / tax_fee / topup / topup_reversal / validation) | (kind=PAYMENT / REFUND / FEE inferred) | (kind=SALE / REFUND / SETTLE / FEE inferred) | journal_type / record_type |
| reporting_category | enum? | reporting_category | (n/a) | (n/a) | (via journal_type aggregation) |
| status | enum? | status (available / pending) | (n/a) | (via transaction.status) | settlement_status |
| available_on | datetime? | available_on | (n/a) | (n/a) | settlement_date |
| source | str FK? | source (polymorphic — charge_id / refund_id / payout_id / transfer_id / dispute_id / ...) | payment_id / refund_id | transaction_id | psp_reference |
| connected_account_id | str FK? | connected_account_id | location_id | merchant_account_id | merchant_account_code |
| description | str? | description | (n/a) | (n/a) | description |
| accounting_journal_entry_id | str FK? | (n/a — engine fill, see § 4) | (n/a) | (n/a) | (n/a) |
| created | datetime | created | created_at | created_at | booking_date |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **4/4** (Stripe explicit, Adyen explicit, Square + Braintree via composition).

### 3.12. PaymentSubscription (PRODUCER richesse)

CONSUMER cf. § 2.5. PRODUCER ajoute trial mechanics, billing thresholds, pause collection, latest_invoice link, cancellation details.

| Champ | Type | Stripe `subscription_history` | Square (via invoice_payment_request recurring) | Braintree `subscription` | Recurly `subscription_history` |
|---|---|---|---|---|---|
| id | str PK | id | (via subscription_id field on invoice) | id | id / uuid |
| customer_id | str FK | customer_id | (via invoice.customer_id) | (via subscription.customer_id implicit through plan_id) | account_id |
| status | enum | status (trialing / active / past_due / canceled / unpaid / incomplete / incomplete_expired / paused) | (via invoice.status repeating) | status (Active / Canceled / Expired / PastDue / Pending) | state (active / canceled / expired / future / paused) |
| start | datetime? | start | (n/a) | first_billing_date | activated_at |
| start_date | datetime? | start_date | (n/a) | first_billing_date | activated_at |
| current_period_start | datetime? | current_period_start | (n/a) | billing_period_start_date | current_period_started_at |
| current_period_end | datetime? | current_period_end | (n/a) | billing_period_end_date | current_period_ends_at |
| current_term_start | datetime? | (n/a) | (n/a) | (n/a) | current_term_started_at |
| current_term_end | datetime? | (n/a) | (n/a) | paid_through_date | current_term_ends_at |
| billing | enum? | billing (charge_automatically / send_invoice) | (n/a) | (n/a) | collection_method (automatic / manual) |
| collection_method | enum? | collection_method | (n/a) | (n/a) | collection_method |
| billing_cycle_anchor | datetime? | billing_cycle_anchor | (n/a) | (via billing_day_of_month) | (n/a) |
| billing_threshold_amount_gte | float? | billing_threshold_amount_gte | (n/a) | (n/a) | (n/a) |
| billing_threshold_reset_billing_cycle_anchor | bool? | billing_threshold_reset_billing_cycle_anchor | (n/a) | (n/a) | (n/a) |
| cancel_at | datetime? | cancel_at | (n/a) | (n/a) | (n/a) |
| canceled_at | datetime? | canceled_at | (n/a) | (via status=Canceled + updated_at) | canceled_at |
| cancel_at_period_end | bool? | cancel_at_period_end | (n/a) | (n/a) | (n/a) |
| cancellation_reason | enum? | cancellation_details_reason | (n/a) | (n/a) | expiration_reason |
| cancellation_feedback | enum? | cancellation_details_feedback | (n/a) | (n/a) | (n/a) |
| cancellation_comment | str? | cancellation_details_comment | (n/a) | (n/a) | customer_notes |
| ended_at | datetime? | ended_at | (n/a) | (n/a) | expires_at |
| pause_collection_behavior | enum? | pause_collection_behavior | (n/a) | (n/a) | (via state=paused) |
| pause_collection_resumes_at | datetime? | pause_collection_resumes_at | (n/a) | (n/a) | (via remaining_pause_cycles) |
| paused_at | datetime? | (via status=paused) | (n/a) | (n/a) | paused_at |
| trial_start | datetime? | trial_start | (n/a) | (via has_trial_period flag) | trial_started_at |
| trial_end | datetime? | trial_end | (n/a) | (via trial_duration + first_billing_date) | trial_ends_at |
| application_fee_percent | float? | application_fee_percent | (n/a) | (n/a) | (n/a) |
| days_until_due | int? | days_until_due | (n/a) | (n/a) | net_terms |
| default_payment_method_id | str FK? | default_payment_method_id | (n/a) | payment_method_token | (via account.billing_info_id) |
| default_source_id | str FK? | default_source_id | (n/a) | (n/a) | (n/a) |
| latest_invoice_id | str FK? | latest_invoice_id | (n/a) | (n/a) | (n/a — Recurly uses invoice_subscription_history join) |
| pending_setup_intent_id | str FK? | pending_setup_intent_id | (n/a) | (n/a) | (n/a) |
| quantity | int? | quantity | (n/a) | (n/a) | quantity |
| tax_percent | float? | tax_percent | (n/a) | (n/a) | tax_exempt |
| auto_renew | bool? | (via cancel_at_period_end inverted) | (n/a) | (via never_expires) | auto_renew |
| failure_count | int? | (via status=past_due + dunning attempts) | (n/a) | failure_count | (via past_due cycles) |
| balance | float? | (n/a) | (n/a) | balance | (via account_balance_history) |
| description | str? | (n/a) | (n/a) | description | description |
| livemode | bool? | livemode | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | custom_* |
| created | datetime | created | (n/a) | created_at | created_at |
| updated_at | datetime? | (n/a) | (n/a) | updated_at | updated_at |
| raw | json | passthrough | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **3/4** (Stripe + Braintree + Recurly natifs ; Square partial via repeating invoice).

### 3.13. PaymentSubscriptionItem (PRODUCER)

Ligne de subscription (1 sub peut avoir N items, chacun avec son price/plan/quantity).

| Champ | Type | Stripe `subscription_item` | Square | Braintree `subscription_add_on` | Recurly `subscription_add_on_history` |
|---|---|---|---|---|---|
| id | str PK | id | (n/a) | id | id |
| subscription_id | str FK | subscription_id | (n/a) | subscription_id | subscription_id |
| price_id | str FK? | price_id | (n/a) | (via plan_id pattern) | (via plan_add_on_history.id) |
| plan_id | str FK? | (legacy) | (n/a) | plan_id | plan_id |
| quantity | int? | quantity | (n/a) | quantity | quantity |
| billing_thresholds_usage_gte | int? | billing_thresholds_usage_gte | (n/a) | (n/a) | (n/a) |
| tax_rates | json? | (via subscription_tax_rate) | (n/a) | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) | (n/a) |
| created | datetime? | created | (n/a) | created_at | created_at |
| raw | json | passthrough | (n/a) | passthrough | passthrough |

PRODUCER cross-ref : **3/4**.

### 3.14. PaymentSubscriptionSchedule (PRODUCER)

Calendar de phases pour subscription complexe (e.g. trial puis tier 1 puis tier 2).

| Champ | Type | Stripe `subscription_schedule` + `phase` + `phase_plan` | Recurly `subscription_change_history` |
|---|---|---|---|
| id | str PK | id | id |
| subscription_id | str FK? | (subscription created from schedule) | subscription_id |
| customer_id | str FK | (via subscription) | (via subscription) |
| status | enum | (active / canceled / completed / not_started / released) | (via deleted_at + activated state) |
| current_phase_start_date | datetime? | (via phase iteration) | (via activate_at) |
| current_phase_end_date | datetime? | (via phase iteration) | (via current_term_ends_at) |
| phases | json[] | (via phase + phase_plan tables) | (single change at a time, no phase array) |
| end_behavior | enum? | (release / cancel) | (n/a) |
| created | datetime | created | created_at |
| raw | json | passthrough | passthrough |

PRODUCER cross-ref : **2/4** (Stripe explicit, Recurly partial). Square / Braintree n'ont pas de schedule natif.

### 3.15. PaymentPlan (PRODUCER)

Pricing template legacy — Stripe le maintient pour compat mais recommande `Price` (cf. § 3.16). Braintree et Recurly utilisent `Plan` natif.

| Champ | Type | Stripe `plan` | Braintree `plan` | Recurly `plan_history` |
|---|---|---|---|---|
| id | str PK | id | id | id |
| product_id | str FK | product_id | (n/a — Braintree plan is standalone) | (n/a — Recurly plan is standalone) |
| name | str? | nickname | name | name |
| description | str? | (n/a) | description | description |
| code | str? | (n/a) | (via id) | code |
| amount | float | amount | price | (via plan_currency_history) |
| currency | str | currency | currency_iso_code | (via plan_currency_history) |
| interval | enum | interval (day / week / month / year) | billing_frequency (number of months) | interval_unit (months / days) |
| interval_count | int? | interval_count | (n/a — implied) | interval_length |
| billing_scheme | enum? | billing_scheme (per_unit / tiered) | (n/a) | (n/a) |
| usage_type | enum? | usage_type (licensed / metered) | (n/a) | (n/a) |
| aggregate_usage | enum? | aggregate_usage (sum / last_during_period / last_ever / max) | (n/a) | (n/a) |
| tiers_mode | enum? | tiers_mode (graduated / volume) | (n/a) | (n/a) |
| trial_period_days | int? | trial_period_days | trial_duration | trial_length |
| trial_period_unit | enum? | (always day) | trial_duration_unit | trial_unit |
| number_of_billing_cycles | int? | (n/a) | number_of_billing_cycles | total_billing_cycles |
| billing_day_of_month | int? | (n/a) | billing_day_of_month | (n/a) |
| auto_renew | bool? | (n/a) | (n/a) | auto_renew |
| accounting_code | str? | (n/a) | (n/a) | accounting_code |
| tax_code | str? | (n/a) | (n/a) | tax_code |
| tax_exempt | bool? | (n/a) | (n/a) | tax_exempt |
| setup_fee_accounting_code | str? | (n/a) | (n/a) | setup_fee_accounting_code |
| hosted_pages_success_url | str? | (n/a) | (n/a) | hosted_pages_success_url |
| hosted_pages_cancel_url | str? | (n/a) | (n/a) | hosted_pages_cancel_url |
| hosted_pages_bypass_confirmation | bool? | (n/a) | (n/a) | hosted_pages_bypass_confirmation |
| hosted_pages_display_quantity | bool? | (n/a) | (n/a) | hosted_pages_display_quantity |
| state | enum? | active | (n/a — implicit) | state |
| livemode | bool? | livemode | (n/a) | (n/a) |
| metadata | json? | metadata | (n/a) | (n/a) |
| is_deleted | bool? | is_deleted | (n/a) | deleted_at |
| created | datetime | created | created_at | created_at |
| updated_at | datetime? | (n/a) | updated_at | updated_at |
| raw | json | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **3/4**. (Square n'a pas de plan natif — repeating invoice).

### 3.16. PaymentPrice (PRODUCER) — thin mirror Stripe-managed du master `commerce.CommercePrice`

🟠 **Mirror, pas duplication** (cf. § 12.2 / § 12.7 / refonte 2026-05-07). Cette entité **ne réplique PAS** le schéma Stripe Price. Elle se contente de tracker l'existence du mirror Stripe-side et son état de sync. Tous les attributs de pricing (currency, unit_amount, tiers, recurring_*, custom_unit_amount, billing_scheme, etc.) vivent **uniquement** en `commerce.CommercePrice` (cf. `d_commerce.md` § 3.23, master canonical, 21/21 props Stripe couvertes).

#### Schéma slim (D1 `tpb-payment.payment_price`)

| Champ | Type | Description |
|---|---|---|
| id | str PK | identifiant interne `tpb-payment` |
| external_id | str | id Stripe (ex: `price_1Abc...`) — unique per (vendor, livemode) |
| commerce_price_id | str FK **NOT NULL** | master canonical `commerce.CommercePrice.id` (cf. `d_commerce.md` § 3.23). Mirror sans master = illégal — fail loud DRIFT_DETECTED. |
| vendor | enum | `stripe` / (futur autres PSPs si on étend le pattern mirror) |
| livemode | bool | Stripe test/prod traceability |
| sync_status | enum | `pending` / `in_sync` / `drift_detected` / `sync_failed` |
| last_synced_at | datetime? | dernier push réussi vers Stripe |
| last_sync_error | str? | message d'erreur du dernier sync_failed (debug) |
| raw | json? | snapshot du payload Stripe au dernier push (audit / drift detection) |
| is_deleted | bool? | soft-delete côté Payment (l'entité Stripe peut survivre — Stripe ne hard-delete pas un Price utilisé par une Subscription) |
| created_at | datetime | |
| updated_at | datetime | |

**C'est tout.** 11 champs au lieu de 23 dans la version pré-refonte. Aucune duplication des attributs catalog.

#### Lectures runtime — render UI Payment

Quand un panel Payment doit afficher "le prix de ce truc" (ex: ligne d'invoice, détail subscription), il :
1. Lit `payment.PaymentPrice` (mirror tracking) → trouve `commerce_price_id`
2. Cross-BC HTTP `tpb-bastion → tpb-commerce GET /prices/{id}` → récupère unit_amount, currency, recurring_interval, tiers, etc.
3. Affiche les attributs depuis Commerce.

Coût : 1 hop HTTP additionnel par render. Acceptable. Alternative : endpoint composite côté Payment (`GET /payment/prices/{id}/with-commerce`) qui fait le join cross-BC server-side et renvoie un DTO enrichi.

#### Cross-vendor (mirror direction)

Aujourd'hui Stripe-only — c'est le seul PSP qui expose un `Price` resource catalogable. Si on étend le pattern à d'autres PSPs un jour, le `vendor` enum permet de tracker plusieurs mirrors par `commerce_price_id` (1 master ↔ N mirrors PSPs).

### 3.17. PaymentProduct (PRODUCER) — thin mirror Stripe-managed du master `commerce.CommerceItem`

🟠 **Mirror, pas duplication** (cf. § 12.2 / § 12.7 / refonte 2026-05-07). Cette entité **ne réplique PAS** le schéma Stripe Product. Tous les attributs catalog (name, description, images, package_dimensions, marketing_features, statement_descriptor, unit_label, tax_code, marketing_url, default_price_id, shippable, etc.) vivent **uniquement** en `commerce.CommerceItem` (cf. `d_commerce.md` § 2.1, master canonical, 18/18 props Stripe couvertes).

#### Schéma slim (D1 `tpb-payment.payment_product`)

| Champ | Type | Description |
|---|---|---|
| id | str PK | identifiant interne `tpb-payment` |
| external_id | str | id Stripe (ex: `prod_1Abc...`) — unique per (vendor, livemode) |
| commerce_item_id | str FK **NOT NULL** | master canonical `commerce.CommerceItem.id` (cf. `d_commerce.md` § 2.1). Mirror sans master = illégal — fail loud DRIFT_DETECTED. |
| vendor | enum | `stripe` / (futur autres PSPs si on étend) |
| livemode | bool | Stripe test/prod traceability |
| sync_status | enum | `pending` / `in_sync` / `drift_detected` / `sync_failed` |
| last_synced_at | datetime? | dernier push réussi vers Stripe |
| last_sync_error | str? | message d'erreur (debug) |
| raw | json? | snapshot du payload Stripe au dernier push (audit / drift detection) |
| is_deleted | bool? | soft-delete côté Payment |
| created_at | datetime | |
| updated_at | datetime | |

**11 champs au lieu de 22 dans la version pré-refonte.** Zéro duplication des attributs catalog.

#### Pattern de sync (Commerce → Payment, push)

1. Mutation `CommerceItem` côté Commerce → outbox event `commerce.item_created` / `commerce.item_updated` / `commerce.item_deleted`.
2. Engine Payment subscribe l'event.
3. Engine lit le master `CommerceItem` (Commerce HTTP), construit le payload Stripe (mappant les 18 fields catalog → Stripe Product schema), push vers Stripe via SDK (`stripe.products.create/update/delete`).
4. Engine met à jour `payment.PaymentProduct` : `external_id`, `last_synced_at`, `sync_status=in_sync`, `raw=<stripe response>`.
5. Si push échoue → `sync_status=sync_failed`, `last_sync_error=<message>`. Cron `watch-and-retire-payment-sync-drift` détecte les rows stale > 24h.

#### Lectures runtime — render UI Payment

Idem § 3.16 : panel Payment qui doit afficher "le produit lié à ce paiement" lit `commerce_item_id` puis cross-BC HTTP vers `tpb-commerce GET /items/{id}`.

#### Cross-vendor (mirror direction)

Stripe-only aujourd'hui. Si TPB encaisse via Adyen/Braintree un jour, ces PSPs n'ont pas de notion de "Product catalogable côté PSP" → pas de mirror nécessaire pour eux. Stripe est l'exception qui force ce pattern mirror catalog.

#### Pourquoi le test skill RDD

> "PaymentProduct existerait-il sans Payment ?" → OUI catégoriquement (Commerce master) ; "A-t-il des attributs spécifiques Payment ?" → NON (tous les attributs Stripe Product sont catalog). Donc cross-cutting strict → master ailleurs (Commerce) + tracking minimal côté Payment. C'est ce slim down qui matérialise le test.

### 3.18. PaymentCoupon (PRODUCER)

Discount template réutilisable.

| Champ | Type | Stripe `coupon` | Recurly `coupon_history` |
|---|---|---|---|
| id | str PK | id | id |
| name | str? | name | name |
| code | str? | (via promotion_code → cf. § 3.20) | code |
| amount_off | float? | amount_off | (via temporal_amount + free_trial_amount) |
| percent_off | float? | percent_off | (via temporal_amount when temporal_unit=percent) |
| currency | str? | currency | (n/a) |
| duration | enum | duration (forever / once / repeating) | duration |
| duration_in_months | int? | duration_in_months | (via temporal_unit + temporal_amount) |
| max_redemptions | int? | max_redemptions | max_redemptions |
| max_redemptions_per_account | int? | (n/a) | max_redemptions_per_account |
| times_redeemed | int? | times_redeemed | (via redemption_history aggregation) |
| redeem_by | datetime? | redeem_by | redeem_by |
| expired_at | datetime? | (via redeem_by passed) | expired_at |
| valid | bool? | valid | (via state=redeemable) |
| applies_to_all_plans | bool? | (via product association) | applies_to_all_plans |
| applies_to_non_plan_charges | bool? | (n/a) | applies_to_non_plan_charges |
| coupon_type | enum? | (n/a) | coupon_type (single_code / bulk / unique_code) |
| free_trial_amount | float? | (n/a) | free_trial_amount |
| free_trial_unit | enum? | (n/a) | free_trial_unit |
| invoice_description | str? | (n/a) | invoice_description |
| hosted_page_description | str? | (n/a) | hosted_page_description |
| redemption_resource | enum? | (via duration) | redemption_resource (account / subscription) |
| state | enum? | valid | state |
| livemode | bool? | livemode | (n/a) |
| metadata | json? | metadata | (n/a) |
| is_deleted | bool? | is_deleted | deleted_at |
| created | datetime | created | created_at |
| updated_at | datetime? | (n/a) | updated_at |
| raw | json | passthrough | passthrough |

PRODUCER cross-ref : **2/4** (Stripe + Recurly explicit ; Braintree via subscription_discount, Square absent).

### 3.19. PaymentDiscount (PRODUCER)

Application d'un coupon à un customer ou subscription. Lien d'instance, pas template.

| Champ | Type | Stripe `discount` + `customer_discount` + `subscription_discount` + `invoice_discount` | Braintree `subscription_discount` + `transaction_discount` | Recurly `coupon_redemption_history` |
|---|---|---|---|---|
| id | str PK | id | (composite via subscription_id + name + index) | id |
| coupon_id | str FK | coupon_id | (via name lookup) | coupon_id |
| customer_id | str FK? | customer_id | (via subscription.customer) | account_id |
| subscription_id | str FK? | (via subscription_discount join) | subscription_id | subscription_id |
| invoice_id | str FK? | (via invoice_discount join) | (n/a) | invoice_id (via invoice_coupon_redemption_history) |
| invoice_item_id | str FK? | invoice_item_id | (n/a) | (n/a) |
| promotion_code_id | str FK? | promotion_code_id | (n/a) | (n/a) |
| start | datetime? | start | (n/a) | (via redemption_history) |
| end | datetime? | end | (n/a) | (via redemption_history) |
| amount_off | float? | (via coupon snapshot) | amount | (via coupon snapshot) |
| number_of_billing_cycles | int? | (n/a) | number_of_billing_cycles | (via plan history) |
| state | enum? | (active when start≤now<end) | (via subscription state) | state |
| created | datetime | (via start) | created_at | created_at |
| raw | json | passthrough | passthrough | passthrough |

PRODUCER cross-ref : **3/4**.

### 3.20. PaymentPromotionCode (PRODUCER)

Public-facing code (e.g. "BLACKFRIDAY20") tied to a coupon. Distinct du coupon (coupon = template, promotion_code = code utilisateur visible).

| Champ | Type | Stripe `promotion_code` | Recurly (via coupon `unique_code_template` + `bulk_unique_code`) |
|---|---|---|---|
| id | str PK | id | (via bulk_unique_code.id) |
| coupon_id | str FK | coupon_id | (parent) |
| code | str | code | (per generated code) |
| customer_id | str FK? | customer_id (restrict to customer) | (n/a) |
| active | bool? | active | (via state) |
| max_redemptions | int? | max_redemptions | max_redemptions |
| times_redeemed | int? | times_redeemed | unique_coupon_codes_count |
| expires_at | datetime? | expires_at | (via coupon redeem_by) |
| first_time_transaction | bool? | first_time_transaction | (n/a) |
| minimum_amount | float? | minimum_amount | (n/a) |
| minimum_amount_currency | str? | minimum_amount_currency | (n/a) |
| livemode | bool? | livemode | (n/a) |
| metadata | json? | metadata | (n/a) |
| created | datetime | created | created_at |
| raw | json | passthrough | passthrough |

PRODUCER cross-ref : **2/4** (Stripe explicit, Recurly via bulk).

### 3.21. PaymentCreditNote (PRODUCER)

Reverse / partiel crédit d'une invoice. Stripe-specific (overlap avec Accounting CreditNote).

| Champ | Type | Stripe `credit_note` + `credit_note_line_item` |
|---|---|---|
| id | str PK | id |
| customer_id | str FK | customer_id |
| invoice_id | str FK | invoice_id |
| refund_id | str FK? | refund_id |
| customer_balance_transaction_id | str FK? | customer_balance_transaction_id |
| number | str? | number |
| amount | float | amount |
| amount_shipping | float? | amount_shipping |
| subtotal | float? | subtotal |
| subtotal_excluding_tax | float? | subtotal_excluding_tax |
| total | float? | total |
| total_excluding_tax | float? | total_excluding_tax |
| currency | str | currency |
| status | enum? | status (issued / void) |
| type | enum? | type (pre_payment / post_payment) |
| reason | enum? | reason (duplicate / fraudulent / order_change / product_unsatisfactory) |
| memo | str? | memo |
| pdf | str? | pdf |
| out_of_band_amount | float? | out_of_band_amount |
| voided_at | datetime? | voided_at |
| effective_at | datetime? | effective_at |
| line_items | PaymentLineitem[] | (via credit_note_line_item table — type=invoice_line_item / custom_line_item) |
| livemode | bool? | livemode |
| metadata | json? | metadata |
| created | datetime | created |
| raw | json | passthrough |

PRODUCER cross-ref : **1/4** (Stripe-specific). Cross-BC : voir § 7 — ce concept overlap fortement avec Accounting (`d_accounting.md` § AccountingCreditmemo).

### 3.22. Tables techniques (s_ prefix — hors entité domaine)

Mécaniques internes nécessaires à l'engine TPB pour absorber les flows PSP. Pas exposées en CRUD CONSUMER.

| Table `s_*` | Rôle | Référence vendor |
|---|---|---|
| `s_psp_webhook_event` | Log brut de chaque webhook PSP reçu (Stripe events, Square events, Adyen notifications). Une entrée par event_id PSP, status `received / verified / processed / failed`, lien vers l'entité PRODUCER impactée. | Stripe `events` API, Square `webhook_subscription_events`, Adyen `notification_request_items`, Braintree `webhook_notifications`. |
| `s_psp_idempotency_key` | Mirror des idempotency keys envoyés au PSP pour éviter double-charge. Permet de répondre identiquement aux retry clients. | Stripe `Idempotency-Key` header, Adyen `referenceId`, Square `idempotency_key`. |
| `s_psp_sync_cursor` | Curseur ETL pour backfill historique (pagination Stripe events / Adyen reports). 1 row par (provider, entity_kind, connected_account_id). | Stripe events pagination, Adyen reports daily files. |
| `s_psp_connected_account` | Stripe Connect / Adyen MarketPay merchant identity (sous-organisation TPB qui encaisse). | Stripe `account` + `person`, Adyen `accountconfig_report`. |
| `s_psp_health_probe` | Heartbeat last successful sync / webhook delivery par provider. Source de l'observability "Stripe is up". | (engine-internal). |

---

## 4. ENGINE ERD (HORS scope skill — collaboration utilisateur, mapping bidirectionnel obligatoire)

> **Cette section décrit la couche TPB-specific en surcouche de CONSUMER + PRODUCER. Elle n'est PAS dérivée par le skill RDD (vision macro horizontale) — elle est documentée ici uniquement pour préserver le mapping bidirectionnel et signaler les attentes pour une initiative ENGINE dédiée.**

### 4.1. Concepts ENGINE prévus

| Entité ENGINE | Mapping CONSUMER + PRODUCER | Pourquoi engine et pas vendor |
|---|---|---|
| `PaymentRouteDecision` | nouvelle ; observable sur PaymentIntent (dimension non-vendor) | Multi-PSP routing : Stripe primary pour cards EU, Adyen pour cards US, GoCardless pour SEPA récurrent. Décision prise avant création PaymentIntent, persistée pour audit. |
| `PaymentDunningCampaign` | observe `PaymentSubscription.status=past_due` + `PaymentIntent.status=failed` (PRODUCER) | Smart retry + customer outreach (HITL `tpb-payment-hunting` consumer ?). N'existe pas chez les vendors uniformément (Stripe Smart Retries propriétaire). |
| `PaymentReconciliationRun` | matches `PaymentBalanceEntry` (PRODUCER) ⇆ `accounting.AccountingJournalEntry` (cross-BC) | Pas un concept vendor — c'est la responsabilité du SaaS d'aligner sa comptabilité. |
| `PaymentRiskScore` | aggregate `PaymentRiskAssessment` (PRODUCER VO) cross-vendor + signaux internes (CRM blacklist, geo-velocity TPB) | Aggrégation cross-PSP + internal — pas un concept vendor uniforme. |
| `PaymentMandateConsent` | enrich `PaymentMethod` (PRODUCER) for SEPA / ACH | Trace la consent UX (IP, timestamp, locale, language texte) — exigence légale UE/UK qui déborde le PSP minimal. |
| `PaymentRefundEligibilityPolicy` | applies on `PaymentIntent.amount_received` minus prior refunds | Règle métier TPB (e.g. "refund full sous 14j, 50% sous 30j, 0% au-delà"). Pas vendor. |
| `PaymentCheckoutFlowTemplate` | composes `PaymentCheckoutSession` (PRODUCER) per use-case | TPB-specific UX flow (e.g. trial signup vs upgrade vs add-on purchase). |
| `PaymentInvoiceConsolidation` | aggregates `PaymentSubscription` invoices into a single accounting.AccountingInvoice cross-month | TPB-specific consolidation rule (1 invoice/month/customer pour réduire la friction comptable client). |

**Règle d'or** : aucune entité ENGINE ne fuite dans la layer CONSUMER. Si un consumer a besoin de la donnée, c'est un read-side projection séparé (e.g. `GET /payment/customers/{id}/risk-summary` retourne le score agrégé sans exposer la table `payment_risk_score`).

### 4.2. Mécaniques d'orchestration ENGINE

- **Webhook fanout** : `s_psp_webhook_event` → routeur ENGINE → use cases pipeline DDD (`recordPaymentSucceeded`, `recordRefundCompleted`, `recordDisputeOpened`, ...).
- **Cross-PSP idempotency** : ENGINE détecte les doubles-charges accidentelles entre PSP fallback (Stripe accept + Adyen accept du même cart) via `s_psp_idempotency_key` croisé.
- **Reconciliation feed** : ENGINE produit un event `payment.balance_entry_settled` consommé par `tpb-accounting` pour générer la JournalEntry correspondante (outbox pattern, pas de FK cross-BC sync).

---

## 5. Diagramme — entités PRODUCER core

```
                           [PaymentCustomer]
                                  │
                                  │ 1..N
                                  ▼
                          [PaymentMethod]──────[PaymentMandate VO]
                                  │
                  ┌───────────────┼─────────────────┐
                  │               │                 │
                  ▼               ▼                 ▼
        [PaymentSetupIntent] [PaymentIntent]──[PaymentRiskAssessment VO]
                                  │              [PaymentBillingDetails VO]
                                  │ 1..N
                                  ▼
                          [PaymentBalanceEntry]──── (engine FK) ────► accounting.AccountingJournalEntry
                                  │ 1..N
                                  ▼
                              [PaymentRefund]
                                  │
                                  ▼
                              [PaymentDispute]──[PaymentDisputeEvidence VO]

        [PaymentCheckoutSession]──┐
        [PaymentLink]─────────────┼──► [PaymentIntent]
                                  │
                                  └──► [PaymentSetupIntent]

        [PaymentSubscription]
              │ 1..N
              ▼
        [PaymentSubscriptionItem]──► [PaymentPrice (thin mirror)]──► commerce.CommercePrice (master)
                                       │                              │
                                       └──FK──► [PaymentProduct (thin mirror)]──► commerce.CommerceItem (master)
              │
              ▼
        [PaymentSubscriptionSchedule]
              │ 1..N
              ▼
        (phases — Stripe-only)

        [PaymentCoupon]──► [PaymentDiscount]──► (Customer / Subscription / Invoice)
              │
              └──► [PaymentPromotionCode]

        [PaymentPayout]──► (PaymentBalanceEntry)
        [PaymentTransfer]──► [PaymentApplicationFee VO]
        [PaymentCreditNote]──► (Invoice — cross-BC accounting)

        [s_psp_webhook_event] ─── ingest ─── (all entities)
        [s_psp_idempotency_key] ─── guard ─── PaymentIntent
        [s_psp_sync_cursor] ─── ETL ─── all entities
        [s_psp_connected_account] ─── parent ─── PaymentIntent / Customer / Payout / Transfer
```

---

## 6. CRUD matrix par entité (PRODUCER)

| Entité | create | get | list | update | patch | remove | Notes |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| PaymentCustomer | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (soft) | sync from PSP via webhook |
| PaymentMethod | ✅ (via SetupIntent) | ✅ | ✅ | ❌ | ✅ (default toggle) | ✅ (detach) | tokenization read-mostly |
| PaymentSetupIntent | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ (cancel via patch) | |
| PaymentIntent | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ (cancel via patch) | |
| PaymentCheckoutSession | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ (expire) | |
| PaymentLink | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (deactivate) | |
| PaymentRefund | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | immutable post-create |
| PaymentDispute | ❌ (PSP-side) | ✅ | ✅ | ✅ (submit evidence) | ❌ | ❌ | dispute opens/closes via webhook |
| PaymentPayout | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ (cancel pending) | |
| PaymentTransfer | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ (reverse) | |
| PaymentBalanceEntry | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | append-only ledger |
| PaymentSubscription | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (cancel) | |
| PaymentSubscriptionItem | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| PaymentSubscriptionSchedule | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (release) | |
| PaymentPlan | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | legacy — prefer Price |
| PaymentPrice | (engine — pas API direct) | ✅ | ✅ | (engine sync) | (engine sync) | (engine sync) | thin mirror — created/updated par engine sync depuis master Commerce, pas par CRUD direct |
| PaymentProduct | (engine — pas API direct) | ✅ | ✅ | (engine sync) | (engine sync) | (engine sync) | thin mirror — idem |
| PaymentCoupon | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| PaymentDiscount | ✅ (auto via coupon apply) | ✅ | ✅ | ❌ | ❌ | ✅ (delete) | |
| PaymentPromotionCode | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (deactivate) | |
| PaymentCreditNote | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (void) | overlap with Accounting CreditMemo |

CRUD CONSUMER (5 entités) : voir § 2.7.

---

## 7. Frontières & cross-references

### 7.1. Cross-cutting (FK ref uniquement, pas d'entité Payment)

| Entité externe | Domaine owner | Référence dans Payment BC |
|---|---|---|
| `User` / `Actor` | IAM (`tpb-bastion`) | `actor.id`, `actor.bastionUserId` (authz dans pipelines) |
| `Organization` | IAM (`tpb-bastion`) | `organization_id` sur tous les aggregates (multi-tenant) |
| `CrmContact` | CRM (`d_crm.md`) | `PaymentCustomer.crm_contact_id` (NULLABLE — peut exister sans CRM counterpart) |
| `AccountingInvoice` | Accounting (`d_accounting.md`) | `PaymentPayment.invoice_id`, `PaymentSubscription.invoice_id`, `PaymentCreditNote.invoice_id`, `PaymentIntent.invoice_id`, `PaymentLineitem` via accountingrate |
| `AccountingBill` | Accounting | `PaymentPayment.bill_id` (cas AP — vendor payment) |
| `AccountingAccount` | Accounting | `PaymentPayment.account_id`, `PaymentLineitem.account_id` |
| `PaymentTaxRate` | Payment (intra-BC, owner depuis § 12.2bis 2026-05-07) | `PaymentLineitem.taxrate_id`, `PaymentSubscriptionItem.tax_rates[]` — référence intra-domaine, pas cross-BC. Accounting consume via FK `AccountingJournalEntry.payment_tax_rate_id` séparée pour ses écritures journal. |
| `AccountingJournalEntry` | Accounting | `PaymentBalanceEntry.accounting_journal_entry_id` (engine fill via reconciliation) |
| `CommerceItem` | Commerce (`d_commerce.md` § 2.1) | `payment.PaymentProduct.commerce_item_id` **NOT NULL** (mirror sans master = illégal — fail loud DRIFT_DETECTED). Cf. § 3.17 thin mirror. |
| `CommercePrice` | Commerce (`d_commerce.md` § 3.23) | `payment.PaymentPrice.commerce_price_id` **NOT NULL**. Cf. § 3.16 thin mirror. |

### 7.2. Projections bidirectionnelles (audit § 12.2 🔵 — récap canonique)

Tableau récapitulatif des projections RDD légitimes (attributs disjoints par BC, identifiant commun pour corréler). Chaque ligne est validée par les 2 tests skill : "attributs spécifiques à ce domaine ?" → OUI ; "FK cross-BC = read-path hot ?" → OUI.

| # | Réalité physique | Projection Payment | Projection partenaire BC | Identifiant commun (pour reconcile) | FK Payment → autre | FK autre → Payment |
|---|---|---|---|---|---|---|
| 1 | Buyer / Payer | `PaymentCustomer` (default_payment_method, balance, currency_default, delinquent, invoice_settings, tax_exempt) — § 3.1 slim | `crm.CrmContact` (email, name, phone, address, lifecycle_stage, owner, lead_source, segment) | `email` (canonical) + `external_id` (Stripe id) | `payment.PaymentCustomer.crm_contact_id` | `crm.CrmContact.payment_customer_ids[]` (1 contact ↔ N PSPs) |
| 2 | Buyer / Payer (legal entity) | `PaymentCustomer.tax_exempt` (PSP flag) + `PaymentTaxId[]` (multi-country tax_ids per Stripe Tax — **owner Payment**, schéma riche : country, tax_id_type, value, verification.status, verification.verified_address/name) | `accounting.AccountingContact` (legal entity profile, billing_address_legal, jurisdiction primary — **consumer** des PaymentTaxId pour identifier l'entité légale dans ses journaux) | `email` + `(country, tax_id_type, value)` tuple | (n/a — PaymentTaxId n'est plus une projection vers Accounting depuis l'undo 2026-05-07 § 12.2bis) | `accounting.AccountingContact.primary_payment_tax_id_id` FK (consumer-side, désigne le tax_id principal pour les écritures journal) |
| 3 | ⚠ **Reclassé § 12.7 + slim down 2026-05-07** : Catalogable item — Stripe est **THIN MIRROR**. `PaymentProduct` n'a aucun attribut catalog (les 18 props Stripe Product sont toutes côté master Commerce, cf. `d_commerce.md` § 2.1). Schéma Payment slim : ~11 fields tracking only. | Voir § 12.7 doctrine + § 3.17 schéma : `commerce.CommerceItem` est master canonical, `payment.PaymentProduct` est thin mirror Stripe-managed (FK NOT NULL + sync metadata). | `external_id` (Stripe id) | `payment.PaymentProduct.commerce_item_id` **NOT NULL** (mirror sans master = illégal — fail loud DRIFT_DETECTED) | `commerce.CommerceItem.payment_product_ids[]` JSON (1 master ↔ N PSPs si on étend) |
| 4 | Document de facturation | `PaymentInvoice` (hosted_invoice_url, invoice_pdf, confirmation_secret, automatic_tax, payment_settings, attempt_count, auto_advance, billing_reason, collection_method, from_invoice, latest_revision, rendering, status_transitions, webhooks_delivered_at — 77 props Stripe) — § 10.4.4 | `accounting.AccountingInvoice` (journal_entry_id, gl_account_codes, period_id, reconciliation_status, audit_trail) — `d_accounting.md` § AccountingInvoice | `external_id` (Stripe id) + `customer_id` + `currency` + `amount_due` + `due_date` | `payment.PaymentInvoice.accounting_invoice_id` (engine reconciler fill) | `accounting.AccountingInvoice.payment_invoice_id` |
| 5 | Crédit / annulation | `PaymentCreditNote` (refund_id, customer_balance_transaction_id, hosted UI url, status_transitions, voided_at, effective_at, pdf, out_of_band_amount — 34 props Stripe) — § 3.21 | `accounting.AccountingCreditmemo` (journal reverse entry, period lock, reconciliation status) | `external_id` + `customer_id` + `invoice_id` + `total` | `payment.PaymentCreditNote.accounting_creditmemo_id` (engine reconciler) | `accounting.AccountingCreditmemo.payment_credit_note_id` |
| ~~6 (annulé)~~ | ~~Tax rate mirror~~ | **§ 12.2bis 2026-05-07 — annulation de la projection** : `payment.PaymentTaxRate` est **owner Payment** (pas mirror Accounting). Schéma riche conservé en Payment. Accounting consume via FK `accounting.AccountingJournalEntry.payment_tax_rate_id` quand il ventile une écriture. Pas une projection, pas un mirror — c'est une simple FK consumer-side. | n/a | n/a | `accounting.AccountingJournalEntry.payment_tax_rate_id` FK (consumer-side) |

**Règle de reconcile** : à intervalle régulier (cron weekly), un script `reconcile_projections.py` (cf. § 12.5 action 3) vérifie pour chaque projection :
1. Que les FK bidirectionnelles sont cohérentes (pas d'orphelin Payment sans counterpart Accounting/CRM/Commerce).
2. Que les champs partagés (identifiants communs : email, external_id, tax_id tuple, internal_name) ne divergent pas silencieusement (drift detection).
3. Qu'aucun shadow-write n'a contourné les outbox events (ex. CrmContact.email muté côté CRM mais PaymentCustomer encore lié à un email obsolète chez Stripe — soit re-sync vendor, soit PR de fix).

Skeleton du script : `Apps/the-play-button/tpb-agentic-framework/scripts/development/application/payment/reconcile_projections.py` (créé en § 12.5 action 3 — stub initial, impl complète quand BC `tpb-payment` existe).

### 7.3. Outbox events (cross-BC sans FK)

Payment BC fire les events suivants pour les autres BCs :

| Event | Producer | Subscribers attendus |
|---|---|---|
| `payment.payment_intent_succeeded` | Payment | Accounting (mark invoice paid), CRM (deal won), Telemetry, Marketing (post-purchase upsell) |
| `payment.payment_intent_failed` | Payment | Dunning ENGINE, CRM (deal at_risk), Telemetry |
| `payment.refund_completed` | Payment | Accounting (reverse journal), CRM, Telemetry |
| `payment.dispute_opened` | Payment | Ticketing (auto-create case), HITL (push for evidence collection), Telemetry |
| `payment.dispute_won` / `dispute_lost` | Payment | Accounting (adjust journal), Telemetry |
| `payment.payout_paid` | Payment | Accounting (bank transfer journal), Telemetry |
| `payment.subscription_created` / `canceled` / `paused` | Payment | CRM (lifecycle update), Accounting (recurring_invoice mirror), Telemetry |
| `payment.subscription_invoice_payment_failed` | Payment | Dunning ENGINE, CRM (deal at_risk) |
| `payment.balance_entry_recorded` | Payment | Accounting reconciler ENGINE (cf. § 4) |

**Anti-pattern** : `Payment` ne fait JAMAIS de FK cross-BC vers une entité non-payment qu'il **modifie** (cf. CLAUDE.md "FK cross-BC vs outbox event"). Lecture cross-BC via FK = OK quand hot-path render. Modification cross-BC = outbox.

---

## 8. Delta — Actions de migration (toutes restantes — BC NEW from scratch)

Aucun code existant dans TPB pour ce BC (`tpb-payment-hunting` est un consumer downstream non-PSP). Toutes les migrations sont à créer.

| # | Action | Fichiers | Effort |
|---|--------|----------|--------|
| 1 | Création repo `tpb-payment` (backend Worker CF, frontend optionnel admin UI) | 1 repo bootstrap | Moyen |
| 2 | Schema D1 — 17 tables PRODUCER + 5 tables s_* + indices | ~22 SQL migrations | Moyen |
| 3 | Pipelines DDD 9-step pour CRUD entités (21 entités, ~6 use cases moyen / entité = ~125 use cases × 9 fichiers) | ~1100 fichiers | Lourd |
| 4 | Adapter `D1PaymentPersistenceAdapter` per entity | ~21 files | Moyen |
| 5 | Adapter `StripeProducerAdapter` (webhook ingestion + REST sync) | ~30 files | Lourd |
| 6 | Adapter `SquareProducerAdapter` | ~25 files | Lourd |
| 7 | Adapter `BraintreeProducerAdapter` | ~20 files | Moyen |
| 8 | Adapter `RecurlyProducerAdapter` (subscription billing focus) | ~20 files | Moyen |
| 9 | Adapter `AdyenReportingAdapter` (CSV reports parsing — distinct des autres) | ~15 files | Moyen |
| 10 | Webhook gateway (`s_psp_webhook_event` ingest + signature verify per provider) | ~10 files | Moyen |
| 11 | ENGINE skeleton — `PaymentRouteDecision`, idempotency cross-PSP, reconciliation outbox | ~25 files | Lourd (HORS scope ce skill — initiative dédiée) |
| 12 | Skill `engineering/development/payment/` (runbook : intégrer un nouveau PSP, ajouter une devise, créer un coupon, gérer un dispute) | 1 SKILL.md | Faible |
| 13 | Migration ALTER `tpb-accounting/backend/schema.sql` pour ajouter `accounting_journal_entry.payment_balance_entry_id` FK NULLABLE (engine reconciler fill) | 1 SQL | Faible (orchestré ailleurs) |
| 14 | Migration ALTER `tpb-crm/backend/schema.sql` pour ajouter `crm_contact.payment_customer_id` FK NULLABLE (denormalization read-side, optionnel) | 1 SQL | Faible |
| 15 | Migration ALTER `tpb-commerce/backend/schema.sql` pour ajouter `commerce_product.payment_product_ids` JSON / sub-table (1 product ↔ N PSP products) | 1 SQL | Faible |
| 16 | Tests d'intégration cross-PSP (sandbox keys de chaque vendor) | ~20 fichiers | Moyen |

**Total** : ~1300 fichiers initial scope. Découpage en N plans par sous-domaine attendu (PaymentMethod + Customer = plan A ; PaymentIntent + Refund + Dispute = plan B ; PaymentSubscription + Plan + Price + Coupon = plan C ; PaymentPayout + Transfer + BalanceEntry = plan D ; ENGINE = initiative dédiée séparée).

---

## 9. Footer

**Sources brutes** : ERDs Fivetran sauvegardés dans `tpb-agentic-framework/rdd/erds/payment/{stripe,square,braintree,recurly,adyen}.json` ; SDK unified.to lu depuis `Apps/external/unified/unified-python-sdk/src/unified_python_sdk/{payment.py, models/shared/payment*.py, models/shared/paymentlineitem.py}`.

**Décisions tranchées dans cet RDD (sans question ouverte)** :
1. **File name** = `d_payment.md` (singulier, conforme au prefix unified.to `payment`).
2. **Hosting** = nouveau repo `tpb-payment` (pas dans tpb-storage / tpb-bastion / autre — scope trop gros, ENGINE complexe, multi-PSP routing demande sa propre Worker).
3. **PaymentPayment.type=INVOICE|BILL** garde la sémantique unified.to ("paiement comptable") avec FK cross-BC vers Accounting. Le PSP processing core est dans PaymentIntent (PRODUCER). Pas de fusion big-bang avec AccountingTransaction.
4. **PaymentCustomer ≠ CrmContact** — projection PSP-spécifique justifiée (champs disjoints). FK `crm_contact_id` NULLABLE.
5. **PaymentProduct = thin mirror Stripe-managed du master `commerce.CommerceItem`** (refonte 2026-05-07 cf. § 3.17 + § 12.7). Aucun attribut catalog côté Payment — uniquement FK NOT NULL `commerce_item_id` + sync metadata (external_id, livemode, sync_status, last_synced_at, raw). Idem pour `PaymentPrice` ↔ `commerce.CommercePrice`. Mirror sans master = illégal (fail loud DRIFT_DETECTED).
6. **PaymentCreditNote** garde sa projection Payment (Stripe-side), reconciliation ENGINE vers `AccountingCreditmemo`.
7. **Adyen** = reporting-only (pas de transactional state Fivetran). On absorbe via `AdyenReportingAdapter` qui parse les CSV reports et alimente `PaymentBalanceEntry` + `PaymentDispute` + `PaymentPayout` + `PaymentRiskAssessment`.
8. **ENGINE** = HORS scope ce skill (cf. § 4) — documenté pour mapping bidirectionnel mais pas modélisé en détail. Initiative dédiée à lancer.
9. **Service bindings INTERDITS** (cf. CLAUDE.md) — tout cross-BC = HTTP authentifié + outbox events (jamais `env.X.fetch()`).

**Vérifications "Test frontière" appliquées** :
- "PaymentMethod existerait-il sans Payment domain ?" → NON (token PSP-spécifique, lifecycle PSP-bound) → Payment-owned ✅
- "PaymentSubscription existerait-il sans Payment ?" → NON (la mécanique de récurrence est PSP-bound même si les "abonnements" en tant que concept commercial vivent partout) → Payment-owned ✅ (avec FK invoice_id cross-BC)
- "PaymentInvoice existerait-il sans Payment ?" → OUI (les invoices accounting existent indépendamment du PSP — chèque, virement, cash) → Accounting-owned, Payment ref via FK ✅
- "PaymentProduct existerait-il sans Payment ?" → OUI catégoriquement (master `commerce.CommerceItem`). "A-t-il des attributs spécifiques Payment ?" → NON (tous les 18 props Stripe Product sont catalog-side). Donc **mirror thin** côté Payment, pas projection (cf. § 3.17 + § 12.7). Idem `PaymentPrice` ↔ `commerce.CommercePrice`.
- "PaymentDispute existerait-il sans Payment ?" → NON (concept PSP par essence : chargeback réseau Visa/MC) → Payment-owned ✅

**Note : aucune entité Stripe-Issuing (cardholder, issuing_card, issuing_dispute, issuing_transaction, authorization)** dans ce RDD. Le card issuing est un sous-produit Stripe (TPB devient émetteur de carte) — domaine distinct si jamais TPB s'y aventure. Pour l'instant, hors scope. Idem **Cash Balance** Stripe (cash_balance, cash_balance_transaction, customer_balance_transaction) — captures une feature Stripe spécifique (pré-paiement crédité au customer balance) qui peut être inlined sur PaymentCustomer.balance + traité via PaymentBalanceEntry kind=CONTRIBUTION sans entité dédiée. Si feature critique TPB plus tard, extraire en `PaymentCustomerBalance` entité.

**Note : aucune entité Quote** (Stripe `quote`, `quote_line_item`, `quote_computed_upfront_line_item`) — overlap fort avec CRM Deal / Accounting Quote, à classer dans CRM ou Sales BC plutôt que Payment.

**Note : Tax catalog owner Payment (§ 12.2bis 2026-05-07)** — `PaymentTaxRate` (18 props), `PaymentTaxId` (11 props, multi-IDs cross-country), `PaymentTaxCode` (4 props Stripe Tax catalog) sont **owner Payment**, schéma riche. Stripe les expose nativement comme entités catalogables au moment de la transaction. `accounting.AccountingJournalEntry.payment_tax_rate_id` est la FK consumer-side pour les écritures journal. Si TPB ouvre un Tax BC dédié (Stripe Tax engine / TaxJar / Avalara) plus tard pour le calcul/registration tax, créer `d_tax.md` qui consume `payment.PaymentTaxRate` via FK — pas de duplication.

---

## 10. Stripe coverage profonde — provider leader sans hégémonie (re-framing 2026-05-08)

> ⚠ **Re-framing 2026-05-08** : titre originel « Stripe deep-dive — re-pondération canonical (Stripe = GOAT du secteur) » + coefficient ×3 = **dérive de cadrage** corrigée. Le RDD livre un ERD apibroker multi-provider, pas un ERD Stripe-shaped. User feedback : *« j'aurais peut-être pas dû te dire stripe is the GOAT. tu t'es éloigné du but → faire un ERD qui s'intègre à l'écosystème »*.
>
> **Re-cadrage** : Stripe = provider leader avec couverture profonde, parmi N providers (Adyen, Braintree, Recurly, Square, GoCardless, Mollie, Checkout.com, PayPal, Worldline, Razorpay). Pas de coefficient ×3. Pas d'entité « canonique Stripe » qui force les autres à s'aligner. La doctrine universaliste § 12.7 (Commerce master) tient ; au-delà, chaque provider est un point de vue valide. **Les VOs polymorphes profonds (Card/Wallet/Networks/BankAccount/Locale EU/Bnpl/NextAction/PaymentMethodDetails/DisputeEvidence/MandateGoCardless/FeeBreakdown) vivent en § 13 PRODUCER cross-vendor — broker enrichi**, pas Stripe-only.
>
> **Ce que § 10 livre** : (a) inventaire Stripe utile pour cibler les fields à absorber en PRODUCER, (b) sub-products explicit out-of-scope (futurs `d_*.md` séparés), (c) catalogue webhook events Stripe pour mapping ingest. Le contenu d'origine reste préservé pour la trace.

> **Pourquoi cette section** (contexte préservé) : Stripe expose l'API publique la plus profonde du marché PSP au moment de la rédaction. Les autres rattrapent avec retard sur certains concepts modernes (PaymentRecord 2025, ConfirmationToken, PaymentMethodConfiguration 2023+, billing.* metering 2024+). Cela ne signifie pas que les autres providers sont « inférieurs » — ils ont leurs propres distinctions (GoCardless mandate-flow profond, Mollie locales EU rich, Adyen 3DS reporting riche).
>
> **Règle re-cadrée 2026-05-08** : si Stripe expose une entité dans son OpenAPI public ET qu'un broker apibroker enrichi DEVRAIT l'exposer pour permettre intégration profonde cross-vendor (test § 1 « Définition rigoureuse 3 ERDs »), alors elle est PRODUCER dans `tpb-payment`. Si elle est purement état interne PSP-flavored (orchestration custom Stripe), elle reste hors scope (ENGINE custom TPB éventuel, hors skill).

### 10.1. Source canonical

| Item | Détail |
|---|---|
| Repo | `Apps/external/rdd-market-research/stripe-openapi/` (clone shallow github.com/stripe/openapi) |
| Spec principale | `openapi/spec3.json` (7.4 MB, 1385 schemas, 414 paths) |
| Variantes | `spec3.sdk.json` (SDK-friendly), `spec3.beta.json` (preview features), `spec3.private_preview.json` (private preview) |
| Version API | `2026-04-22.dahlia` (cf. `info.version` du spec) |
| Mise à jour | manuel : `git -C Apps/external/rdd-market-research/stripe-openapi pull` (Stripe pousse les updates fréquemment) |

### 10.2. Top-level resources Stripe (CRUD endpoints) — 79 ressources canoniques

Resources sous `/v1/{resource}` du spec3.json :

```
account, account_links, account_sessions, accounts, apple_pay, application_fees, apps,
balance, balance_settings, balance_transactions, billing, billing_portal, charges,
checkout, climate, confirmation_tokens, country_specs, coupons, credit_notes,
customer_sessions, customers, disputes, entitlements, ephemeral_keys, events,
exchange_rates, external_accounts, file_links, files, financial_connections, forwarding,
identity, invoice_payments, invoice_rendering_templates, invoiceitems, invoices, issuing,
link_account_sessions, linked_accounts, mandates, payment_attempt_records, payment_intents,
payment_links, payment_method_configurations, payment_method_domains, payment_methods,
payment_records, payouts, plans, prices, products, promotion_codes, quotes, radar,
refunds, reporting, reviews, setup_attempts, setup_intents, shipping_rates, sigma,
sources, subscription_items, subscription_schedules, subscriptions, tax, tax_codes,
tax_ids, tax_rates, terminal, test_helpers, tokens, topups, transfers, treasury,
webhook_endpoints
```

### 10.3. Entités Stripe-only à PROMOUVOIR dans le PRODUCER core (§ 3)

Ces entités étaient marquées "Stripe-specific 1/4" ou absentes en § 3. **Re-pondérées canonical** :

| Entité Stripe | Spec props | Statut RDD initial | Re-pondération | Pourquoi promouvoir |
|---|---|---|---|---|
| `payment_record` | 21 | absent | **NOUVELLE entité PRODUCER `PaymentRecord`** | Modern orchestration record (2025) — capture les attempts d'un payment cross-PSP / off-Stripe (manuel, ACH bridge, etc.). Source-of-truth attempt-level. Pas d'équivalent ailleurs. |
| `payment_attempt_record` | 21 | absent | **NOUVELLE entité PRODUCER `PaymentAttemptRecord`** | Granular attempt log (1 record = N attempts). Modèle Stripe pour piloter retry intelligently. |
| `mandate` | 11 | VO inline § 3.2 | **PROMU entité PRODUCER `PaymentMandate`** | Stripe le sépare en standalone resource avec son propre lifecycle (active / inactive / pending / unverified). SEPA / ACH continuous authorization. Son propre /v1/mandates GET. |
| `confirmation_token` | 14 | absent | **NOUVELLE entité PRODUCER `PaymentConfirmationToken`** | Single-use checkout token (modern Stripe replacing legacy `token`). Sécurise le flow PCI-compliant côté frontend. |
| `customer_balance_transaction` | 15 | inlined § 3.1 | **PROMU entité PRODUCER `PaymentCustomerBalanceTransaction`** | Cash balance ledger (per-customer). Append-only entries (kind = `applied_to_invoice`, `unspent_received_credit`, `unapplied_from_invoice`, `adjustment`, `credit_note`, `invoice_overpaid`, etc.). |
| `tax_id` | 11 | inlined § 3.1 | **PROMU entité PRODUCER `PaymentTaxId`** | Stripe expose `/v1/tax_ids` standalone (1 customer ↔ N tax_ids cross-country). |
| `tax_rate` | 18 | VO § 7.1 | **PROMU entité PRODUCER `PaymentTaxRate`** (owner Payment) | ⚠ **Annulation de la reclasse "mirror Accounting"** (cf. § 12.2bis 2026-05-07). Stripe `/v1/tax_rates` est un catalog **utilisé au moment du calcul de la charge** (display_name, jurisdiction, percentage, inclusive, country, state, tax_type=vat/sales_tax/gst/...). Test skill : "TaxRate existerait-il sans Payment ?" → utilisé par Payment pour calculer le tax au charge ET par Accounting pour ventiler après. Mais c'est Payment qui le **consomme en runtime** au moment de la transaction → Payment owner légitime. Accounting est **consumer** via FK `accounting.AccountingJournalEntry.payment_tax_rate_id` lors de la ventilation. Le rate légal vient du législateur, pas d'un BC interne — il est juste cataloguer-side, et Payment est le point de consommation principal. Schéma riche conservé (pas thin mirror). |
| `tax_code` | 4 | absent | **NOUVELLE entité PRODUCER `PaymentTaxCode`** | Catalogue Stripe Tax (txcd_99999999 = "General — Services") pour automatic tax calculation. Read-only catalog. |
| `payment_method_configuration` | 64 | absent | **NOUVELLE entité PRODUCER `PaymentMethodConfiguration`** | Déclaration "quels methods sont enabled pour quel parent_account / quelle location". Modern Stripe declarative model (2023). 64 properties = 1 toggle par méthode (card, link, klarna, afterpay, sepa_debit, ideal, ...). |
| `payment_method_domain` | 12 | absent | **NOUVELLE entité PRODUCER `PaymentMethodDomain`** | Apple Pay / Google Pay / Web SDK domain registration (avec verification status par méthode). Compliance Apple Pay merchant verification. |
| `invoice_payment` | 12 | absent | **NOUVELLE entité PRODUCER `PaymentInvoicePayment`** | Join entity explicit Stripe `invoice ↔ payment_intent / charge / out_of_band` avec status (paid / canceled / pending). Modern (2024) — avant, le lien était inline sur invoice. |
| `invoice_rendering_template` | 8 | absent | **NOUVELLE entité PRODUCER `PaymentInvoiceRenderingTemplate`** ⏳ *waiting room* | PDF template per-account (logo, footer, terms). Cross-ref Accounting BC pour le branding. **Audit § 12.2 🔴** : reste en Payment tant qu'Accounting n'a pas de système de rendering PDF custom (pour invoices Accounting-managed non-Stripe). À déménager dans `accounting.AccountingInvoiceTemplate` quand Accounting évolue. |
| `shipping_rate` | 12 | absent | **NOUVELLE entité PRODUCER `PaymentShippingRate`** ⏳ *waiting room* | Tarification livraison utilisable dans CheckoutSession / PaymentLink. **Audit § 12.2 🔴** : reste en Payment tant qu'aucune Commerce/Fulfillment BC mature n'existe côté TPB. À déménager dans `commerce.CommerceShippingRate` ou `fulfillment.FulfillmentShippingRate` quand BC créé. |
| `file` + `file_link` | 11 + 9 | absent | **NOUVELLES entités système `s_psp_file` + `s_psp_file_link`** | Storage de PDFs (receipts, invoices, dispute evidence). Cross-ref Storage BC. Stripe Files = upload tier-PSP. |
| `event` | 11 | s_table § 3.22 | **PROMU `PaymentEvent` (canonical event log)** | Stripe `Event` est la primitive canonique du webhook (id, type, data.object, data.previous_attributes, livemode, pending_webhooks, request, account). Notre `s_psp_webhook_event` reste pour ingestion brute, mais on persiste aussi `PaymentEvent` typé pour query historique audit. |
| `webhook_endpoint` | 12 | absent | **NOUVELLE entité PRODUCER `PaymentWebhookEndpoint`** | Configuration TPB-side de "où Stripe doit POST les events". Endpoints, signing secrets, enabled_events, status, api_version. |
| `country_spec` | 8 | absent | **READ-ONLY catalog `PaymentCountrySpec`** | Métadonnée Stripe : per country, supported_payment_currencies, supported_payment_methods, supported_transfer_countries, default_currency, verification_fields (KYC). Catalog pour UI selector "où peut-on encaisser ?". |
| `exchange_rate` | 3 | absent | **READ-ONLY catalog `PaymentExchangeRate`** | FX rates per source currency → rates dict. |
| `balance` | 8 | absent | **VIEW `PaymentBalance`** | Snapshot du solde marchand (available, pending, instant_available, livemode, connect_reserved). Pas une entité CRUD — c'est une view "state-of-the-balance" dérivée des `balance_transaction`. |
| `balance_settings` | 2 | absent | **NOUVELLE entité PRODUCER `PaymentBalanceSettings`** | Config per-account (debit_negative_balances on/off, payouts.schedule). 2 props seulement mais sémantique critique. |
| `account_link` | 4 | absent | **NOUVELLE entité système `s_psp_account_link`** | Onboarding flow primitive (URL Stripe Connect onboarding pour collecter KYC du sous-marchand). Short-lived. |
| `account_session` | 6 | absent | **NOUVELLE entité système `s_psp_account_session`** | Embedded UI auth (Stripe Connect embedded components). Short-lived. |
| `customer_session` | 8 | absent | **NOUVELLE entité système `s_psp_customer_session`** | Auth session pour customer self-service (Pricing Table, Buy Button, Customer Portal embedded). Short-lived. |
| `ephemeral_key` | (n/a in spec3, mobile SDK) | absent | **NOUVELLE entité système `s_psp_ephemeral_key`** | Short-lived key pour iOS/Android mobile SDK. |
| `topup` | 16 | absent (was hors-scope § 9) | **NOUVELLE entité PRODUCER `PaymentTopup`** | Push fund de la platform vers son propre balance (Stripe Connect platforms). Inverse de payout. |
| `source` | 38 | absent (legacy) | **MARQUER deprecated** | Legacy payment source (remplacé par PaymentMethod). Garder support read-only pour migration historique uniquement. |
| `token` | 9 | absent (legacy) | **MARQUER deprecated** | Legacy single-use token (remplacé par ConfirmationToken). |

**Résumé delta scope** : RDD initial = 17 entités PRODUCER core. Avec re-pondération Stripe = **+15 entités PRODUCER promues + 5 entités système supplémentaires**. Total = **~32 entités PRODUCER + 10 tables s_***.

### 10.4. Sections § 3 amendées (champs Stripe-only à ajouter aux entités existantes)

Les entités déjà documentées en § 3 ont des **champs Stripe-only** sous-représentés dans le mapping cross-vendor (parce que les autres vendors n'ont rien d'équivalent). À intégrer comme `(Stripe-only)` dans le ERD final :

#### 10.4.1. PaymentSubscription (§ 3.12) — 47 props Stripe vs 28 Braintree

Champs Stripe-only à ajouter à PaymentSubscription :

| Champ Stripe | Description | Sous-doc / VO |
|---|---|---|
| `automatic_tax` | objet `{ enabled, disabled_reason, liability }` — Stripe Tax auto | VO `PaymentAutomaticTax` |
| `billing_cycle_anchor_config` | objet `{ day_of_month, hour, minute, second, month }` | VO `PaymentBillingCycleAnchor` |
| `billing_mode` | enum `flexible \| classic` (flexible = 2026 feature, supports finer proration) | scalar |
| `billing_thresholds` | objet `{ amount_gte, reset_billing_cycle_anchor }` | VO `PaymentBillingThreshold` |
| `cancellation_details` | objet `{ comment, feedback, reason }` (vs flat fields chez les autres) | VO `PaymentCancellationDetails` |
| `discounts[]` | array (multiple discounts vs single chez d'autres) | array de FK → PaymentDiscount |
| `invoice_settings` | objet override per-subscription (account_tax_ids, days_until_due, default_payment_method, footer, issuer, rendering, ...) | VO `PaymentInvoiceSettings` |
| `managed_payments` | objet `{ status }` — 2026 feature, Stripe-managed payment retry | VO `PaymentManagedPayments` |
| `next_pending_invoice_item_invoice` | timestamp | scalar |
| `payment_settings` | objet `{ payment_method_options, payment_method_types, save_default_payment_method }` | VO `PaymentSubscriptionPaymentSettings` |
| `pending_invoice_item_interval` | objet `{ interval, interval_count }` | VO `PaymentInterval` |
| `pending_setup_intent` | FK PaymentSetupIntent | scalar FK |
| `pending_update` | objet preview avant apply (billing_cycle_anchor, expires_at, subscription_items, trial_end, trial_from_plan) | VO `PaymentSubscriptionPendingUpdate` |
| `presentment_details` | objet multi-currency | VO |
| `test_clock` | FK test clock (test mode) | scalar FK |
| `transfer_data` | objet Connect `{ amount_percent, destination }` | VO `PaymentTransferData` |
| `trial_settings` | objet `{ end_behavior: { missing_payment_method } }` | VO `PaymentTrialSettings` |

Tous ces champs sont **Stripe-only** au moment de la rédaction. Les adapters Square/Braintree/Recurly retournent `null` à ces fields. Le PRODUCER schema garde les fields (Stripe-canonical), les adapters non-Stripe les laissent vides.

#### 10.4.2. PaymentIntent (§ 3.3) — 44 props Stripe + 45 props Charge

Champs / objets Stripe-only :

| Champ Stripe | Description |
|---|---|
| `automatic_payment_methods` | objet `{ enabled, allow_redirects }` — Stripe choisit dynamiquement les methods |
| `payment_method_options` | objet polymorphe per-method (card.installments, card.mandate_options, card.three_d_secure, link.persistent_token, klarna.preferred_locale, ...) |
| `processing` | objet `{ type, card }` pour les états in-flight |
| `next_action` | objet polymorphe (redirect_to_url, use_stripe_sdk, verify_with_microdeposits, oxxo_display_details, boleto_display_details, ...) |
| `presentment_details` | multi-currency |
| `transfer_data` | Connect destination |
| `transfer_group` | groupement Connect |
| `client_secret` | écouté côté frontend Stripe.js |
| `excluded_payment_method_types` | filtrage |

#### 10.4.3. CheckoutSession (§ 3.5) — 68 props Stripe (vs 21 Square invoice)

Champs / objets Stripe-only :

| Champ Stripe | Description |
|---|---|
| `adaptive_pricing` | objet `{ enabled }` — auto-conversion currency |
| `after_expiration` | objet `{ recovery: { enabled, allow_promotion_codes, expires_at, url } }` |
| `consent` / `consent_collection` | objets opt-in marketing/promotion |
| `currency_conversion` | conversion automatique buyer-currency |
| `custom_fields[]` | fields personnalisés (text/numeric/dropdown) |
| `custom_text` | objets per-section (shipping_address, submit, terms_of_service_acceptance, after_submit, ...) |
| `customer_creation` | enum `always \| if_required` |
| `customer_details` | snapshot du customer rempli au checkout |
| `discounts[]` | application de promotion_codes |
| `invoice_creation` | objet `{ enabled, invoice_data: { ... } }` |
| `payment_method_collection` | enum `always \| if_required` |
| `permissions` | objet `{ update_shipping_details }` |
| `phone_number_collection` | objet |
| `redirect_on_completion` | enum `always \| if_required \| never` |
| `return_url` | redirect post-completion |
| `saved_payment_method_options` | options pour reuse PaymentMethod |
| `shipping_options[]` | options livraison avec ShippingRate |
| `total_details` | breakdown (amount_discount, amount_shipping, amount_tax, amount_subtotal) |
| `ui_mode` | enum `embedded \| hosted \| custom` (embedded = inline iframe, custom = full headless) |

#### 10.4.4. Invoice — 77 props Stripe (vs 21 Square)

Stripe Invoice est massivement plus riche que ce qu'on a en accounting BC. Décision : **`tpb-payment` héberge `PaymentInvoice` standalone** (vue PSP, distincte de `accounting.AccountingInvoice` ledger-side). Liens via outbox event `payment.invoice_finalized` qui crée la counterpart accounting.

Champs Stripe-only représentatifs :
- `account_country`, `account_name`, `account_tax_ids`
- `application_fee_amount`, `attempt_count`, `attempted`, `auto_advance`
- `automatic_tax` objet
- `billing_reason` enum (subscription_cycle, subscription_create, subscription_update, subscription, manual, upcoming, subscription_threshold, manual_pending, automatic_pending, subscription_create_pending, subscription_update_pending, subscription_cancel_pending, ...)
- `collection_method` enum (charge_automatically, send_invoice)
- `confirmation_secret` (pour finalisation côté frontend)
- `due_date`, `effective_at`, `ending_balance`, `starting_balance`
- `from_invoice` objet (invoice issued_from another) + `latest_revision` FK
- `hosted_invoice_url`, `invoice_pdf` (URLs Stripe-hosted)
- `payment_settings` objet (default_mandate, payment_method_options, payment_method_types)
- `rendering` objet (amount_tax_display, pdf, template, template_version)
- `status_transitions` objet (finalized_at, marked_uncollectible_at, paid_at, voided_at)
- `subscription_details` objet snapshot
- `total_discount_amounts[]`, `total_excluding_tax`, `total_pretax_credit_amounts[]`, `total_tax_amounts[]`, `total_taxes[]`
- `webhooks_delivered_at`

### 10.5. Stripe sub-products = HORS scope `d_payment.md` (futurs RDD séparés)

Stripe expose plusieurs **produits distincts** dans son OpenAPI. Chacun mérite son propre `d_*.md`. Liste des sub-products à NE PAS absorber dans Payment :

| Stripe sub-product | Scope | Action RDD recommandée |
|---|---|---|
| **Stripe Issuing** (`/v1/issuing/*`) | Émission de cartes physiques/virtuelles. 6 entités majeures : Cardholder, Card, Authorization, Transaction, Dispute, Settlement. Concurrents : Marqeta, Galileo, Adyen Issuing. | Domaine **séparé** : `d_card-issuing.md` (futur) — TPB consumer-side si on devient émetteur. |
| **Stripe Treasury** (`/v1/treasury/*`) | Banking-as-a-service. 7 entités : FinancialAccount, OutboundPayment, OutboundTransfer, ReceivedCredit, ReceivedDebit, Transaction, TransactionEntry. Concurrents : Unit, Increase, Modern Treasury. | Domaine **séparé** : `d_banking-as-a-service.md` (futur). |
| **Stripe Identity** (`/v1/identity/*`) | KYC/AML verification. 2 entités : VerificationSession, VerificationReport. Concurrents : Persona, Onfido, Veriff. | Domaine **séparé** : `d_kyc-verification.md` (futur). |
| **Stripe Tax** (`/v1/tax/*`) | Sales tax / VAT calculation engine. 4 entités : Calculation, Transaction, Settings, Registration + catalog TaxCode/TaxRate. Concurrents : TaxJar, Avalara, Vertex. | Catalog (`PaymentTaxCode`, `PaymentTaxRate`) = inclus en Payment ; engine (Calculation, Settings, Registration) = `d_tax.md` (futur). |
| **Stripe FinancialConnections** (`/v1/financial_connections/*`) | Plaid-like bank account linking pour ACH. 2 entités : Account, Session. | Soit absorber dans bastion `connections` (cf. CLAUDE.md), soit `d_financial-connections.md` futur. |
| **Stripe Climate** (`/v1/climate/*`) | Carbon offset purchase. 3 entités : Order, Product, Supplier. | Hors scope TPB (cas d'usage rare). |
| **Stripe Terminal** (`/v1/terminal/*`) | POS hardware. 3 entités : Location, Reader, ConnectionToken. | Hors scope TPB pour l'instant. |
| **Stripe Radar** (`/v1/radar/*`) | Fraud rules / value lists. 3 entités : ValueList, ValueListItem, EarlyFraudWarning. | EarlyFraudWarning = inclus en Payment (close to Dispute) ; ValueList engine = ENGINE layer Payment + `d_fraud.md` futur. |
| **Stripe Forwarding** (`/v1/forwarding/*`) | API request forwarding (proxy). | Infra primitive, hors scope domaine. |
| **Stripe Sigma** (`/v1/sigma/*`) | SQL analytics sur Stripe data. | Infra primitive, hors scope domaine. |
| **Stripe Reporting** (`/v1/reporting/*`) | Async report generation. 2 entités : ReportRun, ReportType. | Infra primitive, hors scope domaine (consommé par BI / accounting reconciler). |
| **Stripe Apps** (`/v1/apps/*`) | App secrets storage pour apps Stripe. | Hors scope (infra Stripe-internal). |
| **Stripe Entitlements** (`/v1/entitlements/*`) | Feature gating per customer. 2 entités : Feature, ActiveEntitlement. | Overlap avec `tpb-bastion` IAM/scopes. Décider plus tard. |
| **Stripe Billing Portal** (`/v1/billing_portal/*`) | Customer self-service portal. 2 entités : Configuration, Session. | Inclure côté Payment (UI flow primitive) — entité `PaymentBillingPortalConfiguration` + session = s_table. |
| **Stripe Test Helpers** (`/v1/test_helpers/*`) | Test mode utilities (TestClock pour subscription billing). | Infra dev, hors scope domaine. |

### 10.6. Webhook events Stripe — taxonomie pour `s_psp_webhook_event` ingestion

Stripe publie ~250+ event types (Stripe `Event` resource). Préfixés par entité. Critiques pour l'engine d'ingestion `s_psp_webhook_event` :

| Event prefix | Events principaux | Subscriber typique |
|---|---|---|
| `payment_intent.*` | created, requires_action, processing, requires_capture, succeeded, canceled, payment_failed, amount_capturable_updated, partially_funded | Engine routing, Accounting reconciler, CRM (deal won/at_risk) |
| `charge.*` | succeeded, updated, failed, refunded, captured, refund.updated, dispute.created, dispute.closed, dispute.funds_reinstated, dispute.funds_withdrawn, dispute.updated | Engine, Accounting, Ticketing (dispute auto-case) |
| `refund.*` | created, updated, failed | Engine, Accounting |
| `payout.*` | created, paid, updated, failed, canceled, reconciliation_completed | Engine, Accounting (bank journal) |
| `customer.subscription.*` | created, updated, deleted, paused, resumed, trial_will_end, pending_update_applied, pending_update_expired | CRM, Accounting (recurring), Dunning |
| `invoice.*` | created, finalized, finalization_failed, paid, payment_failed, payment_succeeded, payment_action_required, sent, voided, marked_uncollectible, upcoming, will_be_due | Accounting, Dunning, HITL |
| `checkout.session.*` | completed, async_payment_succeeded, async_payment_failed, expired | Engine, Marketing (post-purchase), CRM |
| `payment_method.*` | attached, detached, updated, automatically_updated, card_automatically_updated | Engine (default updates), Telemetry |
| `setup_intent.*` | created, requires_action, succeeded, setup_failed, canceled | Engine |
| `mandate.updated` | (single event) | Engine (consent ledger) |
| `review.*` | opened, closed | Engine (risk), HITL |
| `radar.early_fraud_warning.*` | created, updated | Engine (risk), HITL |
| `credit_note.*` | created, voided, updated | Accounting |
| `balance.available` | (single event) | Treasury / cash mgmt |
| `customer.*` | created, updated, deleted, source.* (legacy), tax_id.created, tax_id.updated, tax_id.deleted, discount.created, discount.deleted, discount.updated | CRM sync |
| `coupon.*`, `promotion_code.*`, `discount.*` | created, updated, deleted | Marketing, Accounting |
| `plan.*`, `price.*`, `product.*` | created, updated, deleted | Commerce, Pricing |
| `tax_rate.*` | created, updated | Accounting |
| `topup.*` | created, succeeded, failed, reversed, canceled | Treasury |
| `transfer.*` | created, updated, reversed, paid, failed | Connect |
| `application_fee.*` | created, refunded, refund.updated | Connect, Accounting |
| `payment_link.*` | created, updated | Marketing, Sales |
| `quote.*` | created, finalized, accepted, canceled | Sales (CRM) |
| `tax.*` (Stripe Tax) | settings.updated | Tax engine |
| `terminal.*`, `issuing.*`, `treasury.*`, `identity.*`, `climate.*`, `financial_connections.*` | (sub-product domains) | Sub-product BC respectifs |

### 10.7. Implications ENGINE re-pondérées (§ 4 amendement)

La canonical-ité de Stripe a 3 conséquences sur l'ENGINE :

1. **Multi-PSP routing asymétrique** — quand on route un paiement vers Stripe vs Adyen, le contrat n'est PAS symétrique. Stripe expose `PaymentRecord` / `PaymentAttemptRecord` / `ConfirmationToken` / `PaymentMethodConfiguration` / `automatic_payment_methods` qu'Adyen n'a pas. L'ENGINE routing doit dégrader gracieusement vers Adyen (perte de richesse) sans casser les use cases. Inversement, Stripe supporte des methods qu'Adyen ne supporte pas (Klarna spécifiques, Link, Afterpay regions). Le routing n'est pas un "load balancer naïf" — c'est un **contrat-aware router**.

2. **Schema PRODUCER = Stripe-canonical, adapters non-Stripe = best-effort** — concrètement, `tpb-payment.PaymentSubscription` schema D1 contient les 47 colonnes Stripe. Quand on sync depuis Recurly (38 cols) ou Braintree (28 cols), les colonnes Stripe-only sont `NULL`. Pas de fallback — c'est de la donnée vraiment absente côté vendor.

3. **Migration TPB Stripe → autre PSP est non-trivial** — si TPB ou un client TPB veut migrer FROM Stripe TO Adyen, il y a des données qui se perdent (ConfirmationToken historique, PaymentRecord granularity, automatic_payment_methods config). Documentation explicite dans le runbook ENGINE.

### 10.8. Delta révisé (§ 8 amendement)

| # | Action additionnelle (post Stripe deep-dive) | Fichiers | Effort |
|---|--------|----------|--------|
| 17 | Migrations D1 pour les 15 entités PRODUCER promues (`payment_record`, `payment_attempt_record`, `payment_mandate`, `payment_confirmation_token`, `payment_customer_balance_transaction`, `payment_tax_id`, `payment_tax_rate`, `payment_tax_code`, `payment_method_configuration`, `payment_method_domain`, `payment_invoice_payment`, `payment_invoice_rendering_template`, `payment_shipping_rate`, `payment_event`, `payment_webhook_endpoint`, + read-only catalogs `payment_country_spec` / `payment_exchange_rate` / `payment_balance_settings` / `payment_topup`) | ~18 SQL | Moyen |
| 18 | Pipelines DDD pour les nouvelles entités (~15 entités × ~5 use cases × 9 fichiers) | ~675 fichiers | Lourd |
| 19 | Étendre `StripeProducerAdapter` pour ingester les nouveaux Stripe events (`payment_record.*`, `payment_method_configuration.*`, etc.) | ~15 files | Moyen |
| 20 | VOs Stripe-only sur PaymentSubscription (`AutomaticTax`, `BillingCycleAnchor`, `BillingThreshold`, `CancellationDetails`, `InvoiceSettings`, `ManagedPayments`, `PaymentSettings`, `PendingUpdate`, `TrialSettings`, `TransferData`) — ~10 VOs | ~10 files | Faible |
| 21 | VOs PaymentIntent (`AutomaticPaymentMethods`, `PaymentMethodOptions`, `NextAction` polymorphe, `Processing`) | ~4 files | Faible |
| 22 | VOs CheckoutSession (`AdaptivePricing`, `AfterExpiration`, `Consent`, `CustomFields`, `CustomText`, `CustomerDetails`, `InvoiceCreation`, `Permissions`, `PhoneCollection`, `SavedPaymentMethodOptions`, `ShippingOptions`, `TotalDetails`) — ~12 VOs | ~12 files | Faible |
| 23 | Promotion `PaymentInvoice` standalone PRODUCER (77 cols) avec adapter Stripe + adapter degraded autres | ~30 files | Moyen |
| 24 | Webhook event taxonomy mapper (`s_psp_webhook_event.event_type → PaymentEvent.kind` enum unifié) | ~10 files | Moyen |

**Total cumulé** : RDD initial ~1300 fichiers + Stripe deep-dive ~+770 fichiers = **~2100 fichiers** scope big-bang. Découpage en plans recommandé : 1 plan par sous-section logique (PaymentMethod-Customer-Mandate-ConfirmationToken / PaymentIntent-Charge-Refund-Dispute-Review-EarlyFraudWarning / PaymentSubscription-Plan-Price-Product-SubscriptionItem-SubscriptionSchedule / PaymentInvoice-InvoicePayment-CreditNote-InvoiceRenderingTemplate / PaymentCoupon-Discount-PromotionCode / PaymentPayout-Transfer-Topup-BalanceEntry-BalanceSettings / PaymentLink-CheckoutSession-PaymentMethodConfiguration-PaymentMethodDomain / PaymentTaxId-TaxRate-TaxCode-ShippingRate / s_* system tables-PaymentEvent-WebhookEndpoint).

### 10.9. Ouvertures

- **Stripe v2 API** (REST/Graph hybride, 2026 preview) : pas dans `spec3.json` actuel. Surveiller `Apps/external/rdd-market-research/stripe-openapi/openapi/spec3.beta.json` pour les évolutions.
- **Stripe usage-based billing avancé** : `billing.alert`, `billing.meter`, `billing.meter_event` (entitlements + metering). À évaluer pour TPB SaaS récurrent — pourrait être une 6ème entité subscription-side (`PaymentMeter`, `PaymentMeterEvent`).
- **Stripe Apps** : si TPB construit un app marketplace, expose des secrets côté Stripe Apps. Pas urgent.
- **Stripe Identity** : si TPB a besoin de KYC pour son flow Payment (ex. limite par-customer ou Connect onboarding), `d_kyc-verification.md` futur.


---

## 11. Repasse de vérification — résumée

> Section originale (~120 lignes, 7 sous-sections détaillant les vérifications property counts / webhook events / sub-products / billing namespace / entités oubliées / limites) **fusionnée in-place 2026-05-08 dans les sections cibles** :
>
> - § 11.1 Property counts vérifiés (54/54 ✓) → footer changelog
> - § 11.2 Webhook events 255 exact → § 10.6
> - § 11.3 Sous-comptes sub-products corrigés → § 10.5 (table sub-products)
> - § 11.4 Billing namespace 8 schemas promu → § 10.3 (table promotion)
> - § 11.5 Entités oubliées (invoiceitem, customer_cash_balance_transaction, apple_pay_domain, external_account, link_account_session) → § 10.3
> - § 11.6 Totaux scope corrigés → footer changelog
> - § 11.7 Limites de la repasse → § 1 Limites encart top
>
> Trace consolidée dans le **footer changelog** en fin de fichier.

---

## 12. Audit frontières — leaks, projections, single-owner (skill RDD § Frontière + § Projections)

> **Objet** : repasse sur les ~42 entités PRODUCER promues, en appliquant les deux tests du skill :
> - **Test frontière** : "Cette entité existerait-elle si le domaine n'existait pas ?" → si oui, cross-cutting (FK only).
> - **Test projection** : "A-t-elle des attributs spécifiques à ce domaine que les autres domaines n'ont pas ?" → si non, single owner + FK ; si oui, projection légitime + identifiant commun pour corréler.
>
> **But** : empêcher les duplicats silencieux à la jointure Payment ↔ Commerce ↔ Accounting ↔ CRM.

### 12.1. Classification d'audit (5 buckets)

| Bucket | Sémantique | Action |
|---|---|---|
| 🟢 **OWNER unique Payment** | Mécanique PSP pure (n'existe pas hors PSP). | Reste en Payment, aucune action. |
| 🔵 **Projection légitime** | Même réalité physique, attributs Payment-specific disjoints d'un autre BC. | Reste en Payment + FK explicite vers le BC partenaire + identifiant commun pour corréler (ex. `external_id`, `email`). |
| 🟡 **À dégraisser** | Entité Payment qui duplique des champs cross-cutting d'un autre BC. | Slim down : retirer les champs duplicés, garder FK. |
| 🟠 **Catalog/cache mirror** | Catalog dont le master est ailleurs ; Stripe en garde une copie. | Re-router : entité = mirror Stripe-managed, FK vers le master Accounting/Commerce. |
| 🔴 **À déplacer** | Vit en Payment uniquement par accident (aucune mécanique PSP propre). | Sortir du BC Payment, vivre dans le BC owner. |

### 12.2. Audit entité par entité

**🟢 OWNER unique Payment (mécanique PSP, n'existerait pas hors PSP)** — 27 entités, aucune action :

`PaymentMethod`, `PaymentMandate`, `PaymentConfirmationToken`, `PaymentIntent`, `PaymentSetupIntent`, `PaymentCheckoutSession`, `PaymentLink`, `PaymentRefund`, `PaymentDispute` (+ VO `PaymentDisputeEvidence`), `PaymentEvaluation` (Radar), `PaymentReview`, `PaymentEarlyFraudWarning`, `PaymentPayout`, `PaymentTransfer`, `PaymentTopup`, `PaymentBalanceEntry`, `PaymentBalance`, `PaymentBalanceSettings`, `PaymentMethodConfiguration`, `PaymentMethodDomain`, `PaymentEvent`, `PaymentWebhookEndpoint`, `PaymentRecord`, `PaymentAttemptRecord`, `PaymentInvoicePayment`, `PaymentCustomerBalanceTransaction`, `PaymentCustomerCashBalanceTransaction`.

Test frontière : "PaymentDispute existerait-il sans PSP ?" → NON, c'est un chargeback réseau Visa/MC, n'a aucun sens hors paiement. Idem pour les autres : tokenisation, state machine auth/capture, ledger PSP atomique.

**🔵 Projection légitime (attributs disjoints, pas de duplication)** — 4 cas :

| Entité Payment | Entité partenaire | Attributs Payment-specific | Attributs partenaire-specific | Identifiant commun | FK |
|---|---|---|---|---|---|
| `PaymentInvoice` (77 props) | `accounting.AccountingInvoice` | hosted_invoice_url, invoice_pdf, confirmation_secret, automatic_tax, payment_settings, attempt_count, auto_advance, billing_reason, collection_method, from_invoice, latest_revision, rendering, status_transitions, webhooks_delivered_at, finalize/void mechanics | journal_entry_id, gl_account_codes, period_id, reconciliation_status, audit_trail | `external_id` (Stripe id) + `customer_id` + `currency` + `amount_due` + `due_date` | bidirectionnelle : `payment.PaymentInvoice.accounting_invoice_id` (engine reconciler fill) ↔ `accounting.AccountingInvoice.payment_invoice_id` |
| `PaymentCreditNote` (34 props) | `accounting.AccountingCreditmemo` | refund_id, customer_balance_transaction_id, hosted UI url, status_transitions, voided_at, effective_at, pdf, out_of_band_amount, Stripe-managed lifecycle | journal reverse entry, period lock, reconciliation | `external_id` + `customer_id` + `invoice_id` + `total` | `payment.PaymentCreditNote.accounting_creditmemo_id` (engine reconciler) |
| ~~`PaymentProduct` (18 props duplicate)~~ → **slim mirror ~11 fields** (cf. § 3.17 + § 12.7) | `commerce.CommerceItem` master canonical (cf. `d_commerce.md` § 2.1) | (aucun — slim mirror, zéro field catalog côté Payment) | tous les attributs catalog vivent en Commerce | `commerce_item_id` FK NOT NULL | Reclasse 🔵 projection → 🟠 thin mirror. Schéma Payment = `external_id` + `commerce_item_id` FK NOT NULL + sync metadata (`livemode`, `sync_status`, `last_synced_at`, `last_sync_error`, `raw`). Aucun statement_descriptor/unit_label/tax_code/package_dimensions/marketing_features/etc. côté Payment — tous lus depuis le master Commerce au render. Refonte 2026-05-07 suite à concern utilisateur "package_dimensions n'a rien à foutre dans Payment". |
| `PaymentTaxId` (11 props, multi-IDs) | `accounting.AccountingContact.tax_id` (single principal) | per-country tax_id collection (Stripe Tax cross-border), value, type (eu_vat / us_ein / br_cnpj / ...), verification.status, verification.verified_address/name | tax_id_principal (legal entity primary), legal_address, jurisdiction primary | `customer_id` + `(country, type, value)` tuple | `payment.PaymentTaxId.accounting_contact_id` |

**Test projection appliqué** : pour chacune, "est-ce que cette entité a des attributs SPECIFIQUES à Payment que l'autre BC n'a pas ?" → OUI clair (mécanique Stripe-managed vs ledger-managed). Et inversement (l'autre BC a aussi ses attributs propres). C'est exactement le cas `RmmDevice` ↔ `MdmDevice` du skill — même réalité physique, vues disjointes.

**🟡 À dégraisser (duplique des champs cross-cutting d'un autre BC)** — 1 cas critique :

#### `PaymentCustomer` — slim down requis

§ 3.1 actuel inclut email, name, phone, company_name, nickname, reference_id, address_line_1/2, address_city, address_postal_code, address_state, address_country, shipping_name, shipping_phone, birthday. Ces champs sont **identiques** à ceux que `crm.CrmContact` (et `accounting.AccountingContact`) portent — pas de spécificité PSP.

**Test du skill** : email/name/phone/address sont les **mêmes champs** qu'un User/Contact ait une vue CRM, Accounting ou Payment. **Pas de spécialisation PSP** → ces champs doivent vivre **uniquement** chez l'owner cross-cutting (CRM ou IAM).

**Champs à GARDER sur `PaymentCustomer`** (vraiment PSP-specific) :
- `id`, `external_id` (Stripe id), `crm_contact_id` FK
- `default_payment_method_id` FK
- `default_card_id` FK (legacy)
- `default_source_id` FK (legacy)
- `bank_account_id` FK
- `balance` (Stripe customer credit balance, distinct du general ledger)
- `currency` default (PSP-side, pas accounting reporting currency)
- `delinquent` flag (PSP-managed past_due indicator)
- `invoice_prefix`, `invoice_settings_default_payment_method`, `invoice_settings_footer` (Stripe-managed invoice config)
- `tax_exempt` (PSP-side — pour le calcul tax automatique Stripe Tax, distinct de Accounting tax_id_principal)
- `tax_info_*` (legacy Stripe — déprécier si possible)
- `livemode`, `metadata`, `is_deleted` (Stripe-internal flags)
- `created`, `updated_at`, `raw`

**Champs à RETIRER de `PaymentCustomer`** (dupliquent CrmContact / AccountingContact) :
- `email`, `name`, `phone`, `company_name`, `nickname`, `description`, `reference_id`
- `address_*` (line_1/2, city, postal_code, state, country)
- `shipping_*` (name, phone, address)
- `birthday`

**Comment lire ces champs côté frontend Payment UI** : via FK `crm_contact_id` + appel cross-BC HTTP au CRM (read-path hot — c'est exactement le cas légitime FK cross-BC du skill : panel UI affiche le nom du customer en hot-path).

**Inversement** : si TPB intègre Stripe avant d'avoir un CRM mature, `crm_contact_id` peut être NULL et le PaymentCustomer reste hollow. Engine ENGINE ENGINE auto-promote vers CrmContact quand le CRM mature (idempotency par email).

**🟠 Catalog/cache mirror** — bucket vidé après audit 2026-05-07.

§ 12.2 originale promouvait `PaymentTaxRate` en mirror Stripe-managed du master `accounting.AccountingTaxRate`. **Annulé 2026-05-07** : TaxRate (idem TaxId, TaxCode) est owner Payment, schéma riche conservé (cf. § 9 Footer note Tax + footer changelog). Le rate légal vient du législateur, pas d'un BC TPB ; entre Payment et Accounting, Payment matérialise le catalog (consommation hot-path runtime au charge calculation). Accounting consume via FK `AccountingJournalEntry.payment_tax_rate_id` consumer-side. Pas de pattern thin mirror ici.

**🔴 À déplacer (vit en Payment par accident)** — 0 cas critique, 2 cas à flag pour future BC :

| Entité | Statut actuel | Future home (quand BC créé) | Pourquoi reste en Payment maintenant |
|---|---|---|---|
| `PaymentShippingRate` | en Payment § 10.3 | `commerce.CommerceShippingRate` ou `fulfillment.FulfillmentShippingRate` (futur) | Aucune Commerce/Fulfillment BC mature côté TPB. Stripe consomme le rate au checkout. |
| `PaymentInvoiceRenderingTemplate` | en Payment § 10.3 | `accounting.AccountingInvoiceTemplate` (si Accounting évolue vers PDF rendering) | Pas urgent — Stripe gère son rendering interne. À déménager si Accounting prend en charge le rendering invoices custom non-Stripe. |

Pour ces 2, **AUCUNE action immédiate**. Marqueur ajouté en § 10.3 pour que le futur lecteur sache que ces entités sont "in waiting room". Si jamais un Commerce/Fulfillment BC complet est créé, déménager sans débat.

### 12.3. Subscription — owns mécanique récurrence, outbox vers les autres BCs (pas de duplication)

`PaymentSubscription` (47 props Stripe, cf. § 10.4.1) est un cas spécial : la **subscription comme objet métier** est aussi un concept CRM (deal récurrent), Accounting (recurring revenue source), Commerce (contrat de service récurrent). Faut-il la dupliquer en projection partout ? **NON**.

**Décision** :
- `PaymentSubscription` owns la **mécanique de récurrence** (47 props Stripe-flavor : billing_cycle_anchor, current_period_*, pause_collection, dunning state, payment_settings, automatic_tax, default_payment_method, latest_invoice link, billing_threshold, trial_settings, ...). C'est de la **mécanique PSP pure** — n'existerait pas sans PSP.
- `crm.CrmDeal` (futur) avec `subscription_status` enum dérivé via outbox event `payment.subscription.*` — pas de duplication d'attributs Subscription mécaniques.
- `accounting.AccountingRecurringInvoice` (déjà en `d_accounting.md` § AccountingRecurringInvoice) avec `payment_subscription_id` FK + champs comptables (revenue_account_id, deferred_revenue_schedule). PAS de duplication des billing mechanics — l'Accounting BC reçoit l'event "invoice settled" et journalise.
- `commerce.CommerceContract` (futur, n'existe pas en TPB actuel) — si jamais TPB développe un BC Commerce mature avec contrats de service récurrents, ce serait le owner du contrat client (terms, SLA, signed_by, governing_law). Subscription Payment serait alors la **mécanique d'exécution mensuelle** du contrat.

**Pas de leak** : PaymentSubscription est OK en Payment ✓.

### 12.4. Coupon / Discount / PromotionCode — vrai débat Marketing vs Payment

`PaymentCoupon` / `PaymentDiscount` / `PaymentPromotionCode` : Stripe les héberge sous Payment. Mais conceptuellement :
- Une **campagne marketing avec code promo** ("BLACKFRIDAY20") est plutôt Martech/Marketing-domain.
- Un **discount appliqué à une invoice** est PSP/Accounting-domain.

**Décision RDD** : Stripe pose la trace canonique en Payment (où le discount est *appliqué* mécaniquement au moment du paiement). Si TPB développe un BC Marketing avec campagnes promo, l'event `marketing.promo_campaign_launched` créerait un PaymentCoupon Stripe-side via outbox (pas de duplication d'entité — le PaymentCoupon EST le binding Stripe de la campagne marketing). FK `payment.PaymentPromotionCode.marketing_campaign_id` NULLABLE.

**Aucune action immédiate** — Payment garde la mécanique. Outbox pattern documenté pour quand Marketing BC arrive.

### 12.5. Récap — 4 actions actionables avant implémentation (toutes APPLIQUÉES 2026-05-07)

| # | Action | Type | Effort | Statut |
|---|---|---|---|---|
| 1 | **Slim down `PaymentCustomer`** (§ 12.2 🟡) — retirer email/name/phone/address/shipping/birthday/description/reference_id, garder uniquement les champs PSP-specific listés. Frontend Payment UI lit cross-BC vers CRM via FK `crm_contact_id`. | Schema D1 + adapter sync vendor | Faible (15 fields à drop) | ✅ **Appliquée** — § 3.1 réécrit (slim version), 15 champs cross-cutting retirés, FK `crm_contact_id` + pattern read-path UI documenté + outbox event sync vendor → CRM. |
| 2 | ~~**Reclasser `PaymentTaxRate`** en mirror Stripe-managed du master Accounting~~ → ⚠ **ANNULÉE 2026-05-07 (§ 12.2bis)** : `PaymentTaxRate` est **owner Payment** (schéma riche conservé), pas mirror Accounting. Idem `PaymentTaxId` / `PaymentTaxCode`. Le tax rate est consommé en runtime au moment de la transaction (Payment hot-path), Accounting est consumer via FK `AccountingJournalEntry.payment_tax_rate_id` après. Pas de pattern thin mirror, pas de sync direction. | Documentation undo | Faible | ✅ **Annulée** 2026-05-07 — § 10.3 ligne `tax_rate` réécrite, § 12.2 🟠 vidé, § 12.7 row TaxRate retirée du tableau master/mirror, § 9 Footer note Tax mise à jour. |
| 3 | **Documenter projections bidirectionnelles** (§ 12.2 🔵) `PaymentInvoice ↔ AccountingInvoice`, `PaymentCreditNote ↔ AccountingCreditmemo`, `PaymentTaxId ↔ AccountingContact.tax_id_principal`, `PaymentProduct ↔ CommerceProduct`. Ajouter un tableau récap dans § 7 (Frontières) + créer un script `scripts/development/application/payment/reconcile_projections.py` pour vérifier la cohérence cross-BC en test. | Doc + skeleton script reconcile | Moyen | ✅ **Appliquée** — § 7.2 réécrit avec 5 projections + 1 row TaxRate annulée (§ 12.2bis 2026-05-07 — TaxRate est owner Payment, pas projection). Script skeleton créé : `Apps/the-play-button/tpb-agentic-framework/scripts/development/application/payment/reconcile_projections.py` (6 reconcilers stubs ; le reconciler `tax_rate_mirror` est obsolete depuis l'undo, à retirer du script lors d'une future passe). |
| 4 | **Marquer "in waiting room"** dans § 10.3 les 2 entités flagées 🟠 (`PaymentShippingRate`, `PaymentInvoiceRenderingTemplate`) avec un commentaire explicite "à déménager si Commerce/Fulfillment ou Accounting évoluent". Pas de migration immédiate. | Documentation tag | Trivial | ✅ **Appliquée** — § 10.3 tag ⏳ *waiting room* + référence audit § 12.2 🔴 + futurs BCs cibles. |

### 12.6. Validation cross-skill — tests RDD appliqués

| Test du skill | Résultat audit |
|---|---|
| "Cette entité existerait-elle si le domaine Payment n'existait pas ?" | 27/42 → NON catégoriquement (mécanique PSP pure). 4/42 → NON mais existerait sous une autre forme dans Accounting/Commerce (projection légitime). 1/42 → existe canonical ailleurs (PaymentTaxRate). 2/42 → existe ailleurs et viendra (ShippingRate, InvoiceRenderingTemplate — waiting room). |
| "Memes champs partout ou attributs disjoints par domaine ?" | PaymentCustomer flagé 🟡 (memes champs email/name/phone que CrmContact) → slim down. 4 projections 🔵 ont des attributs disjoints clairs → légitimes. |
| "FK cross-BC = read-path hot uniquement ?" | OK : `crm_contact_id` (panel render hot), `accounting_invoice_id` (cross-render reconciliation), `commerce_item_id` / `commerce_price_id` (catalog lookup pour render Payment UI — lecture seule, jamais modifiée par Payment). Cross-BC modifications → outbox events (cf. § 7.3). Pas de FK cross-BC pour modification. |
| "Outbox events plutôt que FK quand le BC source ne lit pas la cible synchrone ?" | OK : `payment.subscription.*` → CRM, Accounting (event-driven). `payment.payment_intent_succeeded` → Accounting reconciler (event). Pas de FK Payment → CRM/Accounting pour déclencher des actions. |

**Conclusion audit** : 4 actions de cleanup à appliquer avant implémentation, aucun leak rédhibitoire, structure RDD globalement saine. Le risque principal détecté = `PaymentCustomer` gras (15 fields cross-cutting dupliqués). Action 1 fixe ça en moins d'une heure de schema cleanup.


### 12.7. Doctrine universaliste — Commerce est TOUJOURS master du catalog (Stripe est mirror, pas owner)

> **Concern soulevé par utilisateur 2026-05-07** : "produit physique → Commerce ; SaaS → Stripe (Payment) ?". L'asymétrie est suspecte. Anthropic configure ses tiers SaaS dans Stripe — donc Stripe semble être catalog. Mais c'est un **choix d'architecture par défaut côté SaaS**, pas une règle RDD.

#### Le vrai pattern

**Stripe Product** (18 props : `name`, `description`, `caption`, `active`, `type=good|service`, `shippable`, `statement_descriptor`, `unit_label`, `url`, `images`, `tax_code`, `package_dimensions_*`) — **aucun attribut n'est PSP-spécifique**. Tout est du catalog (description du produit). Stripe le maintient parce que ses entités downstream (Checkout Session, Invoice line items, Subscription items) doivent référencer un produit. Mais ce n'est **pas Stripe qui définit le produit** — Stripe en a juste une copie locale.

Idem **Stripe Price** (21 props : `unit_amount`, `currency`, `recurring_*`, `tiers_mode`, `currency_options`, `billing_scheme`) — c'est de la **stratégie pricing**, pas de la mécanique PSP. Stripe a sa version pour pouvoir calculer le montant à charger au moment du paiement.

#### Conséquence RDD universaliste

| Concept | Master canonical | Mirror thin Stripe-managed | Sens de sync |
|---|---|---|---|
| Product (catalog) | `commerce.CommerceItem` (cf. `d_commerce.md` § 2.1, 18/18 props Stripe Product couvertes) | `payment.PaymentProduct` ~11 fields tracking only (cf. § 3.17) | Commerce → Payment (push) |
| Price (pricing strategy) | `commerce.CommercePrice` (cf. `d_commerce.md` § 3.23, 21/21 props Stripe Price couvertes) | `payment.PaymentPrice` ~11 fields tracking only (cf. § 3.16) | Commerce → Payment (push) |
| Tax rate (legal) | `payment.PaymentTaxRate` (owner — schéma riche : display_name, jurisdiction, percentage, inclusive, country, state, tax_type, validity period) | (n/a — pas de mirror Accounting ; Accounting consume via FK `AccountingJournalEntry.payment_tax_rate_id`) | (n/a — pas de sync direction, FK consumer-side seulement) |
| Subscription **contract** (qui souscrit à quoi) | `commerce.CommerceContract` ⏳ futur OU `subscription.SubscriptionContract` ⏳ futur | (pas dans Stripe — Stripe n'a pas de "contrat") | (n/a) |
| Subscription **mécanique récurrence** (billing_cycle, dunning, retry, automatic_tax wiring, payment_settings) | `payment.PaymentSubscription` | (n/a — c'est l'owner) | (n/a) |

#### Pourquoi c'est différent côté SaaS pure-play (Anthropic, Vercel, OpenAI...)

Ces boîtes ont fait un **choix d'archi de simplification** : pas de Commerce BC indépendant, Stripe sert de catalog tout-en-un. C'est cohérent à leur échelle (catalog simple, peu de pitch multi-language, branding standard, pas de B2B négocié sur-mesure). Mais ça veut dire :
- ❌ Pas de pitch ICP (pain / solution / proof / cost) multi-langue → on perd la richesse cross-channel (outbound, marketing, ads, sales)
- ❌ Pas d'`avg_deal_value` indépendant du pricing courant
- ❌ Catalog Stripe est mono-vendor → si on veut migrer vers Adyen un jour, on perd le catalog
- ❌ Pas de séparation entre "produit qu'on vend" et "produit qu'on facture" (cas courant : un produit unique, plusieurs SKU/tiers de pricing)

**TPB choisit l'autre voie** : Commerce est master, Stripe est mirror. Plus de complexité initiale, mais alignement universaliste **physical / SaaS / service / hybride**. Un produit TPB-vendu reste défini en Commerce qu'il soit un appareil physique, un SaaS, ou un service consultancy. Stripe n'est qu'un canal d'encaissement parmi d'autres.

#### Pattern thin mirror — schéma universel pour TOUTES les entités mirror

Tout mirror Payment d'un master Commerce/Accounting suit le même schéma slim, sans duplication des attributs du master :

```
{Mirror}Entity:
  id                     str PK              — identifiant interne tpb-payment
  external_id            str                 — id Stripe (ou autre vendor)
  {master_bc}_{entity}_id  str FK NOT NULL   — vers le master canonical (Commerce / Accounting)
  vendor                 enum                — `stripe` / (futur autres PSPs)
  livemode               bool                — Stripe test/prod traceability
  sync_status            enum                — `pending` / `in_sync` / `drift_detected` / `sync_failed`
  last_synced_at         datetime?           — dernier push réussi vers vendor
  last_sync_error        str?                — message d'erreur (debug)
  raw                    json?               — snapshot du payload vendor au dernier push (audit / drift)
  is_deleted             bool?               — soft-delete côté Payment
  created_at             datetime
  updated_at             datetime
```

**~11 fields. Aucun champ catalog/master.** Si un attribut "vit en Stripe", il est lu depuis le master Commerce/Accounting au moment du push (engine construit le payload), poussé vers Stripe via SDK, et oublié côté Payment (pas persisté dans `payment_*`). Le champ `raw` peut snapshot le payload Stripe pour debug/audit, mais n'est PAS la source de vérité.

#### Pas de "Mirror sans master" autorisé

Conséquence opérationnelle : `commerce_item_id` / `commerce_price_id` sont **NOT NULL** sur leurs mirrors respectifs (`PaymentProduct`, `PaymentPrice`). Si l'adapter `StripeProducerAdapter` reçoit un `product.created` / `price.created` event Stripe sans counterpart master côté Commerce, il **fail loud DRIFT_DETECTED** plutôt que créer un orphelin. Workflow correct = créer le master d'abord (Commerce BC), l'outbox event `commerce.item_created` / `commerce.price_created` provoque la création du mirror Payment via SDK push.

⚠ **Note 2026-05-07** : ne s'applique PAS à `PaymentTaxRate` / `PaymentTaxId` / `PaymentTaxCode` — ces entités sont owner Payment (§ 12.2bis), pas mirrors. Pas de FK `accounting_tax_rate_id` ; au contraire, c'est Accounting qui a une FK `AccountingJournalEntry.payment_tax_rate_id` consumer-side.

**Exception migration / bootstrap** : lors de l'onboarding initial d'un Worker (ou d'une migration depuis un système où Stripe était master), le script bootstrap peut faire du backfill `Stripe → Commerce` (sens inversé temporaire). Une fois le bootstrap fini, le sens canonical reprend Commerce → Payment.

#### Pourquoi le pattern thin (rappel test skill)

Test du skill RDD § "Frontière de domaine" : *"Cette entité existerait-elle si le domaine n'existait pas ?"*. Pour `PaymentProduct`/`PaymentPrice` → réponse OUI (le concept existe en Commerce master). Donc cross-cutting strict → master ailleurs + tracking minimal côté Payment. Toute duplication d'attribut catalog côté Payment = violation du test, même si Stripe expose un schéma riche côté API. **Stripe API schema ≠ TPB domain model** (skill § "Biais Fivetran" appliqué à OpenAPI : warehouse/API structure ≠ domain model TPB).

⚠ **Cas différent — `PaymentTaxRate`** : test skill identique → réponse OUI mais le concept existe en **catalog légal externe** (législateur), pas en BC TPB Commerce/Accounting. Entre Payment et Accounting, c'est Payment qui matérialise le catalog (consommation hot-path runtime). Pas de master dans un autre BC TPB → pas de pattern thin mirror. Owner Payment, schéma riche conservé. Voir § 12.2bis.

#### Ce que ça change concrètement dans le RDD

| # | Change | Localisation | Statut |
|---|---|---|---|
| 1 | `PaymentProduct` reclassé 🟠 thin mirror Stripe-managed (n'est plus 🔵 projection ; n'a plus aucun attribut catalog dupliqué) | § 12.2, § 7.2, § 3.17 | ✅ Appliqué 2026-05-07 |
| 2 | `PaymentPrice` reclassé 🟠 thin mirror Stripe-managed | § 3.16, § 10.3 | ✅ Appliqué 2026-05-07 |
| 3 | FK `payment.PaymentProduct.commerce_item_id` **NOT NULL** ; FK `payment.PaymentPrice.commerce_price_id` **NOT NULL** | § 3.16, § 3.17, § 7.1 | ✅ Appliqué 2026-05-07 |
| 4 | Slim down schémas : ~11 fields chacun (FK + sync metadata), zéro duplication des attributs catalog | § 3.16, § 3.17 + § 12.7 pattern universel | ✅ Appliqué 2026-05-07 |
| 5 | `d_commerce.md` étendu : `CommerceItem` absorbe les 9 fields catalog Stripe-side (statement_descriptor, unit_label, tax_code, marketing_url, default_price_id, marketing_features, package_dimensions_*) ; nouvelle entité `CommercePrice` § 3.23 (21/21 props Stripe Price) | `d_commerce.md` § 2.1 + § 3.23 + encart Évolution top | ✅ Appliqué 2026-05-07 |
| 6 | Adapter `StripeProducerAdapter` : sur `product.created` / `price.created` event sans counterpart Commerce → fail loud DRIFT_DETECTED | § 8 (delta scope) + § 7.3 | spec docs |
| 7 | Outbox events `commerce.item_created` / `commerce.item_updated` / `commerce.price_created` / `commerce.price_updated` → push vers Stripe via SDK (sens canonical) | § 7.3 (cross-BC events) + `d_commerce.md` § 7.3.1 | spec docs |
| 8 | `PaymentSubscription` garde sa position owner (mécanique récurrence pure) ; le contrat de subscription est `commerce.CommerceContract` ou `subscription.SubscriptionContract` futur (out of scope) | § 12.3 confirmé | ✅ |
| 9 | ⚠ **Annulation 2026-05-07 (§ 12.2bis)** : `PaymentTaxRate` / `PaymentTaxId` / `PaymentTaxCode` ne sont **PAS** des thin mirrors. Ce sont des owners Payment avec schéma riche conservé. Le pattern thin mirror s'applique uniquement aux entités dont le master vit dans un autre BC TPB (ex. CommerceItem, CommercePrice). Pour les catalogs **légaux-externes** (tax rates législateurs) ou les entités **Stripe-natives sans counterpart Commerce** (PaymentMandate, PaymentMeter, PaymentEvent, etc.), Payment est owner, schéma riche. Accounting est consumer via FK simple (`AccountingJournalEntry.payment_tax_rate_id`). | § 12.2bis + § 12.7 pattern doctrine | ✅ |

#### Test de cohérence universaliste

Question type que le RDD doit savoir résoudre : "TPB veut vendre un widget physique ET un SaaS. Comment se cale chaque produit dans le catalog ?"

| Cas | `commerce.CommerceItem` (master, où vivent les attributs) | `payment.PaymentProduct` (thin mirror Stripe, juste tracking) |
|---|---|---|
| Widget physique TPB | `internal_name=tpb_widget_v1`, `type=good`, `shippable=true`, `package_dimensions_height/length/weight/width` populated, `statement_descriptor`, `tax_code`, pitch FR/EN multi-langue, default_price_id, marketing_features[] | `external_id=prod_xyz` (Stripe id), `commerce_item_id → tpb_widget_v1`, `livemode`, `sync_status=in_sync`, `last_synced_at` |
| SaaS tier TPB | `internal_name=tpb_pro_monthly`, `type=service`, `shippable=false`, `unit_label=month`, `tax_code=txcd_*`, `statement_descriptor`, marketing_features[], pitch FR/EN | `external_id=prod_abc`, `commerce_item_id → tpb_pro_monthly`, `livemode`, `sync_status`, `last_synced_at` |
| Service consultancy TPB | `internal_name=tpb_consulting_day`, `type=service`, `shippable=false`, `unit_label=day`, pitch | `external_id=prod_def`, `commerce_item_id → tpb_consulting_day`, `livemode`, `sync_status`, `last_synced_at` |

**Résultat universaliste** : la logique catalog est uniforme (Commerce master, full schema). Stripe ne devient PAS un sous-langage selon que le produit est physique ou SaaS. Le mirror Payment est strictement le **même schéma slim** quel que soit le type de produit — juste un tracking que "ce master Commerce a sa contrepartie Stripe poussée à telle date avec tel sync_status". Si on switch de Stripe vers Adyen un jour, on garde tout le catalog Commerce intact, on remplace juste le mirror.


---

## 13. PRODUCER expansion — VOs polymorphes cross-vendor (broker apibroker enrichi)

> **Layer = PRODUCER** (cf. § 1 + plan 2026-05-08). Cette section déplie les VOs que `unified.to/payment` aplatit ou ignore, mais que les vendors exposent en API publique. Un broker apibroker enrichi (futur unified.to ++) DOIT exposer ces VOs pour permettre intégration profonde sans réimplémenter le PSP. **Pas du moteur custom ENGINE.**
>
> Sources benchmark : Stripe (1385 schemas), Square (72 tables Fivetran), Braintree (29 tables, sub-tables wallet/payment-method per provider), Recurly (28 tables), Adyen (15 reports), GoCardless (24 tables — mandate-driven SEPA/ACH), Mollie (23 tables — locale EU richesse).

### 13.1. `PaymentMethodCard` — VO Card variant cross-vendor

Référencé depuis `PaymentMethod.kind=CARD` (§ 3.2). Stripe `payment_method.card` (~30 fields) est la référence ; les autres vendors ont des sous-ensembles.

| Field | Stripe `payment_method.card` | Square `card_details_*` / `card` | Braintree `credit_card` | Recurly `billing_info_history` | Notes broker enrichi |
|---|---|---|---|---|---|
| brand | brand (visa/mastercard/amex/discover/diners/jcb/unionpay/cartes_bancaires/...) | card_brand | card_type | payment_method_card_type | enum unifié universal |
| last4 | last4 | last_4 | last_4 | payment_method_last_four | universal |
| first_six (BIN/IIN) | iin | (n/a) | bin | payment_method_first_six | utile pour BIN routing engine TPB |
| funding | funding (credit/debit/prepaid/unknown) | (via card_brand variant) | (n/a explicit) | (n/a) | Stripe-richer |
| country | country (ISO 3166-1 alpha-2) | (n/a) | country_of_issuance | (n/a) | utile FX/compliance |
| exp_month | exp_month | exp_month | expiration_month | payment_method_exp_month | universal |
| exp_year | exp_year | exp_year | expiration_year | payment_method_exp_year | universal |
| fingerprint | fingerprint | fingerprint | unique_number_identifier | (n/a) | universal pour dedup |
| three_d_secure_usage_supported | three_d_secure_usage.supported | (n/a) | (via three_d_secure_info_*) | (n/a) | binaire — VO 3DS dédié dans § 13.x ChargePaymentMethodDetails |
| networks_available | networks.available[] | (n/a) | (n/a — single network) | (n/a) | Stripe-only ; intégration cartes_bancaires multi-network FR critique |
| networks_preferred | networks.preferred | (n/a) | (n/a) | (n/a) | Stripe-only |
| description | description | (n/a) | (n/a) | (n/a) | label libre |
| issuer | issuer | (n/a) | (n/a) | (n/a) | nom de la banque émettrice |
| regulated_status | regulated_status (regulated/unregulated) | (n/a) | (n/a) | (n/a) | Stripe-only — implications interchange caps |
| wallet | wallet (sub-VO § 13.2) | (via card_details_wallet) | (via apple_pay_card / android_pay_details / etc. sub-tables) | (n/a) | sub-VO polymorphe |
| checks_address_line1 | checks.address_line1_check (pass/fail/unavailable/unchecked) | (n/a) | avs_street_address_response_code | avs_check | AVS |
| checks_address_postal_code | checks.address_postal_code_check | (n/a) | avs_postal_code_response_code | (n/a) | AVS |
| checks_cvc | checks.cvc_check | (n/a) | cvv_response_code | cvv_check | CVC |
| generated_from | generated_from (via setup_attempt → previous PaymentMethod) | (n/a) | (n/a) | (n/a) | Stripe-only — chain of generation |

**Verdict cross-vendor** : 4/4 sur core fields (brand, last4, exp_*), Stripe-richer sur 3DS / networks / regulated_status / generated_from. Adapter non-Stripe → laisse NULL ces fields.

### 13.2. `PaymentMethodCardWallet` — sub-VO Wallet polymorphique

Référencé depuis `PaymentMethodCard.wallet`. Stripe `payment_method.card.wallet.type` discriminator, ~7 variants. Cross-vendor : Braintree expose chaque wallet en table dédiée (`apple_pay_card`, `android_pay_details`, `samsung_pay_card_details`, `venmo_details`, `masterpass_card_details`, `visa_checkout_details`).

| Wallet kind | Stripe sub-VO fields | Braintree table | Square | Notes broker |
|---|---|---|---|---|
| `APPLE_PAY` | dynamic_last4 | apple_pay_card (10 cols : bin, card_type, expiration_month, expiration_year, last_4, payment_instrument_name, source_card_last_4, source_card_type, source_description, ...) | card_details_wallet=APPLE_PAY | Stripe minimal, Braintree riche (source_card distinction) |
| `GOOGLE_PAY` | (no extra fields) | android_pay_details (10 cols : bin, expiration_month, expiration_year, google_transaction_id, image_url, last_4, source_card_last_4, source_card_type, source_description, virtual_card_last_4) | card_details_wallet=GOOGLE_PAY | Braintree expose source_card vs virtual_card distinction (G-Pay token routing) |
| `SAMSUNG_PAY` | (no extra) | samsung_pay_card_details (cols similaires) | (n/a) | Braintree-only natif |
| `VENMO` | (n/a — Stripe Link distinct) | venmo_details (username, payer_id, ...) | (n/a) | Braintree US-only |
| `VISA_CHECKOUT` | billing_address, email, name, shipping_address | visa_checkout_details (similar) | (n/a) | déprécié 2024 mais legacy |
| `MASTERPASS` | billing_address, email, name, shipping_address | masterpass_card_details | (n/a) | déprécié 2024 |
| `AMEX_EXPRESS_CHECKOUT` | (similar) | (n/a) | (n/a) | Stripe-only |
| `LINK` | persistent_token | (n/a — Stripe-proprietary) | (n/a) | Stripe Link |
| `CASH_APP_PAY` | (no extra) | (n/a) | (n/a) | Stripe US |
| `KLARNA` | (via PaymentMethodBnpl § 13.6) | (n/a) | (n/a) | BNPL hors wallet |

**Recommandation TPB broker enrichi** : VO unifié `PaymentMethodWallet` avec `kind` enum + champs universels (`dynamic_last4`, `email`, `billing_address`, `shipping_address`, `source_card_last_4`, `source_card_type`) + JSON `provider_specific` pour les fields Stripe-only (Link persistent_token) ou Braintree-only (Venmo username). Permet à un consumer broker de faire 80% de son UI sans connaître le vendor.

### 13.3. `PaymentMethodNetworks` — VO networks multi-réseau (carte CB/Visa duale)

Critique pour le marché français : la même carte est souvent à la fois Cartes Bancaires (réseau domestique) ET Visa (réseau international). Le marchand peut **choisir** quel réseau router (impact interchange + 3DS flow). Stripe expose nativement ; les autres vendors ont des proxys.

| Field | Stripe `card.networks` | Adyen reports | Braintree | Notes |
|---|---|---|---|---|
| available[] | available[] (visa, cartes_bancaires, mastercard, ...) | card_brand_choice | (n/a — single brand) | Stripe-leader |
| preferred | preferred (le réseau choisi par le marchand pour cette card) | (n/a) | (n/a) | Stripe-only |
| supported (3DS-by-network) | (n/a explicit) | three_d_secure_authentication_report.network | (n/a) | Adyen-richer pour 3DS scope |

**Note marché EU** : un broker enrichi DOIT exposer ce VO pour permettre les choix d'interchange optimization. Sinon le marchand est forcé d'accepter le default vendor.

### 13.4. `PaymentMethodBankAccount` (SEPA / ACH / BACS / AU_BECS / NZ_BECS) — VOs bank account variants

Critique pour B2B EU (SEPA Direct Debit) et US (ACH). **GoCardless** est un PSP-pure-play pour ce domaine, beaucoup plus profond que Stripe sur le mandate-flow.

| Field | Stripe `payment_method.{sepa_debit,us_bank_account,bacs_debit,au_becs_debit}` | GoCardless `customer_bank_account` + `mandate` | Braintree `us_bank_account_details` | Mollie SEPA mandate | Notes |
|---|---|---|---|---|---|
| account_holder_name | billing_details.name | account_holder_name | account_holder_name | mandate.signature_date proxy | universal |
| last4 | last4 | account_number_ending | last_4 | (via mandate_reference) | universal |
| country | country | country_code | (n/a) | (n/a) | universal |
| currency | currency (auto sepa=EUR, ach=USD) | currency | (USD implicit) | (EUR implicit) | universal |
| bank_name | bank_name | bank_name | bank_name | (n/a) | universal |
| bank_code / sort_code / routing_number | bank_code (sepa) / routing_number (ach) / sort_code (bacs) | (via account_type + bank_name) | routing_number | (n/a) | per-scheme |
| branch_code | branch_code (sepa) | (n/a) | (n/a) | (n/a) | Stripe sepa-richer |
| fingerprint | fingerprint | (n/a) | (n/a) | (n/a) | Stripe-only |
| account_type | (n/a Stripe) | account_type (savings/checking) | account_type | (n/a) | GoCardless + Braintree |
| **mandate_id** | mandate (single mandate per setup) | links_mandate (FK Mandate entity) | (n/a) | mandate_id | **GoCardless propose une entité Mandate distincte** (cf. § 13.4bis) |
| mandate_url | mandate_url | (via authorisation_url) | (n/a) | (via mandate.signature_date) | URL pour signer/visualiser le mandat |
| mandate_reference | (n/a explicit) | mandate.reference | (n/a) | mandate.mandate_reference | référence unique du mandat |
| mandate_scheme | (sepa/ach/bacs derived from kind) | mandate.scheme (sepa_core / sepa_b2b / bacs / autogiro / pad / betalingsservice / faster_payments / ...) | (n/a) | mandate.method | GoCardless-richer (16 schemes vs 4 Stripe) |
| generated_from | generated_from | (n/a) | (n/a) | (n/a) | Stripe-only chain |

**GoCardless mandate-flow distinction** (broker enrichi DOIT le capter — voir § 13.4bis ci-dessous).

### 13.4bis. `PaymentMandate` enrichi — flow GoCardless billing_request (PRODUCER amendement § 3.2)

GoCardless a une primitive distinctive : le **`billing_request`** orchestre la création coordonnée d'un Customer + CustomerBankAccount + Mandate + (optionnellement) Payment dans un flow unifié hosted, distinct du Stripe SetupIntent → PaymentMethod → Mandate (3 entités séparées).

| Field GoCardless | Description | Équivalent Stripe |
|---|---|---|
| `billing_request.id` | Aggregate root du flow | (n/a — Stripe split en SetupIntent + PaymentIntent) |
| `billing_request.mandate_request_scheme` | Scheme target (sepa_core, bacs, ach, ...) | `setup_intent.payment_method_options.{sepa_debit,us_bank_account,...}` |
| `billing_request.mandate_request_verify` | `recommended` / `minimum` / `when_available` (validation niveau) | (n/a — Stripe valide différemment per-scheme) |
| `billing_request.payment_request_amount` | Montant immediate (si flow billing+pay couplé) | `payment_intent.amount` |
| `billing_request.fallback_enabled` | Fallback sur instant_bank_pay si mandate refusé | (n/a — Stripe-different) |
| `billing_request_template.authorisation_url` | URL hosted pour customer signature | `setup_intent.next_action.redirect_to_url.url` |
| `billing_request_action.type` | `collect_customer_details` / `collect_bank_account` / `bank_authorisation` / `confirm_payer_details` / ... | (n/a — implicit Stripe) |
| `mandate.status` | `pending_customer_approval` / `pending_submission` / `submitted` / `active` / `cancelled` / `expired` / `failed` / `consumed` | `mandate.status` (active/inactive/pending/unverified — moins riche) |
| `mandate.next_possible_charge_date` | Date de prochaine charge possible (compute par GoCardless selon scheme advance notice) | (n/a Stripe — le marchand calcule) |
| `mandate.payments_require_approval` | Mode B2B SEPA où chaque charge demande approval | (n/a Stripe SEPA) |

**Recommandation broker enrichi** : ajouter à `PaymentMandate` les fields `scheme`, `status_detail` (étendu), `next_possible_charge_date`, `payments_require_approval` (extension PRODUCER). Ces fields ne sont pas dans unified.to actuel — c'est exactement le rôle du broker enrichi de les remonter.

### 13.5. `PaymentMethodLocale` — 5 patterns canoniques (iDEAL / Bancontact / Sofort / Multibanco / OXXO / Pix / Konbini / WeChat / etc.)

Plutôt que de lister chaque méthode (15+ variantes), on identifie 5 **patterns d'interaction buyer** qui couvrent la totalité. Chaque pattern a ses fields universels ; les détails per-méthode sont dans les specs vendor (Stripe `payment_method_options.{method}`, Mollie `payment.method` per-vendor docs).

| # | Pattern | Exemples | Fields universels (broker enrichi) | Source riche de référence |
|---|---|---|---|---|
| 1 | **ISSUER_CHOICE** — buyer sélectionne sa banque avant redirect | iDEAL (NL), EPS (AT), Bancontact optional, KBC/Belfius (BE) | `issuer_id`, `issuer_name`, `issuer_image_url` | Mollie `payment_method_issuer` table (Stripe expose minimal subset masqué dans UI hosted) |
| 2 | **QR_CODE_FLOW** — buyer scanne un QR code mobile | KBC (BE mobile), WeChat Pay, Pix (BR), PayNow (SG), PromptPay (TH), Swish (SE) | `qr_code_data`, `qr_code_image_url_png/svg`, `hosted_instructions_url`, `expires_at` | Stripe + Mollie ; cf. § 13.7 NextAction `qr_code_display` variants |
| 3 | **VOUCHER_REFERENCE** — buyer reçoit numéro + URL voucher imprimable | Multibanco (PT), OXXO (MX), Boleto (BR), Konbini (JP) | `reference_number`, `hosted_voucher_url`, `expires_at` | Stripe ; cf. § 13.7 NextAction `display_*_details` variants |
| 4 | **IBAN_COLLECT** — buyer fournit ou confirme un IBAN/BIC | Sofort (DE legacy déprécié), Giropay (DE), SEPA Direct Debit | `consumer_account_iban_last4`, `consumer_bic`, `consumer_name`, `transfer_reference` | Mollie ; Stripe expose `sofort.iban_last4` minimal |
| 5 | **REDIRECT_ONLY** — buyer redirige sans field collecté local | P24 (PL), Alipay, Klarna PAY_NOW | `redirect_url`, `return_url`, `expires_at` | universal ; cf. § 13.7 NextAction `redirect_to_url` |

**Primitive `PaymentMethodIssuer` (broker enrichi exposable)** : nécessaire pour Pattern 1. Mollie expose la liste des issuers via `payment_method_issuer` (id, name, image_url). Stripe ne l'expose pas via API publique pour iDEAL (masqué dans le UI hosted Stripe Checkout). Si TPB veut une UI iDEAL custom (sélection banque dans son propre frontend), le broker enrichi doit exposer cet endpoint multi-vendor — Mollie est la source.

**Pour intégration approfondie d'un méthode spécifique** : consulter spec OpenAPI du provider. Le RDD livre les patterns universels ; la spec vivante est canonique pour les fields per-méthode.

### 13.6. `PaymentMethodBnpl` — VOs Buy-Now-Pay-Later (Klarna / Afterpay-Clearpay / Affirm / Alma / Sezzle / Zip)

| BNPL method | Stripe sub-VO fields | Adyen Klarna API | Mollie | Notes |
|---|---|---|---|---|
| `KLARNA` | klarna.preferred_locale, klarna.dob (date_of_birth.day/month/year), klarna.payer_email, klarna.payer_name, klarna.shipping | adyen : `klarnaApprovalToken`, `klarnaPaymentMethod` (PAY_LATER / PAY_NOW / SLICE_IT / FINANCING) | mollie : (in payment.method=klarnapaylater / klarnasliceit / klarnapaynow) | Klarna a 4 sous-products |
| `AFTERPAY_CLEARPAY` | afterpay_clearpay.reference | (n/a Adyen) | (n/a Mollie EU — afterpay = US/AU) | US/AU only |
| `AFFIRM` | affirm.transaction_id | (n/a) | (n/a) | US only |
| `ALMA` | (n/a Stripe direct) | (n/a) | (n/a) | FR — via integrations spécifiques |

**Recommandation** : VO `PaymentBnplPlan` avec `kind` enum (PAY_LATER / SLICE_IT / FINANCING) — important UX, Stripe ne distingue pas par défaut.

### 13.7. `PaymentNextAction` — 5 catégories couvrant les 20+ variants Stripe

Référencé depuis `PaymentIntent.next_action`. Stripe `payment_intent.next_action.type` discriminator (~20 variants `2026-04-22.dahlia`, en croissance constante avec l'ajout de méthodes locales). Cross-vendor : Adyen 3DS challenge, Braintree threeDSecureInfo, Mollie redirect_url per-method, GoCardless billing_request authorisation_url.

Au lieu de lister chaque variant (rapidement obsolete avec l'évolution Stripe), on identifie 5 **catégories d'action** qui couvrent la totalité. Le frontend gère ces 5 catégories ; le détail per-variant est lu dans `provider_specific` JSON ou via spec live.

| # | Catégorie | Variants Stripe couverts | Fields universels | Cross-vendor |
|---|---|---|---|---|
| 1 | **REDIRECT_TO_URL** | `redirect_to_url`, `affirm_handle_redirect`, `klarna_handle_redirect`, `afterpay_clearpay_handle_redirect`, `cashapp_handle_redirect_or_display_qr_code` (qr fallback), `swish_handle_redirect_or_display_qr_code` (qr fallback), `alipay_handle_redirect` | `redirect_url`, `return_url`, `expires_at` | Adyen `redirect.url`, Mollie `_links.checkout.href`, GoCardless `billing_request_template.authorisation_url` |
| 2 | **SDK_TRIGGER** (3DS / wallet challenge frontend) | `use_stripe_sdk` | flag `requires_sdk=true`, `client_secret` | Adyen Drop-in, Braintree Drop-in |
| 3 | **QR_CODE_DISPLAY** | `wechat_pay_display_qr_code`, `pix_display_qr_code`, `paynow_display_qr_code`, `promptpay_display_qr_code` | `qr_code_data`, `qr_code_image_url_png`, `qr_code_image_url_svg`, `hosted_instructions_url`, `expires_at` | Adyen QR, Mollie KBC qr_code |
| 4 | **VOUCHER_DISPLAY** | `display_oxxo_details`, `display_boleto_details`, `multibanco_display_details`, `konbini_display_details` | `reference_number`, `hosted_voucher_url`, `expires_at`, `pdf_url` | Mollie checkout PDF link |
| 5 | **VERIFICATION** (microdeposits / async card) | `verify_with_microdeposits`, `card_await_notification` | `arrival_date`, `hosted_verification_url`, `microdeposit_type` | Plaid integration, GoCardless `billing_request_action.type=collect_bank_account` |

**VO TPB unifié `PaymentNextAction`** :

```
PaymentNextAction:
  kind: enum (REDIRECT | SDK | QR | VOUCHER | VERIFY)
  redirect_url: str?
  return_url: str?
  qr_code_data: str?
  qr_code_image_url: str?
  hosted_instructions_url: str?
  voucher_reference: str?
  voucher_url: str?
  expires_at: datetime?
  provider_specific: json?  // pour les fields per-variant Stripe-only / vendor-only
```

Couvre 80% des cas universellement. Les 20% provider-specific (ex: Konbini split par seicomart/lawson/family_mart, Wechat native_url iOS/Android) vivent en `provider_specific` JSON, lisible mais marqué fragile (peut break à un changement de provider).

### 13.8. `ChargePaymentMethodDetails` — 5 groupes thématiques post-charge

Référencé depuis `Charge.payment_method_details`. Stripe `charge.payment_method_details.type` discriminator (idem method variants) avec données enrichies post-transaction. **Section critique pour intégration en profondeur** (debug processor declines, AVS/CVC matching, fraud forensics, 3DS compliance EU PSD2).

5 groupes thématiques regroupent ~25 fields cross-vendor :

| Groupe | Fields universels | Stripe source | Braintree | Adyen reports |
|---|---|---|---|---|
| **1. Network identifiers** (chain refund matching) | `network_transaction_id`, `processor_authorization_code` | `network_transaction_id`, `outcome.network_advice_code` | `network_transaction_id`, `processor_authorization_code` | `acquirer_reference`, `auth_code` |
| **2. Processor response** (debug declines) | `response_code`, `response_text`, `settlement_response_code` | `outcome.network_advice_code/network_decline_code`, `outcome.reason` | `processor_response_code/text`, `processor_settlement_response_code` | `refusal_code`, `refusal_reason`, settlement modification |
| **3. 3DS authentication** (EU PSD2 SCA) | `version` (v1/v2.1/v2.2), `authenticated_response_status` (Y/N/U/A/R), `eci`, `cavv`, `exemption_indicator` (low_value/trusted_beneficiary/secure_corporate/TRA), `challenged` (frictionless vs challenge) | `three_d_secure.{version,authenticated_response_status,electronic_commerce_indicator,transaction_id,exemption_indicator,challenged}` | `three_d_secure_info_*` | `threedsecure_authentication_report.*` + `threedsecure_conversion_report.challenge_displayed` |
| **4. Risk signals** (fraud) | `risk_score`, `risk_level` (normal/elevated/highest/not_assessed), `seller_message`, `network_token_used` | `outcome.{risk_score,risk_level,seller_message}`, `network_token.used` | `risk_data_{decision,id}`, `processed_with_network_token` | `received_payments_report.risk_score` (banded) |
| **5. Amount breakdown** (partial captures, refunds, settlement currency) | `amount_authorized`, `amount_captured`, `amount_refunded`, `presentment_currency`, `presentment_amount`, `failure_code`, `failure_message` | `amount_captured`, `amount_refunded`, `presentment_details.{currency,amount}`, `failure_code/message` | `authorized_amount`, `refunded_amount`, `settlement_currency/amount`, `gateway_rejection_reason`, `gateway_response_text` | settlement currency, refusal_code_raw |

**Recommandation broker enrichi** : ce VO est le hot-path pour debug declines / chargeback prevention / fraud analysis cross-vendor. Les 5 groupes DOIVENT être absorbés en PRODUCER. Pour le détail field-by-field per-vendor, consulter spec OpenAPI live (Stripe `charge.payment_method_details`, Braintree `transaction`, Adyen reports schema).

### 13.9. `PaymentDisputeEvidence` — 7 catégories de defense chargeback

Stripe `dispute.evidence` est l'entité la plus riche pour soumettre une defense de chargeback (~40 fields total). Cross-vendor : Square `dispute_evidence` plus simple (file-based), Braintree custom API (text+files), Adyen `dispute_report.evidence` (portal-only).

7 catégories de defense (chacune avec 2-5 fields représentatifs ; liste complète dans spec3.json `dispute.evidence`) :

1. **Customer profile** — `customer_name`, `customer_email_address`, `customer_purchase_ip`, `customer_signature` (file).
2. **Product/service** — `product_description`, `service_date`, `service_documentation` (file), policies (`cancellation_policy`, `refund_policy`) + disclosure + rebuttal.
3. **Shipping** — `shipping_address`, `shipping_carrier`, `shipping_date`, `shipping_documentation`, `shipping_tracking_number`.
4. **Receipt / billing** — `receipt` (file), `billing_address`.
5. **Customer communication** — `customer_communication` (file : emails, chat logs).
6. **Access activity / duplicate** — `access_activity_log` (digital products, IP/timestamp), `duplicate_charge_documentation` + explanation + id.
7. **3DS / compliance** — `enhanced_evidence_visa_compelling_evidence_3` (Visa CE3.0 : disputed_transaction_indicator, prior_undisputed_transactions[]), `enhanced_evidence_visa_compliance.fee_acknowledged`. Critique pour win-rate sur disputes carte.

**Misc fallback** : `uncategorized_file`, `uncategorized_text` pour les cas non-standardisés.

**Recommandation broker enrichi** : exposer les 7 catégories en VO unifié `PaymentDisputeEvidence` avec champs optionnels per-catégorie + `provider_specific` JSON pour Visa CE3.0 / Mastercard Compelling Evidence rules. Critique pour piloter Stripe en profondeur sans perte de richesse.

Cross-vendor : Square expose `dispute_evidence_filename`, `dispute_evidence_filetype`, `evidence_type` (texte ou file). Braintree custom API permet un text + N files. Pas de richesse Visa CE3.0 hors Stripe.

**Recommandation** : broker enrichi expose **toutes** les ~40 catégories en VO unifié `PaymentDisputeEvidence` avec champs optionnels per-category + `provider_specific` JSON pour Visa CE3.0 / Mastercard Compelling Evidence rules. Critique pour le flow dispute-defense — sans ça, un consumer ne peut pas piloter Stripe en profondeur.

### 13.10. `PaymentBalanceTransaction` reporting fees breakdown — VO post-settlement

Stripe `balance_transaction.fee_details[]` (Stripe), Mollie `balance_transaction.deduction_*` (commission/fee/repayment/reservation séparés), Adyen `payments_accounting_report` + `non_transactional_scheme_fees_report` (fees per scheme : interchange, scheme_fee, processing_fee, fx_fee, ...).

| Field | Stripe `fee_details[].type` | Mollie `balance_transaction.deduction_*` | Adyen `non_transactional_scheme_fees_report` |
|---|---|---|---|
| `STRIPE_FEE` / processing_fee | type=stripe_fee, amount, currency | deduction_fee_currency/value | (via processing_fee column) |
| `INTERCHANGE` | (inclus dans stripe_fee, breakdown via Reporting API) | (n/a explicit) | scheme_fee + interchange_fee separate |
| `SCHEME_FEE` | (idem inclus) | (n/a) | scheme_fee column |
| `FX_FEE` | type=stripe_fx_fee | (via deductions) | fx_fee, exchange_rate |
| `TAX_ON_FEES` | type=tax_fee | deduction_repayment_currency/value (VAT on fees) | tax_fee |
| `APPLICATION_FEE` | type=application_fee | (n/a — Mollie uses application_fee top-level) | platform_margins_report |
| `RESERVE` | (via reserved_funds type) | deduction_reservation_currency/value | (n/a explicit) |
| `NETWORK_COST` | type=network_cost | (n/a) | scheme_fees_report |

**Recommandation broker enrichi** : VO `PaymentBalanceFeeBreakdown` exposant chaque `kind` enum + amount + currency, permettant FinOps cross-vendor (Stripe vs Adyen vs Mollie cost analysis).

---

## 14. Ratification post-refocus 2026-05-08 — résumée

> Section originale (~65 lignes, 4 sous-sections détaillant la ratification cross-vendor coverage 7 providers + audit Stripe-promues + test cohérence universaliste + critères de succès du plan refocus) **fusionnée in-place 2026-05-08 dans les sections cibles** :
>
> - § 14.1 Cross-vendor coverage table 7 providers → **§ 4 Cross-reference promu** (remplace l'ancien tableau 5-providers)
> - § 14.2 Audit entités Stripe-promues (test rigoureux 3 ERDs) → § 10.3 (chaque ligne a un statut)
> - § 14.3 Test cohérence universaliste (switch Stripe→Adyen / +GoCardless / +Mollie) → § 12.6 (table cohérence universaliste enrichie)
> - § 14.4 Critères de succès plan 2026-05-08 → footer changelog (1 ligne par critère)
>
> Trace consolidée dans le **footer changelog** en fin de fichier.

---

## Changelog — historique des décisions

| Date | Décision / Évolution | Ref |
|---|---|---|
| 2026-05-07 | Initial RDD livré (CONSUMER unified.to + PRODUCER cross-vendor + ENGINE cadré) | plan source RDD |
| 2026-05-07 | Stripe deep-dive ajouté — 1385 schemas, 414 paths, ~50 entités top-level promues PRODUCER | concern user "1385 schemas" |
| 2026-05-07 | Property counts vérifiés exhaustivement (54/54 ✓) ; webhook events 255 exact (236 payment-domain) ; sub-products counts corrigés (Issuing 9 vs 6, Treasury 11 vs 7, Tax engine 7 vs 4, Radar 4 vs 3, FinancialConnections 5 vs 2, Terminal 6 vs 3) | repasse vérification |
| 2026-05-07 | Audit frontières § 12 — slim down PaymentCustomer (15 fields cross-cutting retirés vers `crm.CrmContact` via FK) | concern user "package_dimensions n'a rien à foutre dans Payment" |
| 2026-05-07 | Doctrine universaliste § 12.7 — Commerce master du catalog (CommerceItem + CommercePrice). Slim down PaymentProduct/PaymentPrice à thin mirror ~11 fields chacun (FK NOT NULL + sync metadata) | concern user "asymétrie produit physique vs SaaS" |
| 2026-05-07 | Champs catalog Stripe Product migrés vers `commerce.CommerceItem` (statement_descriptor, unit_label, tax_code, marketing_url, default_price_id, marketing_features, package_dimensions_*) ; nouvelle entité `commerce.CommercePrice` § 3.23 (21/21 props Stripe Price) | doctrine universaliste |
| 2026-05-07 | Undo TaxRate reclasse — `payment.PaymentTaxRate` est owner Payment (pas mirror Accounting). Idem TaxId/TaxCode. Schéma riche conservé. Accounting consume via FK `AccountingJournalEntry.payment_tax_rate_id` | concern user "TaxRate me paraît très pertinent à laisser dans Payment" |
| 2026-05-08 | Re-framing § 10 — titre `Stripe coverage profonde — provider leader sans hégémonie`. Coefficient ×3 retiré. Définition rigoureuse 3 ERDs ajoutée en § 1 (CONSUMER unified.to / PRODUCER broker enrichi / ENGINE moteur custom hors skill) | concern user "stripe is the GOAT m'a éloigné du but → faire un ERD qui s'intègre à l'écosystème" |
| 2026-05-08 | § 13 PRODUCER VOs polymorphes dépliés cross-vendor — 11 sous-VOs (Card, Wallet, Networks, BankAccount, MandateGoCardless, LocaleEU, Bnpl, NextAction, ChargePaymentMethodDetails, DisputeEvidence, FeeBreakdown) | profondeur intégration multi-provider |
| 2026-05-08 | Scrapes ajoutés : GoCardless (24 tables, mandate-flow profond — `billing_request` orchestration distincte du Stripe SetupIntent) + Mollie (23 tables, locales EU rich avec `payment_method_issuer`). 7 providers benchmarkés (vs 5 pré-refocus) | multi-provider effective |
| 2026-05-08 | Consolidation pragmatique — § 13 patterns/groupes au lieu de listes exhaustives (5 patterns Locale EU, 5 catégories NextAction, 5 groupes ChargePaymentMethodDetails, 7 catégories DisputeEvidence). § 11 corrigendum + § 12.2bis undo + § 14 ratification fusionnés in-place dans sections cibles. § 13.11 récap layers retiré (redondant avec § 1). | concern user "trop loin à cause densité Stripe" |
| 2026-05-08 | Skeleton script `reconcile_projections.py` mis à jour : reconciler `tax_rate_mirror` retiré (obsolete depuis undo) ; ajout `reconcile_price_commerce` pour la projection PaymentPrice ↔ CommercePrice | cleanup script |

**Critères de succès plan refocus 2026-05-08 — vérification finale** :
1. ✅ Profondeur Stripe (PRODUCER) sans scroller spec3.json — § 13 livre 11 VOs cross-vendor par patterns
2. ✅ Multi-provider (Adyen / GoCardless / Mollie mappés en parallèle) — 7 providers benchmarkés
3. ✅ Pas Stripe-shaped — re-framing § 10 + doctrine § 12.7 (Commerce master) tiennent
4. ✅ Séparation 3 ERDs claire — § 1 définition rigoureuse, aucune entité PRODUCER ne contient de logique custom, aucune fuite ENGINE en broker

**Critères de succès plan consolidation 2026-05-08 (ce plan-ci)** :
1. ✅ Lisibilité séquentielle — palimpseste consolidé, sections § 11/§ 12.2bis/§ 14 réduites à des stubs courts qui pointent vers le changelog
2. ✅ Pas de redondance doctrinale — définition 3 ERDs en § 1 uniquement (§ 13.11 supprimé)
3. ✅ § 13 = patterns + exemples + ref spec, pas copy-paste exhaustif
4. ✅ Trace audit préservée en footer changelog

**Stats consolidation** : 2143 → ~1955 lignes. Réduction modeste (-9%) car la plupart des amendements 2026-05-07/08 étaient déjà ciblés sémantiquement, la consolidation a surtout retiré la duplication doctrinale et pragmatisé les listes Stripe-exhaustives. Le RDD reste dense mais lisible séquentiellement.
