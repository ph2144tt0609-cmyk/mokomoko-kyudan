# 95_もこもこ球団

子ども向けブラウザ野球ゲーム。**`index.html` 1ファイル完結**（HTML/CSS/JS のみ、外部依存なし）。

## 構成・設計の要点
- 画面は `.screen` の表示切替（`showScreen(id)`）。タイトル / メンバー / 編集 / あそびかた / リーグ / 試合 / 結果。
- 試合は3イニング制。`top`=もこもこ攻撃（バッティング）、`bottom`=あいて攻撃（もこもこ守備＝ピッチング）。
- **ゲージ判定**: `setupGauge(meet, isBat, pitch)` がゾーン幅と速度を決め、`GAME.gauge` に `perf/good/cont`（中心からの距離しきい値）を保存。`doSwing`/`doPitch` はこのしきい値で結果判定するので、見た目のゾーンと判定が必ず一致する。
- **球種** `PITCHES`: `spd`=ゲージ速度倍率, `curve`=動きの非線形さ(0=等速三角波/1=サイン波で中央が速い), `w`=ゾーン幅倍率。`gaugePos(g)` が位相 `a` から位置を計算。
- **難易度** `DIFFICULTY`（4段階）: `mult`=相手の強さ, `speed`=ゲージ速度, `zone`=ゾーン幅。`diffIdx` を `localStorage(mokomoko_diff_v1)` に保存。
- **チーム編集**: `TEAM` は `localStorage(mokomoko_team_v1)` から読み込み（無ければ `DEFAULT_TEAM`）。編集画面で name/face/power/meet を変更。位置(pos)は固定。
- 進捗（優勝・勝数・HR・撃破済み）は `localStorage(mokomoko_v1)`。

## 開発メモ
- localStorage キーを変える場合は読み書き両方を更新すること。
- 難易度・球種のバランスは `DIFFICULTY` と `PITCHES`、`setupGauge` の係数で調整。
- 動作確認: `python -m http.server 8095` → ブラウザ。バックグラウンドタブだと `requestAnimationFrame` が止まりゲージ/打球アニメが進まないため、検証時はタブを前面にするか、ロジックを直接呼ぶ。

## 公開（Netlifyで自動デプロイ）
- 公開URL: **https://mokomoko-kyudan.netlify.app**（友達に配れる共有URL）
- Netlify project: `mokomoko-kyudan` / siteId `38e96d54-1991-4a0f-b342-db90242ccf29`
- デプロイは Netlify MCP（`deploy-site`）で取得したコマンドを実行する。
- **重要な落とし穴**: このフォルダは Google Drive マウント上＋パスに日本語/スペースを含むため、ここから直接デプロイすると zip 化に失敗する（`zip: not a valid zip file`）。
  - **回避策**: ローカルのASCIIパス `C:\Users\t-tan\mokomoko-deploy` に `index.html` と `netlify.toml` をコピーし、そこへ `cd` してデプロイコマンドを実行する。
  - 再デプロイ手順: ①最新の index.html を上記フォルダへ上書きコピー → ②Netlify MCP の deploy-site で siteId 指定 → ③返ってきた `npx ...` を `C:\Users\t-tan\mokomoko-deploy` 内で実行。
- GitHub Pages でも公開可能（`index.html` をリポジトリ直下、main の root を Pages ソースに）。ただし push には GitHub 認証が必要。
