## Данные об авторе

* **ФИО:** БУТЬКО ПЁТР СЕРГЕЕВИЧ
* **Логин:** butko_ps_23
* **Курс / семестр:** 4 курс / 7 семестр
* **Специальность:** 6-05-0611-03 «Искусственный интеллект»
* **Вид проекта:** Курсовая работа

## Классификация действий человека на основе Wi-Fi CSI

Воспроизводимый конвейер обработки исходного CSI из набора **WiMANS** (Imperial College London, 2024) и сравнение четырёх архитектур глубокого обучения для классификации девяти действий человека: `jump`, `lie_down`, `nothing`, `pick_up`, `rotation`, `sit_down`, `stand_up`, `walk`, `wave`.

В работе реализованы ресемплинг по меткам времени, очистка фазы, фильтрация Баттерворта, вейвлет-шумоподавление, кэш признаков и обучение моделей 1D-CNN, 2D-CNN, CNN+LSTM и TCN. Лучший баланс точности, числа параметров и задержки показала 2D-CNN на варианте `amp_butter`: **macro-F1 0.4950** на `within_clip`. Для 5 ГГц отдельная модель с TTA даёт **0.7533**, ансамбль — **0.7742**.

## 🛠 Требования

* Python 3.10+
* pip
* Windows, Linux или macOS
* Python-пакеты из `requirements.txt` (NumPy, SciPy, pandas, scikit-learn, PyTorch, Matplotlib, PyWavelets)

Дополнительные зависимости для экспериментов и тестов:

```bash
pip install -r requirements-dev.txt -r requirements-extra.txt
```

## 🚀 Как запустить

1. Клонируйте репозиторий:

```bash
git clone https://github.com/Petrick-king/classifications-of-human-actions-based-on-WiFi-CSI.git
cd classifications-of-human-actions-based-on-WiFi-CSI
```

2. Установите зависимости:

```bash
pip install -r requirements.txt
```

3. Скачайте набор **WiMANS** из официального репозитория
   [huangshk/WiMANS](https://github.com/huangshk/WiMANS) и разместите его так:

```text
WiMANS/
  dataset/
    annotation.csv
    wifi_csi/
      mat/
        act_1_1.mat
        ...
```

Датасет не входит в репозиторий из-за размера; каталог `WiMANS/` исключён в `.gitignore`.

4. Соберите кэш признаков:

```bash
python scripts/01_build_cache.py --out cache/main --fs 50 --workers 4 \
    --variants amp_raw amp_butter amp_wavelet amp_phase phase_only
```

5. Обучите базовую матрицу конфигураций:

```bash
python scripts/02_train.py --cache cache/main --out results \
    --variants amp_raw amp_butter amp_wavelet amp_phase phase_only \
    --models cnn1d cnn2d cnn_lstm tcn --epochs 30 --patience 15 \
    --split within_clip
```

6. Измерьте задержку и постройте отчёт:

```bash
python scripts/03_benchmark.py --results results --threads 1
python scripts/04_report.py --results results
```

7. Обучите модели отдельно для 2.4 и 5 ГГц:

```bash
python scripts/30_band_models.py --bands 2.4 5 --seeds 39 40 41 42 43 \
    --split within_clip --split-seed 39 --out results_band
python scripts/31_band_eval.py --results results_band
```

8. Проверьте модель на одном сыром `.mat`:

```bash
python scripts/32_predict.py \
    --run results_band/amp_butter__cnn2d__b5__s39 \
    --mat WiMANS/dataset/wifi_csi/mat/act_19_2.mat \
    --topk 3
```

Ожидаемый результат для `act_19_2.mat`:

```text
predicted: walk (0.910)
```

Чекпоинт `results_band/amp_butter__cnn2d__b5__s39/model.pt` уже включён в репозиторий, поэтому этот пример можно запустить после установки зависимостей и загрузки датасета.

Быстрый прогон на Windows:

```powershell
.\run_all.ps1 -Quick
```

## 📊 Основные результаты

| Конфигурация | macro-F1 |
|---|---:|
| 2D-CNN, `amp_butter`, `within_clip` | 0.4950 |
| 2D-CNN, `amp_butter`, 5 ГГц, TTA | 0.7533 |
| 2D-CNN, `amp_butter`, 5 ГГц, ансамбль + TTA | 0.7742 |
| 2D-CNN, `amp_butter`, 2.4 ГГц, TTA | 0.2775 |
| 2D-CNN, оба диапазона, ансамбль + TTA | 0.5439 |

Среднее по пяти запускам для базовой конфигурации `amp_butter` + 2D-CNN: **0.4630 ± 0.0231**. Подробные таблицы, матрицы ошибок и графики находятся в `results/` и `results_band/`.

## 📁 Структура проекта

```text
wimans_har/              # библиотека: CSI I/O, DSP, кэш, датасет, модели, обучение, метрики
scripts/                 # сборка кэша, обучение, бенчмарк, анализ ошибок, инференс
tests/                   # unit-тесты
results/                 # базовая матрица, графики, отчёты, предсказания
results_band/            # модели и отчёты по диапазонам 2.4/5 ГГц
run_all.ps1              # быстрый запуск пайплайна на Windows
requirements*.txt        # зависимости
```

## ✅ Тесты

```bash
python -m pytest
```
