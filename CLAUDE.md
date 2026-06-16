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

## 公開
GitHub Pages で公開（友達に配れる共有URL）。`index.html` をリポジトリ直下に置き、main ブランチの root を Pages のソースにする。
