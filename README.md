
# 🍅 FoodTechAssistant — Food Science SaaS Platform

> **Automating food science calculations for small producers, consultants, and labs.**
> Starting with tomato paste, expanding to ketchup, jam, juice concentrates, and more.

---

## 🚀 Vision
FoodTechAssistant helps small and medium food producers turn **raw materials into compliant, profitable, high‑quality products**. 

It combines:
- **Scientific calculations** (Brix, TSS, yield, additive requirements)
- **Compliance rules** (KEBS, Codex, FDA)
- **Batch history and QC tracking**
- **Predictive analytics** to optimize costs and yields
- **Freemium model** to grow from a free calculator to a full production suite

We want to go **from zero → one**, creating a modern, lightweight alternative to heavy enterprise systems like SAP or NutraSoft.

---

## 🥫 Core Use Cases
| Use Case               | MVP (Tomato Paste) | V1 (Multi-Product) | V2 (Analytics & ML) |
|-----------------------|--------------------|-------------------|---------------------|
| Calculate required solids to reach target Brix | ✅ | ✅ | ✅ |
| Suggest additive quantities (tomato powder, sugar, etc.) | ✅ | ✅ | ✅ |
| Save batches & export PDFs | ✅ | ✅ | ✅ |
| Multi-product support (ketchup, jam, juice) | ❌ | ✅ | ✅ |
| KEBS/Codex compliance checks | ❌ | ✅ | ✅ |
| Predictive yield optimization | ❌ | ❌ | ✅ |
| Payment/freemium subscription | ❌ | ✅ | ✅ |
| REST API for integrations | ❌ | ✅ | ✅ |

---

## 👥 Target Users
- **Food Technologists & QA Managers** — fast compliance checks, batch calculations.
- **Small Producers** — clear formulas, less waste, better cost control.
- **Consultants** — client reporting and documentation.
- **Students & Training Programs** — safe environment to learn applied food science.

---

## 🧪 Food Science Requirements
Each product type must have clearly defined specifications:

| Parameter             | Tomato Paste | Ketchup | Jam |
|----------------------|--------------|---------|-----|
| Initial Brix Range   | 4–6% | 5–8% | 6–10% |
| Target Brix Range    | 24–36% | 28–32% | 65–68% |
| Typical pH Target    | 3.7 | 3.5–3.8 | 3.0 |
| Allowed Additives (Example) | Tomato powder, sugar | Sugar, vinegar, salt | Sugar, pectin |

Food scientists must provide:
- KEBS/Codex references for each product type
- Lab testing protocols (TSS, pH, microbial)
- Regulatory max limits for preservatives, sweeteners, colors
- SOP templates for production and QC

---

## 🏗 Technical Architecture

### **Frontend**
- React + TailwindCSS (mobile-first)
- State management: Redux or Zustand
- PDF export: jsPDF or React-PDF

### **Backend**
- Node.js + Express (or Fastify)
- Calculation engine as separate module
- REST API with Swagger/OpenAPI

### **Database**
- PostgreSQL (Supabase / Render Postgres)
- Entities: Users, Organizations, ProductTypes, Additives, Batches, QCResults

### **Hosting**
- Frontend: Vercel / Netlify
- Backend: Render / Railway / Heroku
- DB: Supabase / AWS RDS

### **DevOps**
- Docker for local development
- GitHub Actions for CI/CD
- Sentry for error monitoring

---

## 🧮 Core Calculations

**Example Formula (Tomato Paste):**
```
required_solids = final_weight * (target_brix / 100)
available_solids = raw_weight * (initial_brix / 100)
extra_solids = max(0, required_solids - available_solids)
additive_mass = extra_solids / additive_solids_fraction
```

Example: 15 kg tomatoes, 5% initial Brix → target 29% final Brix → 5 kg final paste.

```
required_solids = 5 * 0.29 = 1.45 kg
available_solids = 15 * 0.05 = 0.75 kg
extra_solids = 0.70 kg
If tomato powder is 95% solids → additive_mass = 0.737 kg
```

---

## 📊 Data Model
| Table         | Key Fields |
|---------------|------------|
| **Users**     | id, name, email, role, org_id |
| **Organizations** | id, name, address |
| **ProductTypes**  | id, slug, default_specs (JSON) |
| **Additives**     | id, name, solids_fraction, regulatory_notes |
| **Batches**       | id, user_id, raw_weight, initial_brix, final_weight, target_brix, computed JSON |
| **QCResults**     | batch_id, tss, pH, microbes_summary |

Example JSON for tomato paste:
```json
{
  "id": "tomato_paste",
  "display_name": "Tomato Paste",
  "default_initial_brix_pct": 5.0,
  "target_brix_min": 24,
  "target_brix_max": 36,
  "allowed_additives": [
    {"name": "Tomato Powder", "solids_fraction": 0.95},
    {"name": "Sugar", "solids_fraction": 1.0}
  ]
}
```

---

## 🔌 API Endpoints (MVP)
| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/v1/calculate` | Run calculation without saving |
| POST | `/api/v1/batches` | Save new batch |
| GET | `/api/v1/batches/:id` | Retrieve batch details |
| POST | `/api/v1/batches/:id/qc` | Attach QC test results |
| GET | `/api/v1/products` | List supported product types |

---

## 📈 Roadmap

### **MVP (4–6 weeks)**
- Tomato paste calculator
- Save batches, PDF export
- Basic user authentication
- Hosted live at public URL

### **V1 (3 months)**
- Multi-product support
- Compliance checks (KEBS/Codex)
- Dashboard analytics (charts, history)
- Payments for freemium plan

### **V2 (6–12 months)**
- Predictive yield optimization (ML)
- Org accounts with roles
- REST API for ERP integrations
- Multi-tenant architecture

---

## 🧪 Testing & Validation
- **Unit tests:** Calculation engine (100% deterministic)
- **Integration tests:** API endpoints
- **End-to-end tests:** Cypress for frontend
- **Food science validation:** Pilot batches, compare predicted vs actual values

---

## 🔐 Security
- JWT authentication
- bcrypt password hashing
- Role-based access control
- Rate limiting and input sanitization

---

## 💰 Monetization
| Tier | Price | Features |
|------|-------|----------|
| Free | $0 | 10 calculations/month, save 3 batches |
| Pro | $10/mo | Unlimited calculations, analytics, PDF exports, compliance module |
| Enterprise | Custom | API access, integrations, team roles |

Payment processors: Stripe (global), Flutterwave/Paystack (Africa)

---

## 📂 Folder Structure (Initial)
```
foodtechcalc/
  frontend/
  backend/
    calculators/
      tomato_paste.js
    routes/
  docs/
  food_specs/
  README.md
```

---

## 🤝 Contributors
| Role | Person |
|------|--------|
| Product Owner | Melody (Food Scientist, Vision) |
| Food Scientist | TBD |
| Frontend Engineer | TBD |
| Backend Engineer | TBD |
| Data/ML Engineer | TBD |
| QA Tester | TBD |

---

## 🚀 Getting Started
1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/foodtechcalc.git
   ```
2. Install dependencies:
   ```bash
   cd backend && npm install
   cd frontend && npm install
   ```
3. Start development servers:
   ```bash
   cd backend && npm run dev
   cd frontend && npm start
   ```
4. Open in browser at `http://localhost:3000`

---

## 📌 Next Steps
- [ ] Define first product spec JSON (tomato paste)
- [ ] Implement `/calculate` endpoint
- [ ] Build MVP frontend form
- [ ] Validate with 3 pilot batches
- [ ] Deploy to public test environment

---

## 📚 References
- KEBS Tomato Paste Standards: [link to official doc]
- Codex Alimentarius Standards: [http://www.fao.org/fao-who-codexalimentarius](http://www.fao.org/fao-who-codexalimentarius)
- FDA Food Additive List: [https://www.fda.gov/food](https://www.fda.gov/food)
