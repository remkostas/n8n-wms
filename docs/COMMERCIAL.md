# Commercial conclusion

The technical question had a clear answer (it works). The commercial question had one too: it doesn't work as a product, and the reasons are more interesting than the benchmark.

> Not legal advice. The licence readings below come from n8n's own LICENSE.md, its help-center licence article (revised 6 October 2026) and its Community license FAQ, quoted verbatim. This page was last checked against them on 23 December 2026, and its licence conclusion changed then. Anyone planning to sell work built this way should confirm their own case with n8n directly.

## 1. The licence limits the shape, but doesn't decide the question

n8n is released under the **Sustainable Use License**, not an OSI open-source licence:

> "You may use or modify the software only for **your own internal business purposes** or for non-commercial or personal use."

> "You may distribute the software or provide it to others **only if you do so free of charge for non-commercial purposes**."

n8n's help-center article on which licence you need (last updated 6 October 2026) draws the line at who builds the workflows:

> "If only you or people in your organization create or edit workflows, you can use the Community edition for free."

> "This includes building and running workflows for your clients on your own instance, charging them for that work, and letting them connect their own accounts."

> "You need a commercial license if people outside your organization can build or configure workflows."

> "You install and manage n8n on a client's own server: allowed, as long as you don't also host it for them."

> "You also need one to host n8n as a service, to white-label it, or to use features that require a license key."

The article also says: "We can't confirm from this help desk whether your specific use case is allowed." Questions about a specific case go to license@n8n.io.

### I first read this too strictly

My first version of this page (July 2026) said the licence ruled the product out. At that time the help-center article said: "If you intend to host and manage your clients' workflows and credentials within your own internal n8n instance, an Enterprise license would be required." The October revision dropped that, and n8n's [Community license FAQ](https://docs.n8n.io/n8n-community-license/community-license/license-faq) goes further. It lists this as allowed:

> "Use n8n behind the scenes in your own product, where users can use and trigger the automations you built, and even connect their own accounts to them."

The test it applies is who controls the workflow logic, not whether money changes hands:

> "Triggering or executing pre-built workflows via API or webhooks is fine."

It is more careful about n8n running at the customer's site as part of something you sell:

> "This is permissible, but it may sit in gray territory. Shipping n8n to your customers as part of a paid product comes with extra conditions under the license, and once the customer has local access, it's hard to guarantee they can't build workflows."

The licence text itself hasn't changed. What changed is n8n's published reading of it, and my reading with it.

One detail matters for this build. The FAQ's example of n8n inside a product assumes that "only your backend communicates with n8n". Here the operator's browser calls n8n's webhooks directly. The webhook sentence above suggests that's fine, but it's the question I'd put to n8n first.

Mapped onto the ways this could be sold:

| Shape | Status |
|---|---|
| A company runs n8n Community for its own warehouse | ✅ Internal business use |
| A consultant installs and manages n8n on the company's own server | ✅ Allowed, as long as the consultant doesn't also host it for them |
| The consultant delivers their own schema and workflows onto that instance | ✅ Allowed: building workflows for a client is explicitly covered |
| The consultant runs the WMS on their own instance, and the warehouse only uses the terminal | ✅ Allowed by the FAQ, as long as the warehouse can't build or change workflows. Confirm the direct webhook access described above. |
| An appliance or image containing n8n, installed at the customer as part of a paid product | ⚠️ Gray territory in n8n's own words: extra conditions apply. Confirm with n8n before launch. |
| The customer's own people build or change workflows on an instance the consultant runs | ❌ Not under the Community licence: needs a commercial (Enterprise) one |
| n8n itself, white-labelled and offered as is | ❌ Not under the Community licence: needs a commercial one |

**The licence shapes the product; it doesn't rule it out.** A hosted WMS whose customers only use the terminal looks possible. A boxed one needs n8n's agreement. "Customers can adapt the workflows themselves", which was half of the original pitch, needs a commercial licence.

Community Edition is technically enough for an SME. Workflows and executions are unlimited, queue mode is included (so the measured ~50 executions/s ceiling is a default, not a hard cap), and warehouse operators never log in to n8n at all. They only hit webhooks from a browser, so Community Edition's lack of user roles never affects them.

## 2. The market already has a free answer

| Option | Self-hosted | Cost | Maturity |
|---|---|---|---|
| **ERPNext** (Stock) | Yes | Free | Mature, multi-warehouse, bin-level, batch/serial, barcode, real community |
| **Odoo** Inventory | Yes (Community) | Paid for the full suite | Mature, strong reporting; the barcode scanning app is not in the Community edition |
| **OpenBoxes** | Yes | Free | Established in health and NGO logistics |
| **openWMS.org** | Yes | Free | API-first, for building a custom logistics layer; some components are private |
| **This project** | Yes | n/a | Two flows, one developer, no community |

ERPNext alone delivers every headline benefit I had listed for this idea: affordable, self-hosted, customisable, no lock-in and barcode-driven, with years of hardening behind it.

The one thing an n8n build genuinely does better is **integration reach**: hundreds of connectors turn a bespoke ERP, carrier or marketplace hook-up into hours of work instead of a custom module. That's a real advantage, but it argues for *n8n next to a real WMS*, not n8n *as* the WMS.

## 3. Why not build an independent WMS instead?

Technology isn't the constraint; the build shows the domain model, the transactional discipline and the operator UX are all achievable. The constraint is the economics of mission-critical, on-premise software sold to small and mid-sized companies:

- **Support is effectively 24/7.** When the WMS is down, the warehouse stops. It's the first question every serious buyer asks, and one person can't credibly answer it.
- **Sales cycles are long.** References, site visits, procurement, security questionnaires and, in Germany, works-council consultation.
- **The integration surface never shrinks.** Every customer has a different ERP, carrier, marketplace, label printer and scanner. This is where WMS projects actually fail.
- **The market is crowded at every tier**, from free (ERPNext, Odoo Community) to enterprise (SAP EWM, Manhattan, Blue Yonder).

The sensible route into software from here is the usual one: do the work as services, notice what gets built every single time, and productise only that. That's a decision to make after several paid implementations, not before the first.

## 4. Where that leaves it

- **As a product:** no. The licence would allow some versions of it, but the free incumbents are better, customising it means writing SQL, and one person can't support a system that stops a warehouse when it's down.
- **As a service on the customer's own n8n:** permitted and technically sound. The economics depend on reuse across several implementations; one-off, it doesn't beat ordinary consulting.
- **As a service on your own instance:** allowed by n8n's FAQ, as long as the warehouse only uses the terminal. It has the same support problem as a product.
- **As evidence:** this is what it's actually for. It shows n8n *can* serve fast, correct, stateful UI, where exactly it stops being the right tool, and how to test the difference.

### Sources

- [n8n Sustainable Use License (LICENSE.md)](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)
- [n8n Help Center: which license do I need for my use case?](https://support.n8n.io/article/can-i-use-your-license-for-my-use-case) (last updated 6 October 2026; quotes checked again 23 December 2026)
- [n8n Community license FAQ](https://docs.n8n.io/n8n-community-license/community-license/license-faq) (checked 23 December 2026)
- [ERPNext warehouse management review (ERP Research)](https://www.erpresearch.com/erp/erpnext/warehouse-management)
