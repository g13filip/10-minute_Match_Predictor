# 🎮 League of Legends: 10-Minute Match Predictor

## 📌 Cel Projektu
Projekt ma na celu przewidzenie ostatecznego wyniku meczu rankingowego w grze League of Legends wyłącznie na podstawie statystyk zebranych w pierwszych **10 minutach rozgrywki**. 

Głównym wyzwaniem analitycznym było sprawdzenie, gdzie leży granica przewidywalności w e-sporcie, w którym czynnik ludzki i losowość w późniejszych fazach gry odgrywają ogromną rolę.

## 🛠 Wykorzystane Technologie
* **Język:** Python
* **Machine Learning:** Scikit-learn, XGBoost
* **Deep Learning:** TensorFlow / Keras, KerasTuner
* **Ewaluacja i Interpretacja:** SHAP, Matplotlib, Pandas

## 📂 Zbiór Danych (Dataset)
Dane wykorzystane w tym projekcie pochodzą z platformy **Kaggle**. 

* **Źródło:** [League of Legends Diamond Ranked Games (10 min)](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min)
* **Pochodzenie:** Dane zostały pierwotnie zebrane za pomocą oficjalnego API Riot Games i zawierają statystyki z blisko 10 000 meczów rankingowych na poziomie Diamond.
* **Uwaga dotycząca reprodukcji:** Ze względu na rozmiar pliku, zbiór `.csv` nie znajduje się w tym repozytorium. Aby uruchomić notatnik lokalnie, pobierz dane z powyższego linku i umieść plik w głównym folderze projektu.

## 🧠 Przebieg Procesu (Pipeline)
1. **Feature Engineering:** Odrzucenie surowych statystyk poszczególnych drużyn na rzecz **różnic**. Zamiast analizować oddzielnie złoto obu drużyn, model uczył się na podstawie matematycznej przewagi (`gold_diff`, `experience_diff`). Rozwiązało to problem współliniowości i ułatwiło modelom naukę.
2. **Optymalizacja Hiperparametrów:** Zastosowano `RandomizedSearchCV` dla modeli klasycznych oraz `KerasTuner` wraz z optymalizacją Bayesowską dla Sieci Neuronowych.
3. **Ensemble Learning:** Stworzono Voting Classifier z miękkim głosowaniem, próbując połączyć siły najlepszych modeli w celu zredukowania wariancji.
4. **Weryfikacja:** Wszystkie modele poddano rygorystycznym testom na wyodrębnionym zbiorze testowym, monitorując metryki `Accuracy` oraz `ROC-AUC`.

## 📊 Wyniki Modeli (Top Performers)

| Model | Test Accuracy | ROC-AUC |
| :--- | :---: | :---: |
| **Zredukowana Regresja Logistyczna** | **~72.60%** | **0.807** |
| Tuned Logistic Regression | ~72.67% | 0.806 |
| Soft Voting Ensemble | ~72.06% | 0.806 |
| Tuned XGBoost | ~72.19% | 0.804 |
| Deep Neural Network (DNN) | ~71.99% | 0.804 |
| Random Forest (Tuned) | ~72.19% | 0.798 |
| Baseline XGBoost (Niestrojony) | ~60.05% | 0.791 |

## 💡 Główne Wnioski z Analizy

1. **Brzytwa Ockhama:** Zwycięzcą zestawienia okazała się **Regresja Logistyczna** oparta na zredukowanej liczbie cech. Udowadnia to, że zależności w 10. minucie gry są wysoce liniowe. Skomplikowane architektury takie jak sieci neuronowe, lasy losowe i XGBoost nie potrafiły przebić prostego modelu matematycznego, wykazując wręcz delikatną tendencję do przeuczania się na szumie informacyjnym.
2. **"Szklany Sufit" E-sportu:** Niezależnie od wyrafinowania algorytmu, żaden model nie zdołał trwale przekroczyć granicy ~73% dokładności. Pozostałe 27% to wskaźnik tzw. losowości meczu. Losowością w tym przypadku są błędy ludzkie w późniejszej fazie gry, zjawisko odłączania graczy, kompozycje drużyn skalujące się w późnej fazie gry. Statystyki z 10. minuty nie są w stanie opisać tych zdarzeń.
3. **Interpretowalność (SHAP):** Wykresy SHAP jednoznacznie wskazały, że absolutnie kluczowymi zmiennymi decydującymi o wczesnym zwycięstwie są różnice w zdobytym złocie (`gold_diff`) oraz doświadczeniu (`experience_diff`). Obiekty na mapie (np. wczesne smoki) mają w 10. minucie drugorzędne znaczenie prognostyczne.

### Zapraszam do przejrzenia notebooka :)