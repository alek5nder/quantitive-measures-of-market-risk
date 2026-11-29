# Ilościowe miary ryzyka rynkowego (Quantitative Measures of Market Risk)

Rozwiązania ćwiczeń projektowych oraz projekt zaliczeniowy z przedmiotu **Ilościowe miary ryzyka rynkowego** realizowanego na kierunku **Informatyka i Ekonometria** (Wydział Zarządzania, Akademia Górniczo-Hutnicza w Krakowie, studia I stopnia, semestr 5).

- **Sylabus przedmiotu:** [Karta opisu przedmiotu AGH](https://sylabusy.agh.edu.pl/pl/document/3e32de28-f019-4ede-ac8b-25b9445260f1.html)
- **Autor:** Aleksander Jasiński

## Zakres repozytorium

Repozytorium zawiera notebooki Jupyter (Python) obejmujące analizę własności stóp zwrotu instrumentów finansowych, modelowanie zmienności, szacowanie miar ryzyka **Value at Risk (VaR)** i **Expected Shortfall (ES)** oraz testy wsteczne (backtesting).

### Struktura projektu

```text
.
├── data/                                           # Historyczne notowania spółek GPW (CSV)
│   ├── alr_d.csv                                   # Alior Bank (ALR) — dzienne (2016–2025)
│   ├── alr_w.csv                                   # Alior Bank (ALR) — tygodniowe (2016–2025)
│   ├── alr_m.csv                                   # Alior Bank (ALR) — miesięczne (2016–2025)
│   ├── ale_d.csv                                   # Allegro (ALE) — dzienne (2021)
│   └── cdr_d.csv                                   # CD Projekt (CDR) — dzienne (2021–2025)
├── exercises/                                      # Rozwiązania ćwiczeń (1–6)
│   ├── 01_returns_and_descriptive_stats.ipynb      # Ćw. 1: Kursy, stopy zwrotu i statystyki opisowe
│   ├── 02_normality_and_tails.ipynb                # Ćw. 2: Testy normalności (SW, AD, KS) i analiza ogonów
│   ├── 03_volatility_ewma_garch.ipynb              # Ćw. 3: Zmienność, EWMA, GARCH(1,1), autokorelacja i dobór λ
│   ├── 04_summary_cw1_cw3.ipynb                    # Ćw. 4: Zbiorcze podsumowanie ćwiczeń 1–3
│   ├── 05_var_es_estimation.ipynb                  # Ćw. 5: Estymacja VaR i ES (historyczna, z wagami, EWMA, GARCH, MC)
│   └── 06_var_backtesting.ipynb                    # Ćw. 6: Testy wsteczne VaR (Kupiec, Christoffersen)
├── project/                                        # Projekt zaliczeniowy
│   └── var_es_final_project.ipynb                  # Implementacja i backtesting VaR/ES (okres spokojny vs kryzys 2020)
├── requirements.txt                                # Wymagane biblioteki Python
└── README.md
```

## Projekt zaliczeniowy

W notebooku [project/var_es_final_project.ipynb](project/var_es_final_project.ipynb) przeprowadzono pełną analizę ryzyka rynkowego na przykładzie dziennych kursów zamknięcia **Alior Banku (2016–2025)**:

- **Analiza wstępna:** stopy proste i logarytmiczne, statystyki opisowe, wykresy Q-Q oraz test normalności Andersona-Darlinga (potwierdzający leptokurtyczność i grube ogony rozkładu).
- **Szacowanie VaR i ES (99%):** porównanie metody historycznej (okno 250 dni), modelu **GARCH(1,1)** z rozkładem *t*-Studenta oraz symulacji **Monte Carlo** ($N = 10\,000$).
- **Testy wsteczne (backtesting):** test pokrycia bezwarunkowego **Kupca** oraz test niezależności przekroczeń **Christoffersena** w okresie spokojnym (2025) oraz w okresie kryzysu (pandemia COVID-19, 2020).
- **Główny wniosek:** w okresie niskiej zmienności wszystkie trzy modele przechodzą testy wsteczne, natomiast w okresie szoku rynkowego (2020) metoda historyczna i Monte Carlo odrzucają hipotezę niezależności przekroczeń (klastrowanie błędów), podczas gdy model **GARCH(1,1) z rozkładem *t*-Studenta** jako jedyny poprawnie adaptuje się do klastrowania zmienności i przechodzi oba testy.

## Uruchomienie lokalne

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebooki korzystają ze ścieżek względnych (`../data/*.csv`), więc można je uruchamiać bezpośrednio z folderów `exercises/` oraz `project/`.
