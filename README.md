# Movie Revenue Prediction with Machine Learning  

Dieses Projekt beschäftigt sich mit der **Vorhersage von Filmeinnahmen** basierend auf verschiedenen Metadaten (z. B. Budget, Popularität, Laufzeit, Sprache, Produktionsstatus).  
Es kombiniert **Explorative Datenanalyse (EDA)** und mehrere **Machine Learning Modelle** (SVR, Random Forest Regressor), um Umsätze möglichst genau vorherzusagen.  

## Projektbeschreibung  

### Schritte im Projekt:
1. **Explorative Datenanalyse (EDA)**  
   - Überblick über Trainingsdaten (`head()`, `info()`, `describe()`)  
   - Analyse fehlender Werte  
   - Untersuchung kategorischer Variablen (z. B. `original_language`, `status`)  

2. **Feature Engineering & Preprocessing**  
   - Numerische Features: `budget`, `popularity`, `runtime`  
   - Kategoriale Features: `original_language`, `status`  
   - Umgang mit fehlenden Werten (Median / häufigster Wert)  
   - Skalierung & One-Hot-Encoding  

3. **Modelle**  
   - **Support Vector Regression (SVR)**  
   - **Random Forest Regressor** mit **K-Fold Cross Validation**  
   - Bewertungsmetrik: **Root Mean Squared Log Error (RMSLE)**  

4. **Vorhersagen & Submission**  
   - Modelle werden trainiert und auf `test.csv` angewendet  
   - Ergebnisse im Kaggle-Format als `submission.csv` gespeichert  

