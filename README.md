# 🇮🇹 The Mancini Effect: Coaching Impact Analysis and Italy 2030 Projection

Does a top manager really make players better, or is it natural career variance? And will Italy have a strong enough squad for the 2030 World Cup? This project answers both questions with multi-season player data.

Ironhack Data Analytics Bootcamp · Week 3 project · October 2026 · Author: Simonpietro Guido

---

## Research questions

1. How can we measure a manager's influence on player development with multi-season data?
2. How do Expected Goals (xG) and Expected Assists (xA) help separate real performance from luck?
3. Does the projected 2030 Italy squad clear a competitiveness threshold of **7.10**?

## Data

- **Player perimeter:** players coached by Roberto Mancini across his club and national-team career (`rose_ufficiali_mancini.csv`, `lista_giocatori_mancini_filtrati.txt`).
- **Performance data:** multi-season club and international stats, including xG and xA (`dati_mancini_multicampionato.csv`, `dati_giocatori_reali.csv`).
- **Reliability filter:** at least **800 minutes** under the manager, to exclude short loans and injuries.

## Method: a 5.0–10.0 performance rating

1. **Base score** with a playing-time check.
2. **Continuity bonus:** minutes played against a seasonal benchmark (2,200 for clubs, 720 for the national team).
3. **Impact bonus:** goals, assists, xG and xA, weighted by position (forwards, midfielders, defenders and goalkeepers).

For 2030, the projected talent pool is ranked by department and the best XI is selected in a **4-3-3**.

## Key findings

- **Coaching is not a magic constant.** The exploratory analysis showed that player growth varies a lot from player to player. Some players gained clearly under Mancini, but the effect depends on their starting level and context.
- **Italy 2030:** the projected starting XI clears the 7.10 threshold. The model credits this to the depth of the generation of players, not to a managerial effect.

## Charts

| Chart | What it shows |
|---|---|
| `valorizzazione_ruoli_mancini.png` | Rating before vs under the coach, by role |
| `top10_delta_giocatori.png` | The 10 players with the biggest rating gain |
| `coaching_growth_scatter.png` | Starting level vs improvement under the coach |
| `department_scores_2030.png` | Projected 2030 rating by department |
| `proiezione_italia_2030_benchmark.png` | Full squad and starting XI against the 7.10 threshold |

![Italy 2030 benchmark](proiezione_italia_2030_benchmark.png)

## How to run

```bash
git clone https://github.com/pietrog-DA/ProjectWeek3NA.git
cd ProjectWeek3NA
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Version0.ipynb
```

The final presentation is `Sogno Mondiale 2030.pptx`.

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter
