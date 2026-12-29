# Yokosuka eGeneration（YeG）旧公式サイト

横須賀の eスポーツ推進団体 **YeG** の旧公式サイトと、団体の Discord サーバー向けに作った運営ボットのリポジトリです。

サイトは 2026-12 に新しいドメインへ移転しました。このリポジトリの公開ページ（https://tellurium587465.github.io/esports-yokosuka/）は、移転案内を表示して新しいサイトへ自動で移動します。

- 現在の公式サイト: https://yokosukaegeneration.com/
- YeSF 2026 特設ページ（VALORANT オフライン大会、2026-11-03 開催）: [`yesf/`](yesf/)

## 中身

| パス | 内容 |
|---|---|
| `index.html` / `news.html` / `valorant.html` | 公式サイト本体（ビルド不要の静的 HTML） |
| `yesf/` | 大会特設ページ（詳細は [yesf/README.md](yesf/README.md)） |
| `bot.py` | Discord ボット。ランクの自己申告パネル、高校ロールと入学年次ロールからの学校・学年の取得、サイトの勢力図が読み込む `data.json` への保存 |
| `.github/workflows/bot.yml` | ボットを GitHub Actions 上で常駐させる（5 時間ごとに再起動）。2026-12 から停止中 |
| `.github/workflows/deploy*.yml` | `summary.json` などの更新を GitHub Pages に反映 |
| `proposal/` | サイト改修時に作ったデザイン案 |

## 技術

HTML / CSS / JavaScript · Python（discord.py, aiohttp）· GitHub Actions · GitHub Pages
