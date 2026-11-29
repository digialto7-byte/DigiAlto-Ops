# Received e-invoices into the app: research

Internal research note (English). Client: `osteria-dei-rossi`. Date: 2026-11-29.
Question: how can supplier FatturaPA XML reach the app automatically when suppliers send to the
accountant's codice destinatario?

Note: two vendor sites (console.openapi.com, dirittobancario.it) were blocked by this session's
network, so some points rely on search snippets and are marked.

## 1. Agenzia delle Entrate (Fatture e Corrispettivi / cassetto fiscale)

- **Everything lands there.** Once the VAT holder has joined the free "servizio di consultazione e
  acquisizione delle fatture elettroniche", the portal shows all invoices issued and received
  through SdI, whatever channel delivered them. Undelivered invoices also wait in the buyer's
  reserved area [S1][S2]. The codice destinatario the supplier used does not matter for the copy
  there.
- **No public API for invoices.** Access is through the portal (SPID/CIE/Fisconline) or, for
  intermediaries, the Entratel "servizi massivi" bulk download (signed XML requests, type FATT)
  [S3]. In July 2026 the Agenzia launched REST "servizi di interoperabilità" (Provv. 6 July 2026),
  but the only live service is bulk download of the Certificazioni Uniche. Invoices via that API:
  **not yet** [unverified] [S4][S5].
- **Delega.** The service "consultazione e acquisizione delle fatture elettroniche o dei loro
  duplicati informatici" can only be delegated to intermediaries (accountants, accredited
  providers). It now sits inside the "delega unica" (Provv. 2 Oct 2024), with at most two
  intermediaries per service [unverified: the limit of two] [S6][S7].
- **Registered address.** The restaurant can register one codice destinatario or PEC on the portal.
  Secondary sources say SdI then delivers there, ahead of what the supplier typed [unverified:
  exact wording not checked in the provvedimento] [S8][S9].

## 2. Providers with a developer API

| Provider | How received invoices arrive | API / events | Indicative price | What the venue signs |
|---|---|---|---|---|
| **A-Cube** | Daily automatic download from the cassetto fiscale; also SFTP delivery | REST (JWT); "supplier-invoice" webhook event [unverified: from a third-party MCP listing] | Per transaction, no public figures | Fisconline credentials, or an appointee, or a delega unica to A-Cube (an accredited intermediario fiscale) [S10][S11] |
| **Invoicetronic** | Through its own channel, once the venue's address is set on the AdE portal | REST + SDKs; `receive.add` webhook, signed, retried for ~45 h | Prepaid credits from €0.10 down to €0.02 per transaction; webhooks free; free sandbox [S12] | Register Invoicetronic's code on the AdE portal; no cassetto route found |
| **Openapi.it (SDI API)** | Its own codice destinatario; "supplier_invoice_imports" endpoint | REST; webhook notifications | "From €0.02 + VAT" (seems to be the sending price) [unverified for receiving] | Register its code (snippet says PIC7CPS) [unverified] [S13][S14] |
| **Fatture in Cloud** (TeamSystem) | Its code M5UXCR1 | REST v2; `received_documents.e_invoices.receive` webhook (CloudEvents) | Monthly plans; API in paid plans [unverified price] | Register M5UXCR1; it is a full invoicing app, not plain infrastructure [S15][S16] |
| **Aruba Fatturazione Elettronica** | Its code KRRH6B9 | REST, `invoice/in/findByUsername` (polling, no webhook found) | A few tens of € a year for the web plans; API price unknown [unverified] [S17][S18] | Register KRRH6B9 |

## 3. Accountant-side forwarding

- **TeamSystem Digital Box:** the client can view and download their issued and received invoices
  as PDF. No automatic forward or client API was found [S19].
- **Zucchetti Digital Hub:** handles reception and sharing with the Zucchetti accountant. No outbound
  copy to the client found [S20].
- **Fatture in Cloud:** the reverse model. The client owns the account and the accountant is invited
  in free, with chosen permissions [S21].
- **Danea Easyfatt:** nothing found [unverified].
- Conclusion: we cannot rely on the accountant's software to push XML to us. At best the client
  gets a portal view.

## 4. Moving the codice destinatario to a provider, with copies to the accountant

Pros: real-time webhook, original XML, no daily lag, one integration for all venues.
Cons: the accountant's routine changes. They lose direct delivery into their software and must
pull the files, either from their own cassetto delega, from a shared login, or by import.
The address registered on the portal must be changed (and the QR code regenerated), and suppliers
may need telling. If the provider is down, invoices still wait in the cassetto.
Mitigation: the accountant keeps the cassetto delega, so they still see every invoice. Ask them first.

## 5. Recommendation

- **Now (1 venue):** use **cassetto acquisition** (A-Cube type). The supplier and accountant flow
  stays the same. The venue gives a delega or appointment to the provider, and the app ingests the
  XML from a webhook or a daily pull. A lag of up to one day is fine for stock and prices.
  Fallback: the owner uploads XML/PDF manually (already in our extraction design).
- **Later (many venues):** keep the same provider. It is multi-tenant by VAT number, and onboarding
  is one delega per tenant. Offer an "own code" option (Invoicetronic/Openapi) to venues whose
  accountant agrees, for real-time intake.
- **Before deciding:** get written quotes and contract terms from A-Cube and Invoicetronic. Confirm
  that invoices are not available through the AdE API, and ask the Osteria's accountant whether
  they already use one of their two delega slots.

## Sources (accessed 2026-11-29)

- S1 https://www.agenziaentrate.gov.it/portale/documents/20143/287582/Tutte+le+faq+%28aggiornate+al+20+novembre%29.pdf/2b8dfc12-3087-259c-63f5-bd59b2a0b5d7
- S2 https://www.mypos.com/it-it/codice-destinatario-sdi
- S3 https://www.agenziaentrate.gov.it/portale/documents/20143/4845817/Servizi_Massivi_Specifiche_Tecniche_v1.3.pdf/9c2513a0-88f3-fa95-f871-c1a41ed7fe28
- S4 https://www.ipsoa.it/documents/quotidiano/2026/07/23/scarico-massivo-certificazioni-uniche-prende-via-servizio-api
- S5 https://www.fiscal-focus.it/quotidiano/il-quotidiano/articoli-fisco/cassetto-fiscale-dati-scaricabili-anche-in-modalita-massiva-tramite-api,3,186330
- S6 https://www.assolombarda.it/servizi/fisco/informazioni/conferimento-della-delega-agli-intermediari-per-l-utilizzo-dei-servizi-della-fattura-elettronica
- S7 https://dirittobancario.it/wp-content/uploads/2024/10/Provvedimento-AE-n.-0375356_2024.pdf (blocked; snippet only)
- S8 https://fiscomania.com/codice-destinatario/
- S9 https://www.agendadigitale.eu/documenti/esperto-risponde/fattura-elettronica-ecco-perche-e-utile-registrare-sul-sito-ade-il-codice-destinatario/
- S10 https://docs.acubeapi.com/documentation/italy/gov-it/cassetto-fiscale/overview
- S11 https://www.pkgstats.com/pkg:mcp-server-acube
- S12 https://invoicetronic.com/en/pricing/ and https://invoicetronic.com/en/docs/webhooks/
- S13 https://openapi.com/products/italian-electronic-invoicing
- S14 https://console.openapi.com/apis/sdi/documentation (blocked; snippet only)
- S15 https://developers.fattureincloud.it/docs/guides/pending-documents/
- S16 https://www.fattureincloud.it/glossario/fatturazione-elettronica/codice-destinatario/
- S17 https://fatturazioneelettronica.aruba.it/apidoc/docs_EN.html
- S18 https://www.fastweb.it/fastweb-plus/digital-magazine/fatturazione-elettronica-di-aruba-come-funziona/
- S19 https://www.teamsystem.com/commercialisti/teamsystem-digital-box/
- S20 https://zucchetti.it/it/dms/zucchetti-it/aziende/obblighi-normativi/digital-hub/brochure_digital_hub.pdf
- S21 https://www.fattureincloud.it/software-fatturazione/commercialista-connesso/
