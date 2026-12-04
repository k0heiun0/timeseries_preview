# データ

講義のノートブックが、このフォルダのCSVを公開リポジトリのURLから読みます。
どれも、Rのパッケージに付属するデータを書き出したもので、書き出したスクリプトは講義資料のリポジトリにあります。

| ファイル | 中身 | 使う回 | 出典（Rのパッケージ、ライセンス） |
| --- | --- | --- | --- |
| `us_change.csv` | 米国の経済指標の変化率。四半期ごと、1970 Q1〜2019 Q2 | 第5回、第11回 | fpp3（R. J. Hyndman ほか）、GPL-3 |
| `vic_elec_daily.csv` | オーストラリアのビクトリア州の電力需要を、1日ごとにまとめたもの | 第15回 | tsibbledata（M. O'Hara-Wild ほか）、GPL-3 |
| `tourism.csv` | オーストラリアの国内旅行（泊まりがけの旅行の回数、千回）。四半期ごと、地域 × 目的の304系列 | 第15回 | tsibbledata（M. O'Hara-Wild ほか）、GPL-3 |
| `running.csv` | 1人のランナーの2013年6月の記録のうち2回分（`runs` の9番と11番）。約1秒ごとの速度、心拍数、高度 | 第14回 | trackeR（I. Kosmidis, H. Frick, R. Hornak）、GPL-3 |

`running.csv` の列：`session`（`trackeR::runs` の番号）、`time`（記録の始まりからの秒）、`speed`（m/s）、`heart_rate`（拍/分、欠測は `NA`）、`altitude`（m）。
記録が止まった区間の前後には、trackeR が入れた「速度0、心拍数は欠測」の行があります。

文献：Frick, H. and Kosmidis, I. (2017). trackeR: Infrastructure for Running and Cycling Data from GPS-Enabled Tracking Devices in R. *Journal of Statistical Software*, 82(7), 1–29.
