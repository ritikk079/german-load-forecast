# Day-ahead electricity demand in Germany

**[Watch the launch video](https://ritikk079.github.io/assets/video/power.mp4)**

Can a model forecast tomorrow's electricity demand better than the official forecast published on [SMARD](https://www.smard.de)? I compared LightGBM and Amazon's pretrained [Chronos-2](https://huggingface.co/amazon/chronos-2) on 365 days of hourly data, from 10 December 2025 to 9 December 2026.

## Results

Each model sees demand up to 09:00 Berlin time and forecasts every hour of the next day. Lower is better.

| Forecast | Average miss per hour (MWh) | Percentage error |
|---|---|---|
| Chronos-2 with weekend and holiday calendar | 1,570 | 2.97% |
| Chronos-2, demand only | 1,676 | 3.20% |
| LightGBM | 1,840 | 3.45% |
| Official forecast | 2,160 | 4.05% |
| Same hour last week | 2,831 | 5.32% |

- Correcting the official forecast for its recent offset lowers its miss to 1,962 MWh, still behind Chronos-2.
- With data 9 hours older (`CUTOFF_HOUR = 0`), Chronos-2 with calendar misses by 1,709 MWh and still comes first.
- Holidays are different. The official forecast (2,491) and LightGBM (2,492) beat Chronos-2 with calendar (3,048). Without the calendar, Chronos-2 misses by 6,776. There are only 9 holidays in the test year, so treat this as a hint.

## What this does not show

The official forecast may be made earlier and with different information, so this is not a like-for-like contest. SMARD publishes measured values with a delay and can revise them later, which may favour my models. None of my models use weather data.

## Run it

```
pip install -r requirements.txt
jupyter notebook forecast.ipynb
```

It runs on a CPU. The first run downloads the data and the model (about 480 MB).

Data: Bundesnetzagentur | SMARD.de, CC BY 4.0.
