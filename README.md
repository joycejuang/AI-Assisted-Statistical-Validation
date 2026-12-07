# AI-Assisted Statistical Validation System & Technical Evaluation

**AI 降尺度後處理之統計校驗系統與技術評估（成果展示）**

本專案分為兩個部分：先建置以設定檔驅動的 Python 校驗流程，計算各項統計校驗指標；再將校驗結果整理成簡報式互動網頁，用於技術評估的成果展示。

| | 第一部分：校驗系統建置 | 第二部分：校驗成果展示 |
|---|---|---|
| 英文名稱 | Configuration-Driven Statistical Validation Framework | AI-Assisted Research Presentation (Developed with Claude Code) |
| 內容 | Python 校驗流程：資料品質檢查、校驗指標計算、統計檢定、繪圖 | 以第一部分的產出為資料，製作的視覺化成果報告 |
| 開發方式 | 人機協作：開發者與 Claude Code 共同開發 | AI 開發：網頁程式由 Claude Code 撰寫，開發者負責內容修訂與設計指導 |

> **展示說明**：本 repo 為研發成果展示，完整程式碼、資料與互動網頁不對外提供。資料集名稱以代稱表示：
>
> | 代稱 | 說明 |
> |---|---|
> | **OBS** | 較細解析度觀測分析場（1 公里，作為真實場） |
> | **ANA** | 較粗解析度動力降尺度分析場（2 公里，後處理的輸入） |
> | **AI 降尺度技術** | 產生降尺度資料的 AI 模型 |

---

## 第一部分：校驗系統建置

*Configuration-Driven Statistical Validation Framework*

評估 AI 降尺度資料在後處理（偏差校正＋降尺度至 1 公里）後，是否更接近觀測分析場。每次校驗的資料來源、期間、時間尺度、門檻與校驗範圍都寫在設定檔中；同一套程式即可用於不同變數與尺度。

本部分為人機協作開發：開發者與 Claude Code 共同撰寫與修訂程式，並由開發者確認校驗結果的正確性。

### 系統流程

![系統流程圖](docs/flowchart_zh.png)

英文版：[docs/flowchart_en.png](docs/flowchart_en.png)

### 主要功能

| 項目 | 內容 |
|---|---|
| 設定檔驅動 | 來源、期間、累積天數、門檻百分位、季節定義、校驗範圍、缺值規則皆由設定檔指定 |
| 資料品質檢查（QC） | 掃描所有來源檔案，偵測固定缺值格點並建立實際校驗範圍；可單獨執行 |
| 樣本一致性 | 嚴格共同樣本：任一來源缺值即剔除該起始日，確保各來源以相同日期與格點比較 |
| 時間尺度 | 週（D01–D07）與月（D01–D30）累積或平均；依期間中間日歸季（春、梅雨、夏、秋、冬） |
| 決定性校驗 | ME、RMSE、MAE、空間／時間相關、距平相關（ACC）、CSI、FBI、FSS |
| 系集校驗 | 序位直方圖、可信度圖、ROC／AUC、Brier 技術得分、三分類 RPSS |
| 統計檢定 | 同日配對 bootstrap 估計 95% 信賴區間與顯著性 |
| 平行計算 | `multiprocessing` 多核心逐日計算 |

### 程式架構

```
├── main.py                  # 主程式：初篩 → QC 與校驗範圍 → 平行計算 → 彙整輸出
├── config_*.py              # 各變數、尺度的設定檔（來源、期間、門檻、校驗範圍）
├── core/
│   ├── io_handler.py        # 二進位格點資料讀取
│   ├── metrics.py           # 校驗指標計算
│   ├── aggregator.py        # 依季節彙整與輸出
│   ├── qc.py                # 資料品質檢查與報告
│   ├── grid_exclude.py      # 校驗範圍與排除格點
│   ├── climo_manager.py     # 氣候百分位門檻
│   ├── seasons.py           # 季節判定
│   └── config_loader.py     # 設定檔載入（-c 參數）
├── plotter.py               # 序位直方圖、可信度圖、ROC
├── plotter_adv.py           # bootstrap、FSS、Brier 技術得分等進階圖
├── plot_case_study.py       # 個案比較圖
└── Report/
    ├── acc_metrics.py       # 距平相關（空間與時間）
    ├── rpss_metrics.py      # 三分類 RPSS 與 bootstrap
    ├── build_report_data.py # 將校驗結果整理成第二部分使用的數據
    └── build_slide_figs.py  # 挑選、壓縮第二部分使用的圖
```

### 設計重點

以下為節錄並簡化的程式片段，用來說明主要的設計想法。

**1. 設定檔驅動：新增資料來源不需要改程式**

每個資料來源是一筆設定，程式依 `type` 決定要計算哪些指標（例如決定性來源自動跳過系集指標）。換變數或時間尺度時，只需另寫一份設定檔，以 `-c` 指定。

```python
SOURCES = [
    {'name': 'OBS', 'type': 'obs',           'variable_type': 'accumulative',
     'path_template': ".../{year}/{init_date_only}_RR_OBS.bin", 'grid_domain': 'all'},
    {'name': 'AP',  'type': 'ensemble',      'members': 20, 'is_daily': True,
     'path_template': ".../{init_str}/D{fs:02d}/TPE{mbr:02d}...", 'grid_domain': 'land'},
    {'name': 'APPM', 'type': 'deterministic', 'members': 1, ...},
]

RUN_PARAMS = {
    'fday_s': 1, 'acc_day': 7,              # 週：D01–D07
    'verify_domain': 'land',                # 校驗範圍
    'missing_rule': 'strict_day',           # 缺值規則
    'exclude_grid_file': './GRIDinfo/ANA_outside.csv',   # 排除 ANA 範圍外格點
}
SEASON_MONTHS = {'Spring': [2, 3, 4], 'Mei-Yu': [5, 6], 'Summer': [7, 8, 9],
                 'Autumn': [10, 11], 'Winter': [12, 1]}
```

**2. 嚴格共同樣本：確保各來源比較的是同一組樣本**

不同來源的缺值日期不同，若各自剔除，比較的樣本就不一致，差異可能來自樣本而非方法。因此任一來源在校驗範圍內有缺值，該日期對所有來源一起剔除，並記錄剔除原因供 QC 報告統計。

```python
grid_missing = []
for src in config.SOURCES:
    members, err = load_source_members(src, curr, provider)
    if err:                                   # 檔案缺失或損壞
        return reject_file(err, src['name'])
    for m, x in enumerate(members, start=1):
        n_miss = int(np.count_nonzero(np.isnan(x[domain])))
        if n_miss:
            grid_missing.append({'source': src['name'], 'n_missing': n_miss})

if grid_missing and rule == 'strict_day':     # 任一來源缺值 → 整天剔除
    return (d_str, False, "格點缺值 (嚴格共同樣本)", grid_missing)
```

**3. 同日配對 bootstrap：判斷差異是否顯著**

比較後處理方法與 ANA 時，只用兩者都有值的日期，並以同一組重抽索引同時抽兩邊，保留同日配對關係；再依中位數差的信賴區間是否跨過 0 判斷顯著性。

```python
common = v.index.intersection(base[col].dropna().index)       # 同一組日期
a, b = v.loc[common].values, base.loc[common, col].values
idx = rng.integers(0, len(common), size=(N_BOOT, len(common)))  # 兩邊共用索引
diff = np.median(a[idx], axis=1) - np.median(b[idx], axis=1)

lo95, hi95 = np.percentile(diff, [2.5, 97.5])
lo99, hi99 = np.percentile(diff, [0.5, 99.5])
sig = 'p<0.01' if (lo99 > 0 or hi99 < 0) else ('p<0.05' if (lo95 > 0 or hi95 < 0) else 'n.s.')
```

---

## 第二部分：校驗成果展示

*AI-Assisted Research Presentation (Developed with Claude Code)*

將第一部分產出的校驗結果與校驗圖，整理成簡報式互動網頁，用於會議報告與技術評估。網頁本身不進行校驗計算，只讀取第一部分產生的數據與圖片。

本部分由 Claude Code 開發網頁程式與版面；開發者負責內容修訂、科學論述把關與網頁設計指導（例如頁面架構、敘事順序、易讀性與無障礙需求）。

![網頁操作示意](docs/walkthrough.gif)

### 呈現方式

- 主線依「溫度週 → 溫度月 → 降雨週 → 降雨月」排列，每段結尾有一頁小節，最後是決策建議與總結。
- 每頁一個結論標題，搭配原始校驗圖與關鍵數字。
- 以點選切換時間尺度、季節、門檻與個案日期。
- 字級可放大，方便投影報告。

### 網頁截圖

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/01_cover.png" width="100%" alt="封面"><br>封面</td>
    <td width="50%"><img src="docs/screenshots/02_summary.png" width="100%" alt="決策建議摘要"><br>決策建議摘要</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/03_temp_error.png" width="100%" alt="溫度誤差"><br>溫度誤差（bootstrap 信賴區間）</td>
    <td width="50%"><img src="docs/screenshots/04_temp_section_summary.png" width="100%" alt="小節"><br>小節與距平相關表</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/05_rain_reliability.png" width="100%" alt="降雨可信度圖"><br>降雨可信度圖</td>
    <td width="50%"><img src="docs/screenshots/06_rain_rpss.png" width="100%" alt="三分類 RPSS"><br>三分類 RPSS</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/07_rain_ranking.png" width="100%" alt="決定性方法整體比較"><br>決定性方法整體比較</td>
    <td width="50%"><img src="docs/screenshots/08_case_temperature.png" width="100%" alt="個案比較圖"><br>個案比較圖</td>
  </tr>
</table>

---

## 團隊

統計應用小組

## 使用聲明

本 repo 為研發成果展示，完整程式碼與資料不對外提供；文字、圖表與程式片段未附開放授權，如需引用請先與作者聯繫。
