## KODY DO PROJEKTU DATA MINING SGH

Krótki opis każdego z notatników Jupyter znajdujących się w tym repozytorium.

### 1. `DM_drzewa.ipynb`
Kod zawiera implementację **Drzew decyzyjnych** (Decision Trees). Przeprowadzono w nim uczenie modelu bazowego, strojenie hiperparametrów za pomocą walidacji krzyżowej (GridSearchCV), ocenę wyników na zbiorze walidacyjnym (Accuracy, AUC, F1) oraz analizę ważności cech.

### 2. `DM_niest_lightgmb.ipynb`
Kod demonstruje wykorzystanie algorytmu **LightGBM**. Zawiera uczenie modelu, optymalizację punktu odcięcia (wyznaczanie wskaźnika Youdena na podstawie krzywej ROC), ewaluację modelu strojonego oraz podsumowanie zmiennych najczęściej używanych do rozszczepień.

### 3. `DM_regresja.ipynb`
Kod skupia się na **Regresji logistycznej**. Obejmuje trenowanie modelu, analizę kryteriów informacyjnych AIC i BIC, optymalizację progu odcięcia oraz identyfikację 5 cech o najsilniejszym wpływie na Churn (na podstawie ilorazu szans).

### 4. `DM_scoring.ipynb`
Kod ten jest poświęcony **scoringowi klientów** przy użyciu opracowanego modelu. Definiuje funkcję scoringową, pozwala na dekodowanie profili klientów i automatycznie przydziela im poziomy ryzyka (Niskie, Podwyższone, Wysokie) wraz z rekomendowanymi biznesowymi akcjami retencyjnymi.

### 5. `DM_siecineuronowe.ipynb`
Kod zawiera implementację **Sieci neuronowych**. Przedstawiono w nim budowę, uczenie oraz ewaluację dwóch różnych architektur sztucznych sieci neuronowych, z uwzględnieniem śledzenia wartości straty i dokładności (loss & accuracy) w kolejnych epokach oraz wyznaczania miar F1-Score i ROC AUC.
