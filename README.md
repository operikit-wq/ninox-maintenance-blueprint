# OperiKit | Ninox maintenance database blueprint
**Esempio gratuito / Free example**

Progetto dimostrativo di un registro manutenzione per PMI, impianti e tecnici. I file CSV contengono esclusivamente dati fittizi. Non è un database Ninox pronto all'importazione: è un modello da configurare e adattare al proprio processo.

A demonstration blueprint for a maintenance register. All CSV records are fictional. This is not a ready-made Ninox database; configure the tables, field types and references manually.

## Struttura / Structure

| Tabella / Table | Chiave testuale | Funzione / Purpose |
| --- | --- | --- |
| Assets | AssetCode | Anagrafica impianti / asset master data |
| MaintenancePlans | PlanCode | Piano e scadenza / plan and due date |
| WorkOrders | WorkOrderCode | Interventi e stato / work order and status |

Relazioni da impostare in Ninox: MaintenancePlans → Assets, WorkOrders → MaintenancePlans. Il codice impianto nei piani e il codice piano negli ordini sono identificativi testuali di importazione: non rappresentano automaticamente campi relation. Verificare che ogni codice abbia un solo record padre, creare le relazioni e collegare manualmente i pochi record demo. In un progetto reale definire ruoli, permessi, audit, backup e test.

Configure in Ninox: MaintenancePlans → Assets, WorkOrders → MaintenancePlans. The codes in the CSV files are textual import keys, not live relation fields. Check uniqueness and parent records, then explicitly establish the references. For production design, define permissions, roles, audit trail, backups and testing.

## Segnalazioni utili / Useful views
- Piani con prossima scadenza entro 30 giorni e piani scaduti da gestire. / Plans due in the next 30 days and overdue plans.
- Ordini aperti per tecnico e impianto. / Open work orders by technician and asset.
- Storico interventi completati; conservare data effettiva, esito e note. / Completed work history; retain actual date, result and notes.
- KPI: interventi completati su ordini pianificati nel periodo, con denominatore dichiarato. / Completed orders as a share of scheduled orders over the same period.

Le scadenze di esempio sono fittizie (2027), non raccomandazioni di manutenzione. Frequenze e criteri devono derivare da manuali, obblighi applicabili e requisiti del cliente. Non usare la demo per attività di sicurezza o decisioni operative.

Example due dates are fictional (2027), not maintenance recommendations. Intervals and criteria must come from manufacturer instructions, applicable requirements and customer needs. Do not rely on the demo for safety-related or operational decisions.

## Servizi su misura / Custom development
- Ninox consultation (€49): https://payhip.com/b/57KY3
- Scripts and automations (€99): https://payhip.com/b/tFUf8
- Custom database development (€299): https://payhip.com/b/61i24
- API and integrations (€499): https://payhip.com/b/R1Sdk

OperiKit è un fornitore indipendente. I prezzi rinviano alle rispettive schede per i dettagli e il perimetro del servizio. / OperiKit is an independent provider. See each service page for scope and details.

## Uso dei dati demo / Using the sample files

Aprire i tre CSV e configurare le tabelle Ninox prima dell'importazione dei dati. Importare nell'ordine Assets, MaintenancePlans e WorkOrders. Selezionare correttamente i tipi dei campi (testo e data), verificare i formati data ISO e applicare i riferimenti tra le tabelle. Non importare i record dimostrativi in un database di produzione.

Open the three CSV files and configure the target Ninox tables before importing the records. Import Assets, MaintenancePlans and WorkOrders in that order. Select appropriate text and date field types, verify ISO-formatted date values, and establish table references. Do not import demonstration records into a production database.

[OperiKit – Ninox Solutions](https://payhip.com/OperiKit/collection/ninox-solutions)
