# Data dictionary

Seven tables: four dimensions and three monthly fact tables. All records are synthetic.

Dimension columns come from [`dimensions.sql`](../code-snippets/schema/dimensions.sql). The full fact-table scripts are private, so only the fields used in the published [QlikView script](../code-snippets/qlikview/link_table_solution.qvs) are listed for them.

## Dimensions

### `regions` (12 rows)

| Column | Type | Meaning |
|:--|:--|:--|
| `region_id` | INT, primary key | Region identifier |
| `nom_region` | VARCHAR(100), unique | Region name |
| `population` | BIGINT | Population |
| `superficie_km2` | DECIMAL(12,2) | Area in km² |
| `date_creation` | TIMESTAMP | Row creation time |

### `villes` (46 rows)

| Column | Type | Meaning |
|:--|:--|:--|
| `ville_id` | INT, primary key | City identifier |
| `region_id` | INT, foreign key to `regions` | Parent region |
| `nom_ville` | VARCHAR(120), unique per region | City name |
| `population_est` | BIGINT | Estimated population |
| `date_creation` | TIMESTAMP | Row creation time |

### `dim_mois` (131 rows)

| Column | Type | Meaning |
|:--|:--|:--|
| `mois_id` | INT, primary key | Month as `YYYYMM`, from 201501 to 202511 |
| `date_debut` | DATE | First day of the month |
| `annee`, `mois`, `trimestre` | SMALLINT, TINYINT, TINYINT | Year, month, quarter |
| `mois_nom_fr` | VARCHAR(15) | Month name in French |

### `secteurs_consommation` (4 rows)

| Column | Type | Meaning |
|:--|:--|:--|
| `secteur_id` | INT, primary key | Sector identifier |
| `nom_secteur` | VARCHAR(50), unique | Agriculture, Industrie, Domestique, or Services |
| `description_secteur` | TEXT | What the sector covers |

## Facts

| Table | One row per | Published fields |
|:--|:--|:--|
| `volumes_eau_disponibles_m` | city and month | `volume_total_km3`, `volume_souterrain_km3`, `volume_surface_km3` |
| `indice_stress_hydrique_m` | city and month | `indice_stress`, `categorie_stress` |
| `volumes_eau_consommes_m` | city, month, and sector | Not published |

The first two hold about 6,000 rows each (46 cities × 131 months). Consumption holds about 24,000 (× 4 sectors).
