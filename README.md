![Weather & Clothing · Streamlit · Python · Requests](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#how-location-affects-the-result"><strong>Location</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# Weather-based clothing recommendations

Use a city name or an IP-based location estimate to see current conditions and a clothing suggestion. The recommendation comes from explicit weather rules in [app.py](app.py).

## Where the suggestion comes from

A wet-weather match takes priority over the temperature range. These synthetic inputs illustrate the order in [recommend_clothing](app.py).

| Temperature | Rain | Weather code | First matching result |
| --- | --- | --- | --- |
| 8 °C | 0 | 0 | Thick jacket and warm layers |
| 18 °C | 0 | 0 | Light hoodie or jacket |
| 24 °C | 0 | 0 | Breathable cotton |
| 24 °C | 0 | 61 | Rain protection |

The function receives wind speed, but the current branches test only rain, weather code and temperature. Changing wind speed alone leaves the suggestion unchanged.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt streamlit
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

For a manual lookup, turn off **Auto-detect my location**, type a city and choose **Get Recommendation**. Check the resolved city and country before reading the weather panel, especially for names shared across regions.

## How location affects the result

![Location → Local weather → Outfit suggestion](docs/assets/readme/workflow.svg)

- **Automatic** — The location lookup uses the network address of the process making the request. In a hosted app this can resolve to the server’s region.
- **Manual** — The app asks the Open-Meteo geocoder for coordinates. A supplied city can replace the automatic result.
- **Clothing rules** — After the lookup, the app passes current conditions to `recommend_clothing`. The display also includes humidity and apparent temperature.

A network connection is needed for the lookups. If a result is unexpected, verify the location and conditions before comparing recommendations.

Created by [Tanuj Jain](https://github.com/TANUJ0751).
