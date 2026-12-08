# Architecture & Delivery Overview

> A short reference on how the **WRSC Agricultural Warehouse GIS Dashboard** works, how **hosting**, **domain**, and **database** stay independent, why the staging link uses `wrsc.spationex.com`, and how **the client** takes ownership at handover.  


---

## 1. System Architecture at a Glance

```mermaid
flowchart LR
    User["User's Browser\n(MapLibre Map + Charts)"]
    DNS["Web Address\n(Staging: wrsc.spationex.com\nFinal: wrsc.centafriques.com)"]
    App["Application Server\n(Django + GeoDjango)\nCurrently on Dev VPS;\nportable to Render or Client VPS"]
    DB["Spatial Database\n(PostGIS on Aiven.io)\nStores editable GIS layers\n& runs spatial analytics"]
    Auth["Sign-In\n(Username/Password +\nGoogle Sign-In)"]

    User --> DNS
    DNS --> App
    App --> DB
    User -.-> Auth
    Auth -.-> App
```

### Technical Components - What Each Piece Means

| Technical Component | Meaning | How It Is Used in the Dashboard |
|---|---|---|
| **MapLibre GL JS + Chart.js** *(Frontend)* | The interactive map & charts running inside the user's browser. | Displays all 7 Charter maps, lets users toggle layers, filter wards/sites, switch basemaps, click features, and export maps. |
| **Django + GeoDjango + DRF** *(Backend Application)* | The "engine" running on a server that serves the web app and handles GIS calculations. | Runs the WRSC 40/30/30 MCDA scoring, computes 5–20 km catchment buffers, enforces login/permissions, and powers `/admin/` editing and `.gpkg`/CSV exports. |
| **Postgres with PostGIS extension on Aiven.io** *(Managed Spatial Database)* | A specialized cloud database that understands geography (polygons, roads, distances, coordinates). | Stores all Bungoma layers (and future counties) in one central, editable database so every edit immediately updates the maps. |
| **Docker Container** *(Packaging)* | A standardized "shipping box" containing the app and all GIS libraries (GDAL/GEOS). | Guarantees the dashboard runs identically on a VPS, Render, Railway, or Centafriques' own server without painful manual setup. |
| **Django Auth + Google Sign-In** | The login gate protecting the dashboard. | Ensures only authorized users can explore or edit data; supports both standard username/password accounts and Google accounts. |

---

## 2. Hosting vs. Domain vs. Database

A common source of confusion in web projects is assuming the **website address**, the **server running the code**, and the **database** are locked together. In reality, they are **three completely independent building blocks**:

1. **The Code / Hosting Server** *(where the dashboard runs)*
   - Currently hosted on the developer's VPS for demos, and also pre-configured to run on free tier /starter cloud platforms like **Render** or on **Centafriques' own VPS/server**.
2. **The Database** *(where the GIS data lives – currently Aiven.io)*
   - Managed independently from the hosting server. Moving the app from a VPS to Render (or to Centafriques' server) does **not** require rebuilding the database; you simply pass the database connection string (`DATABASE_URL`) to the new host.
3. **The Domain & DNS** *(the web address people type, e.g., `wrsc.spationex.com`)*
   - Domain (simply a phonebook entry (DNS record)) pointing a readable name to a server's IP address. It does **not** store the app or data.

---

## 3. How `wrsc.spationex.com` is used (for Demos)

- **Why it exists:** To share a live, HTTPS-secured dashboard during reviews without needing access to Centafriques' domain settings yet during development and testing, a temporary subdomain (`wrsc.spationex.com`) was pointed to the staging server.
- **Important clarification:** Using a subdomain (`wrsc.spationex.com`) is **purely a DNS pointer**. It acts as a **completely independent website >>><<** it does **not** list, or embed the WRSC dashboard inside `spationex.com`.
- **How transition to Centafriques' domain works:** When ready for production, Centafriques' IT/domain administrator creates one DNS record on their own domain (for example, `wrsc.centafriques.com` or `gis.centafriques.com`) pointing to their hosting server. Once switched, `wrsc.spationex.com` is retired and **zero link remains to `spationex.com`**.

---

## 4. Intermediate Handover Snapshot



| Infrastructure Piece | Current Staging Setup (For Demos) | Final Client Production Setup (Centafriques) |
|---|---|---|
| **Application Hosting** | Developer VPS (Docker) | Client's choice: Render / Railway / Client VPS (uses included `Dockerfile`) |
| **Web Address (Domain)** | `wrsc.spationex.com` (temporary DNS record) | Client's own subdomain (e.g., `wrsc.centafriques.com`) on Centafriques' DNS |
| **PostGIS Database** | Managed PostgreSQL + PostGIS on Developer's **Aiven.io** account | Client's own **Aiven.io** account (enable PostGIS once) **or** PostGIS on Client's VPS; run one-time `migrate` + county import |
| **Google Sign-In** | Developer's Google Cloud OAuth Client ID | Client creates a free OAuth Client ID in **their Google Cloud Console** and adds their new domain under *Authorized JavaScript origins* |

