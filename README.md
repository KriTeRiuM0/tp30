# TP30 - Point of Sale (POS) System

<div align="center">

```
   ╔═══════════════════════════════════════════════════════════╗
   ║                                                           ║
   ║   💳 POINT OF SALE                                       ║
   ║   ═══════════════                                        ║
   ║                                                           ║
   ║   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    ║
   ║   │ Product │  │  Stock  │  │  Sales  │  │ Reports │    ║
   ║   │ Manager │  │ Control │  │ Process │  │ & Stats │    ║
   ║   └─────────┘  └─────────┘  └─────────┘  └─────────┘    ║
   ║                                                           ║
   ╚═══════════════════════════════════════════════════════════╝
```

**Système de caisse pour commerce de détail**

</div>

---

## 🛠️ Stack Technique

| Composant | Technologie |
|-----------|-------------|
| Backend | Spring Boot 3.2.1 |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Container | Docker |
| Build | Maven |

## 📊 Modèle de Données

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   PRODUCT   │     │    SALE     │     │  SALE_LINE  │
├─────────────┤     ├─────────────┤     ├─────────────┤
│ id          │     │ id          │     │ id          │
│ name        │     │ date        │ 1 * │ quantity    │
│ price       │     │ total       │────►│ subtotal    │
│ stock       │     │ paymentType │     │ product_id  │
│ category    │     └─────────────┘     │ sale_id     │
└─────────────┘                         └─────────────┘
```

## 🐳 Démarrage Docker

```bash
# Lancer PostgreSQL + Application
docker-compose up -d

# Ou manuellement:
docker run -d --name postgres \
  -e POSTGRES_DB=pos \
  -e POSTGRES_PASSWORD=root \
  -p 5432:5432 postgres
  
mvn spring-boot:run
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Liste produits |
| POST | `/api/products` | Ajouter produit |
| GET | `/api/sales` | Historique ventes |
| POST | `/api/sales` | Nouvelle vente |
| GET | `/api/reports/daily` | Rapport journalier |

## ⚙️ Configuration

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/pos
    username: postgres
    password: root
  jpa:
    hibernate:
      ddl-auto: update
```

## 📸 Interface

![POS Dashboard](img.png)

## 🚀 Fonctionnalités

- ✅ Gestion des produits et stock
- ✅ Processus de vente complet
- ✅ Multiple moyens de paiement
- ✅ Rapports et statistiques
- ✅ Gestion des remises

---
*TP30 - Retail POS System*
