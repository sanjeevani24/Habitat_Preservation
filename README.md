# Pattern Recognition in Ecological Big Data: Advanced ML for Habitat Preservation
## Topic 10 | BDA Group Project | K J Somaiya School of Engineering

### Project Overview
This project implements an end-to-end Big Data Analytics and Machine Learning pipeline for habitat health classification and conservation prioritisation across 7 biome types using a curated ecological dataset of 3,000 survey sites.

### Files
| File | Description |
|------|-------------|
| `ecological_habitat_dataset.csv` | Curated dataset: 3,000 habitat survey sites, 26+ features, 7 biomes |
| `Ecological_BDA.ipynb` | Full ML pipeline notebook (EDA → Feature Eng → SMOTE → Models → SHAP) |
| `BDA_GroupNo_10_Paper.pdf` | Research paper (30 pages, Springer-style) |
| `BDA_Reference_Papers_Group10.xlsx` | Literature review: 35 papers across 3 categories |
| `requirements.txt` | Python dependencies |

### Models Implemented
- Logistic Regression (baseline) — AUC: 0.812
- Random Forest (best) — AUC: **0.938**, Accuracy: 87.1%
- XGBoost — AUC: 0.921

### Dataset Features
- **Environmental**: NDVI, Canopy Cover, Temperature, Rainfall, Soil pH, Carbon Stock
- **Biodiversity**: Species Richness, Endangered Count, Invasive Count
- **Threat Indicators**: Human Activity Index, Deforestation Rate, Pollution Index, Water Quality
- **Engineered**: AVG_NDVI_3yr, Threat_Score, Species_Change_3yr, Biodiversity_Pressure
- **Target**: Habitat_Health (0=Degraded, 1=Healthy)

### Quick Start
```bash
pip install -r requirements.txt
jupyter notebook Ecological_BDA.ipynb
```
