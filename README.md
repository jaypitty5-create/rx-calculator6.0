# RX Calculator — Cool Roof Savings Estimator

![SOLTHERM logo](soltherm.png) ![BOLIX logo](bolix.png)

## 📖 Overview
RX Calculator is a **Streamlit web application** for estimating the **energy, cost, and CO₂ savings** achieved by applying cool roof coatings.  
The app projects **20-year cumulative savings**, calculates **payback period**, and visualizes results with interactive charts.

**Branded by:** SOLTHERM + BOLIX  

---

## ✨ Features
- Roof type and insulation configuration
- Air conditioning efficiency (EER) settings
- Annual and 20-year energy & cost savings
- CO₂ reductions and equivalents:
  - 🌳 Trees planted
  - 🚗 Avoided kilometers
  - 🏠 Households powered
  - 💡 LED bulbs powered
- Payback time calculator (optional)
- CSV export of results
- **Thermal comfort table (calculated inside the app)**

---

## 📂 Project Structure
```
rx-calculator/
│── rx_calculator.py       # Main app (with comfort table)
│── requirements.txt       # Dependencies
│── README.md              # Documentation
│── soltherm.png           # SOLTHERM logo
│── bolix.png              # BOLIX logo
```

---

## 🚀 Run Locally
```bash
git clone https://github.com/<your-org>/rx-calculator.git
cd rx-calculator
pip install -r requirements.txt
streamlit run rx_calculator.py
```

---

## ☁️ Deploy on Streamlit Cloud
- Repository: `rx-calculator`
- Main file path: `rx_calculator.py`
- Python version: `>=3.10`
- Requirements: from `requirements.txt`

---

## 📝 License
This project is licensed under the **MIT License** — feel free to use, modify, and share.

---

## 🇵🇱 Opis (PL)
RX Calculator — kalkulator chłodnego dachu (Streamlit) do szacowania oszczędności energii, kosztów i redukcji CO₂ w perspektywie 20 lat.  
Zawiera równoważniki środowiskowe, kalkulację prostego zwrotu inwestycji, eksport CSV oraz **tabelę komfortu cieplnego (obliczaną w aplikacji)**.
