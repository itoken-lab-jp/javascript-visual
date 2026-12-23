# サンプルのコード

編集の画面の「サンプルを選択」と同じコード。横棒は書式の「コード」の既定値（SKILL.md の「サンプル」）。形や機能を作るときは、近いサンプルを探して書き方を合わせる。複数を組み合わせてもよい。

1. 集合縦棒：項目 ＋ 数値（1 つ以上）
2. 積み上げ縦棒：項目 ＋ 数値（2 つ以上）
3. 折れ線：項目（月など）＋ 数値（1 つ以上）
4. 面：項目（月など）＋ 数値（1 つ以上）
5. 縦棒と折れ線：項目 ＋ 数値（縦棒・折れ線の順に 2 つ以上）
6. 積み上げ縦棒と折れ線：項目 ＋ 凡例（任意）＋ 棒の数値 ＋「率の分子」「率の分母」のメジャー
7. ウォーターフォール：項目（＋段階）＋ 金額
8. ドーナツ：項目 ＋ 数値 1 つ
9. 散布図：詳細 ＋ 数値（横・縦の順に 2 つ。3 つ目で点の大きさ）
10. 表：表示する列をすべて
11. 比較縦棒：項目 ＋ 数値（手前・奥の順に 2 つ以上）
12. パレート図：項目 ＋ 数値 1 つ
13. KPI カード：数値（1 つ以上）＋ 期間（月など、任意）
14. KPI と推移：日付 ＋ 数値（1 つ以上。「売上実績」「売上計画」のような組にすると比較を表示）
15. 内訳の表：項目（1 つ以上。2 つ以上は階層）＋ 数値（1 つ以上。「売上実績」「売上計画」のような組にすると比較を表示）
16. 階層軸の縦棒：年度・四半期・月など ＋ 数値 1 つ
17. 比較表：項目 ＋ 数値 2 つ（比べる値・基準の順）
18. マトリックス（小計）：「行の階層（小計あり）」にレベルの列、「値（ハイライトを受ける）」にメジャー
19. 月次の損益表：区分・科目・月・シナリオ ＋ 金額
20. 期間比較表：科目（上のレベルから 1〜3 列）＋ 数値 2 つ（前期・当期の順）＋ 並び順（任意）
21. 縦結合の表：項目（2 列以上。地域・店舗など）＋ 数値（1 つ以上）＋ 並び順（任意）
22. 月次推移表：項目（1〜2 列）＋ 日付 ＋ 数値 1 つ ＋ 並び順（任意）
23. ダンベル：項目 ＋ 数値 2 つ（前・後の順）
24. カレンダーヒートマップ：日付 ＋ 数値 1 つ
25. ガント：タスク（＋フェーズ）＋ 開始・終了の日付（＋進捗）
26. スモールマルチプル：分ける列（国など）＋ 項目（月など）＋ 数値 1 つ
27. 範囲を拡大する時系列：日付 ＋ 数値 1 つ
28. なげなわ選択の散布図：詳細 ＋ 凡例（任意）＋ 数値（横・縦の順に 2 つ。3 つ目で点の大きさ）
29. 経営サマリー：「行の階層（小計あり）」に 区分（地域など）→ 日付（月まで展開）、「値」に 売上・計画・計画比 のメジャー
30. 予実の損益：並び順 ＋ 科目 ＋ 区分（収益・費用）＋ 数値（計画・実績の順に 2 つ）
31. 現場の監視：対象（ラインなど）＋ 日時 ＋ 数値 1 つ（稼働率など）
32. 分析の作業台：詳細 ＋ 凡例（任意）＋ 数値（横・縦の順に 2 つ）

## 集合縦棒

必要なフィールド：項目 ＋ 数値（1 つ以上）

```js
// 集合縦棒（標準の既定の見た目）。列：項目（文字か日付の列）1 つ、数値を 1 つ以上（2 つ以上なら凡例）
// 定数線（任意）：「X 軸の定数線」という名前のメジャーを追加すると、値を返した項目に縦の線を引く（実績と見込みの境目など）。
// 「Y 軸の定数線」という名前のメジャーを追加すると、その値に横の線を引く（目標など）。フィールドの名前はビジュアルの中で変更できる
// 軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const X_LINE = "X 軸の定数線", Y_LINE = "Y 軸の定数線";
const X_LINE_POSITION = "before"; // 線を引く場所："before"（項目の前＝期の境目）・"center"・"after"
const X_LINE_SHADE = "after";     // 網掛け領域："after"（線より後ろ）・"before"・null（なし）
const X_LINE_LABEL = "見込";      // 線のラベル（"" なら表示しない）
const Y_LINE_LABEL = "目標";      // 横の線のラベル（値の前に付ける。"" なら値だけ）
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure && c.name !== X_LINE && c.name !== Y_LINE);
const xLine = ctx.data.columns.find(c => c.name === X_LINE), yLine = ctx.data.columns.find(c => c.name === Y_LINE);
if (!cat || !nums.length) return ctx.message("項目（文字か日付の列）と数値を追加してください");
const F = ctx.fonts;
const legend = nums.length > 1 ? ctx.legend(nums.map(c => ({ key: c.name, color: ctx.color(c.name) }))) : { height: 0, isHidden: () => false };
const series = nums.filter(c => !legend.isHidden(c.name));
const rows = ctx.data.rows;
const target = yLine ? rows.map(r => r[yLine.name]).find(v => v != null) : null;
const values = rows.flatMap(r => series.map(c => r[c.name] ?? 0)).concat(target != null ? [target] : []);
// 枠：項目 1 つの幅が 20px より狭くなるなら横にスクロール（標準の最小カテゴリ幅と同じ）
const chart = ctx.cartesian({
  rows, category: cat.name, min: d3.min(values) ?? 0, max: d3.max(values) ?? 0,
  column: series[0].name, title: series.map(c => c.name).join("、"), top: legend.height,
});
const { plot, y, center, step } = chart;
const band = step * 0.8, xs = d3.scaleBand().domain(series.map(c => c.name)).range([-band / 2, band / 2]);
rows.forEach(r => {
  const i = chart.indexOf(r);
  series.forEach(c => {
    const v = r[c.name] ?? 0, y0 = y(0), y1 = y(v);
    plot.append("path")
      .attr("d", ctx.barPath({ x: center(i) + xs(c.name), y: Math.min(y0, y1), width: xs.bandwidth(), height: Math.abs(y1 - y0), corner: "square", end: v < 0 ? "bottom" : "top" }))
      .call(ctx.paint, c.name).attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
      .on("click", e => ctx.select(r, e))
      .on("contextmenu", e => ctx.contextMenu(r, e))
      .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
      .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${c.name} ${ctx.format(v, c.name)}`));
  });
});
// X 軸の定数線：値を返した項目に縦の線（網掛け領域は棒の下に見えるよう薄く）。Y 軸の定数線：目標の値に横の線
const lineColor = ctx.highContrast ? ctx.theme.text : ctx.theme.bad;
const halo = sel => sel.attr("stroke", ctx.theme.background).attr("stroke-width", 3).attr("stroke-linejoin", "round").attr("paint-order", "stroke").attr("pointer-events", "none");
if (xLine) rows.forEach(r => {
  if (r[xLine.name] == null) return;
  const i = chart.indexOf(r);
  const lx = X_LINE_POSITION === "center" ? center(i) : X_LINE_POSITION === "after" ? center(i) + step / 2 : center(i) - step / 2;
  if (X_LINE_SHADE) plot.insert("rect", ":first-child").attr("x", X_LINE_SHADE === "after" ? lx : 0).attr("y", chart.top)
    .attr("width", X_LINE_SHADE === "after" ? chart.width - lx : lx).attr("height", chart.bottom - chart.top)
    .attr("fill", ctx.highContrast ? "none" : ctx.theme.band).attr("pointer-events", "none");
  plot.append("line").attr("x1", lx).attr("x2", lx).attr("y1", chart.top).attr("y2", chart.bottom).attr("stroke", lineColor).attr("stroke-dasharray", "4 3").attr("pointer-events", "none");
  if (X_LINE_LABEL && chart.show.labels) plot.append("text").attr("x", lx + 4).attr("y", chart.top + F.label.size).style("font", F.label.css).attr("fill", lineColor).call(halo).text(X_LINE_LABEL);
});
if (target != null) {
  plot.append("line").attr("x1", 0).attr("x2", chart.width).attr("y1", y(target)).attr("y2", y(target)).attr("stroke", lineColor).attr("stroke-dasharray", "4 3").attr("pointer-events", "none");
  // ラベルは右端の線の上。棒と重なっても読めるよう、背景の色の縁取りを付ける
  if (chart.show.labels) plot.append("text").attr("x", chart.width - 2).attr("y", y(target) - 4).attr("text-anchor", "end").style("font", F.label.css).attr("fill", lineColor).call(halo)
    .text(`${Y_LINE_LABEL ? Y_LINE_LABEL + " " : ""}${chart.valueAxis.unit.label(target)}`);
}
```

## 積み上げ縦棒

必要なフィールド：項目 ＋ 数値（2 つ以上）

```js
// 積み上げ縦棒（標準の既定の見た目）。列：項目（文字か日付の列）1 つ、数値を 2 つ以上（下から追加した順に積み上げる。負の値は 0 から下へ積む）
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !nums.length) return ctx.message("項目（文字か日付の列）と数値を追加してください");
const legend = nums.length > 1 ? ctx.legend(nums.map(c => ({ key: c.name, color: ctx.color(c.name) }))) : { height: 0, isHidden: () => false };
const series = nums.filter(c => !legend.isHidden(c.name));
const rows = ctx.data.rows;
// 正と負を分けて積む（標準と同じ）
const stacked = rows.map(r => {
  let up = 0, down = 0;
  return series.map(c => {
    const v = r[c.name] ?? 0;
    const from = v >= 0 ? up : down;
    if (v >= 0) up += v; else down += v;
    return { c, v, from, to: from + v };
  });
});
const values = stacked.flat().flatMap(d => [d.from, d.to]);
// 軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const chart = ctx.cartesian({ rows, category: cat.name, min: d3.min(values) ?? 0, max: d3.max(values) ?? 0, column: series[0].name, title: series.map(c => c.name).join("、"), top: legend.height });
const { plot, y, center, step } = chart;
rows.forEach((r, i) => {
  const cx = center(chart.indexOf(r)), band = step * 0.8;
  stacked[i].forEach(({ c, v, from, to }) => {
    const y0 = y(from), y1 = y(to);
    plot.append("path")
      .attr("d", ctx.barPath({ x: cx - band / 2, y: Math.min(y0, y1), width: band, height: Math.abs(y1 - y0), corner: "square", end: v < 0 ? "bottom" : "top" }))
      .call(ctx.paint, c.name).attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
      .on("click", e => ctx.select(r, e))
      .on("contextmenu", e => ctx.contextMenu(r, e))
      .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
      .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${c.name} ${ctx.format(v, c.name)}`));
  });
});
```

## 折れ線

必要なフィールド：項目（月など）＋ 数値（1 つ以上）

```js
// 折れ線（標準の既定の見た目：線の幅 3px、マーカーなし）。列：項目（文字か日付の列。月などの順）1 つ、数値を 1 つ以上
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !nums.length) return ctx.message("項目（文字か日付の列）と数値を追加してください");
const legend = nums.length > 1 ? ctx.legend(nums.map(c => ({ key: c.name, color: ctx.color(c.name), shape: "line" }))) : { height: 0, isHidden: () => false };
const series = nums.filter(c => !legend.isHidden(c.name));
const rows = ctx.data.rows;
const values = rows.flatMap(r => series.map(c => r[c.name] ?? 0));
// 軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const chart = ctx.cartesian({ rows, category: cat.name, min: d3.min(values) ?? 0, max: d3.max(values) ?? 0, column: series[0].name, title: series.map(c => c.name).join("、"), top: legend.height });
const { plot, y, center, step } = chart;
const cx = r => center(chart.indexOf(r));
series.forEach(c => {
  const path = d3.line().defined(r => r[c.name] != null).x(cx).y(r => y(r[c.name]));
  plot.append("path").attr("d", path(rows)).attr("fill", "none").call(ctx.paint, c.name, "line").attr("stroke-width", 3).attr("stroke-linejoin", "round");
});
// 項目ごとの透明な領域で、選択・ツールヒント・右クリックを受ける（線の上に乗らなくてよい）
rows.forEach(r => {
  plot.append("rect").attr("x", cx(r) - step / 2).attr("y", chart.top).attr("width", step).attr("height", chart.bottom - chart.top).attr("fill", "transparent")
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ` + series.map(c => `${c.name} ${ctx.format(r[c.name], c.name)}`).join("、")));
});
// 選んだ項目に点を出す（何も選んでいなければ出さない）
if (rows.some(r => !ctx.isSelected(r))) rows.forEach(r => {
  if (ctx.isSelected(r)) series.forEach(c => r[c.name] != null && plot.append("circle").attr("cx", cx(r)).attr("cy", y(r[c.name])).attr("r", 4).call(ctx.paint, c.name));
});
```

## 面

必要なフィールド：項目（月など）＋ 数値（1 つ以上）

```js
// 面グラフ（標準の既定の見た目：塗りの透明度 60%、線の幅 3px）。列：項目（文字か日付の列。月などの順）1 つ、数値を 1 つ以上
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !nums.length) return ctx.message("項目（文字か日付の列）と数値を追加してください");
const legend = nums.length > 1 ? ctx.legend(nums.map(c => ({ key: c.name, color: ctx.color(c.name), shape: "line" }))) : { height: 0, isHidden: () => false };
const series = nums.filter(c => !legend.isHidden(c.name));
const rows = ctx.data.rows;
const values = rows.flatMap(r => series.map(c => r[c.name] ?? 0));
// 軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const chart = ctx.cartesian({ rows, category: cat.name, min: d3.min(values) ?? 0, max: d3.max(values) ?? 0, column: series[0].name, title: series.map(c => c.name).join("、"), top: legend.height });
const { plot, y, center, step } = chart;
const cx = r => center(chart.indexOf(r));
series.forEach(c => {
  const defined = r => r[c.name] != null;
  const area = d3.area().defined(defined).x(cx).y0(y(0)).y1(r => y(r[c.name]));
  const path = d3.line().defined(defined).x(cx).y(r => y(r[c.name]));
  plot.append("path").attr("d", area(rows)).attr("fill", ctx.color(c.name)).attr("fill-opacity", ctx.highContrast ? 0.12 : 0.4); // 面は薄く塗るだけ（系列は線の模様で区別する）
  plot.append("path").attr("d", path(rows)).attr("fill", "none").call(ctx.paint, c.name, "line").attr("stroke-width", 3).attr("stroke-linejoin", "round");
});
// 項目ごとの透明な領域で、選択・ツールヒント・右クリックを受ける（線の上に乗らなくてよい）
rows.forEach(r => {
  plot.append("rect").attr("x", cx(r) - step / 2).attr("y", chart.top).attr("width", step).attr("height", chart.bottom - chart.top).attr("fill", "transparent")
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ` + series.map(c => `${c.name} ${ctx.format(r[c.name], c.name)}`).join("、")));
});
// 選んだ項目に点を出す（何も選んでいなければ出さない）
if (rows.some(r => !ctx.isSelected(r))) rows.forEach(r => {
  if (ctx.isSelected(r)) series.forEach(c => r[c.name] != null && plot.append("circle").attr("cx", cx(r)).attr("cy", y(r[c.name])).attr("r", 4).call(ctx.paint, c.name));
});
```

## 縦棒と折れ線

必要なフィールド：項目 ＋ 数値（縦棒・折れ線の順に 2 つ以上）

```js
// 縦棒と折れ線（標準の「折れ線グラフおよび集合縦棒グラフ」の既定）。列：項目（文字か日付の列）1 つ、数値を 2 つ以上。
// 1 つ目の数値を縦棒（左の軸）、2 つ目以降を折れ線（右の第 2 軸）にする
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || nums.length < 2) return ctx.message("項目（文字か日付の列）と、数値を 2 つ以上（縦棒・折れ線の順）追加してください");
const legend = ctx.legend(nums.map((c, k) => ({ key: c.name, color: ctx.color(c.name), shape: k === 0 ? "circle" : "line" })));
const barCol = legend.isHidden(nums[0].name) ? null : nums[0];
const lines = nums.slice(1).filter(c => !legend.isHidden(c.name));
const series = barCol ? [barCol] : [];
const rows = ctx.data.rows;
const values = rows.flatMap(r => series.map(c => r[c.name] ?? 0)).concat(0);
const lineValues = rows.flatMap(r => lines.map(c => r[c.name])).filter(v => v != null).concat(0);
// 軸・第 2 軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const chart = ctx.cartesian({
  rows, category: cat.name, min: d3.min(values), max: d3.max(values), column: (barCol ?? nums[0]).name, title: nums[0].name, top: legend.height,
  right: lines.length ? { min: d3.min(lineValues), max: d3.max(lineValues), column: lines[0].name, title: lines.map(c => c.name).join("、") } : undefined,
});
const { plot, y, y2, center, step } = chart;
const cx = r => center(chart.indexOf(r));
const band = step * 0.8, xs = d3.scaleBand().domain(series.map(c => c.name)).range([-band / 2, band / 2]);
rows.forEach(r => {
  series.forEach(c => {
    const v = r[c.name] ?? 0, y0 = y(0), y1 = y(v);
    plot.append("path")
      .attr("d", ctx.barPath({ x: cx(r) + xs(c.name), y: Math.min(y0, y1), width: xs.bandwidth(), height: Math.abs(y1 - y0), corner: "square", end: v < 0 ? "bottom" : "top" }))
      .call(ctx.paint, c.name).attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
      .on("click", e => ctx.select(r, e))
      .on("contextmenu", e => ctx.contextMenu(r, e))
      .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
      .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${c.name} ${ctx.format(v, c.name)}`));
  });
});
// 折れ線（線の幅 3px）。項目の中央を結ぶ。右の第 2 軸（y2）で位置を決める
lines.forEach(c => {
  const path = d3.line().defined(r => r[c.name] != null).x(cx).y(r => y2(r[c.name]));
  plot.append("path").attr("d", path(rows)).attr("fill", "none").call(ctx.paint, c.name, "line").attr("stroke-width", 3).attr("stroke-linejoin", "round").attr("pointer-events", "none");
});
```

## 積み上げ縦棒と折れ線

必要なフィールド：項目 ＋ 凡例（任意）＋ 棒の数値 ＋「率の分子」「率の分母」のメジャー

```js
// 積み上げ縦棒と折れ線（標準の「折れ線グラフおよび積み上げ縦棒グラフ」の形）。
// 列：項目（文字の列。月など）、凡例（2 つ目の文字の列。製品など）、棒の数値 1 つ、「率の分子」「率の分母」という名前のメジャー。
// 折れ線は項目全体の率（分子の合計 ÷ 分母の合計）。行は 項目 × 凡例 ごとに渡されるので、率のメジャーを受け取っても
// 項目全体の率にはならない（凡例ごとの率を合計・平均しても出せない）。分子と分母を受け取り、まとめてから ctx.rate で割る。
// 右上の「累計」で、棒は累計、折れ線は 分子の累計 ÷ 分母の累計 にする（率の累計は分子・分母を別々に累計してから割る）
const NUMERATOR = "率の分子", DENOMINATOR = "率の分母", LINE_NAME = "率";
const texts = ctx.data.columns.filter(c => !c.isMeasure);
const numCol = ctx.data.columns.find(c => c.name === NUMERATOR), denCol = ctx.data.columns.find(c => c.name === DENOMINATOR);
const bar = ctx.data.columns.find(c => c.isMeasure && c !== numCol && c !== denCol);
if (!texts.length || !bar || !numCol || !denCol) return ctx.message(`項目（文字か日付の列）、凡例（任意）、棒の数値 1 つと、「${NUMERATOR}」「${DENOMINATOR}」という名前のメジャーを追加してください`);
const [cat, leg] = texts;
const F = ctx.fonts, th = ctx.theme, RIGHT = 10;
const cumulative = ctx.toggle("cumulative", "累計");

// 項目 × 凡例 の行を、項目ごとにまとめる（棒は凡例ごとの値、折れ線は分子・分母の合計）
const groups = d3.groups(ctx.data.rows, r => ctx.format(r[cat.name], cat.name));
const keys = leg ? [...new Set(ctx.data.rows.map(r => ctx.format(r[leg.name], leg.name)))] : [bar.name];
const legend = ctx.legend([...keys.map(k => ({ key: k, color: ctx.color(k) })), { key: LINE_NAME, color: th.text, shape: "line" }], { title: leg?.name });
const shownKeys = keys.filter(k => !legend.isHidden(k));
const items = groups.map(([name, rows]) => ({
  name, rows,
  values: new Map(shownKeys.map(k => [k, d3.sum(rows.filter(r => !leg || ctx.format(r[leg.name], leg.name) === k), r => r[bar.name] ?? 0)])),
  num: d3.sum(rows, r => r[numCol.name] ?? 0),
  den: d3.sum(rows, r => r[denCol.name] ?? 0),
}));
// 累計：棒は凡例ごとに、率は分子と分母を別々に累計してから割る
if (cumulative) {
  const run = new Map(shownKeys.map(k => [k, 0]));
  let num = 0, den = 0;
  items.forEach(it => {
    shownKeys.forEach(k => { run.set(k, run.get(k) + it.values.get(k)); it.values.set(k, run.get(k)); });
    num += it.num; den += it.den; it.num = num; it.den = den;
  });
}
items.forEach(it => { it.rate = ctx.rate(it.num, it.den); });

// 軸：左は棒（積み上げ）、右は率（%）
const totals = items.map(it => d3.sum(shownKeys, k => Math.max(0, it.values.get(k))));
const rates = items.map(it => it.rate).filter(v => v != null);
const pct = d3.format(".0%"), pct1 = d3.format(".1%");
// 軸・右の % の軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う（項目の並びは items と同じ）
const chart = ctx.cartesian({
  rows: ctx.data.rows, category: cat.name, min: 0, max: d3.max(totals) ?? 0, column: bar.name, title: bar.name, top: legend.height + ctx.toolbarHeight,
  right: { min: Math.min(0, d3.min(rates) ?? 0), max: d3.max(rates) ?? 1, title: LINE_NAME, format: pct },
});
const { plot, y, y2, center, step } = chart;
const cx = i => center(i), band = step * 0.8;

// 棒（凡例ごとに積み上げ）。クリックするとその項目 × 凡例の行を選択する
items.forEach((it, i) => {
  let up = 0;
  shownKeys.forEach(k => {
    const v = Math.max(0, it.values.get(k)), from = up; up += v;
    const rows = leg ? it.rows.filter(r => ctx.format(r[leg.name], leg.name) === k) : it.rows;
    plot.append("path")
      .attr("d", ctx.barPath({ x: cx(i) - band / 2, y: y(up), width: band, height: y(from) - y(up), corner: "square" }))
      .call(ctx.paint, k).attr("opacity", rows.length && ctx.isSelected(rows) ? 1 : 0.4)
      .on("click", e => ctx.select(rows, e))
      .on("contextmenu", e => ctx.contextMenu(rows[0], e))
      .on("mousemove", e => rows[0] && ctx.tooltip(rows[0], e)).on("mouseleave", () => ctx.hideTooltip())
      .call(sel => ctx.keyboard(sel, rows, `${it.name} ${k} ${ctx.format(v, bar.name)}`));
  });
});
// 折れ線（項目全体の率）。率が出ない項目（分母が 0 以下）は線を切る
if (!legend.isHidden(LINE_NAME)) {
  plot.append("path").attr("d", d3.line().defined(it => it.rate != null).x((_, i) => cx(i)).y(it => y2(it.rate))(items))
    .attr("fill", "none").call(ctx.paint, LINE_NAME, "line", th.text).attr("stroke-width", 3).attr("stroke-linejoin", "round").attr("pointer-events", "none");
  items.forEach((it, i) => {
    if (it.rate == null) return;
    plot.append("circle").attr("cx", cx(i)).attr("cy", y2(it.rate)).attr("r", 3.5).attr("fill", th.text).attr("pointer-events", "none");
  });
  // 最後の点にだけ値を表示する
  const last = items.map((it, i) => [it, i]).filter(([it]) => it.rate != null).pop();
  if (last && chart.show.labels) plot.append("text").attr("x", cx(last[1])).attr("y", y2(last[0].rate) - 8).attr("text-anchor", "end").style("font", F.label.css).attr("fill", F.label.color).text(pct1(last[0].rate));
}
```

## ウォーターフォール

必要なフィールド：項目（＋段階）＋ 金額

```js
// ウォーターフォール。ctx.text・ctx.unit・ctx.barLabel・ctx.valueAxis と ctx.theme で描画する
// 列：1 つ目の文字の列 = 項目、2 つ目の文字の列（あれば）= 段階、1 つ目の数の列 = 金額
const texts = ctx.data.columns.filter(c => !c.isMeasure);
const num = ctx.data.columns.find(c => c.isMeasure);
if (!texts.length || !num) { ctx.message("項目の列と金額の列を追加してください"); return; }
const cat = texts[0].name, stage = texts[1] ? texts[1].name : null;
const SIZE = 12, th = ctx.theme, hc = ctx.highContrast;

// 棒を組む：増減の棒、段階が変わる所で小計、最後に合計
const bars = [];
let run = 0;
ctx.data.rows.forEach((r, i) => {
  const v = r[num.name] ?? 0;
  bars.push({ kind: v >= 0 ? "up" : "down", name: r[cat], from: run, to: run + v, value: v, row: r });
  run += v;
  const next = ctx.data.rows[i + 1];
  if (stage && r[stage] && (!next || next[stage] !== r[stage])) bars.push({ kind: "total", name: r[stage], from: 0, to: run, value: run });
});
if (!stage || bars[bars.length - 1].kind !== "total") bars.push({ kind: "total", name: "合計", from: 0, to: run, value: run });

// 意味の色：合計はテーマの 1 色目（先に呼ぶ）、増加・減少はテーマの良い・悪い
const fill = { total: ctx.color("total"), up: th.good, down: th.bad };

// 凡例（上）
const legend = [["増加", "up"], ["減少", "down"], ["合計", "total"]];
const legendH = SIZE + 10;

// 項目名：入らなければ斜めにし、長すぎれば「…」で切る
const plotW0 = ctx.width - 8;
const band0 = plotW0 / bars.length * 0.75;
const nameW = d3.max(bars, b => ctx.text.width(String(b.name), SIZE)) ?? 0;
const slant = nameW > band0;
const maxSlant = Math.min(ctx.height * 0.3, 120);
const nameOf = b => slant ? ctx.text.fit(String(b.name), maxSlant / Math.SQRT1_2 - 4, SIZE) : ctx.text.fit(String(b.name), band0, SIZE);
const bottom = slant ? Math.min(maxSlant, nameW * Math.SQRT1_2) + SIZE + 6 : SIZE + 10;

// 値の軸（ctx.valueAxis：高さで目盛りの本数・切りのいい範囲・自動の単位。作品と同じ）。上は外側のラベルと単位の行の余白を空ける
const TICK = SIZE - 1;
const top = legendH + TICK + 12;
const va = ctx.valueAxis({ min: d3.min(bars, b => Math.min(b.from, b.to)), max: d3.max(bars, b => Math.max(b.from, b.to)), length: ctx.height - top - bottom, size: TICK, column: num.name });
const labelOf = b => (b.kind === "up" ? "+" : "") + va.unit.format(b.value); // 単位の語は軸の上に一度だけ（作品と同じ）
const titleW = TICK + 8; // 軸のタイトル（縦書き）の列
const m = { l: titleW + va.width + 6, r: 8, t: top, b: bottom };
const svg = ctx.svg().style("font-family", ctx.text.family);
const x = d3.scaleBand().domain(bars.map((b, i) => i)).range([m.l, ctx.width - m.r]).padding(0.25);
const y = d3.scaleLinear().domain(va.domain).range([ctx.height - m.b, m.t]);

// 目盛り線・目盛り・単位（目盛りの列の上）・軸のタイトル（列の名前）
const grid = svg.append("g");
grid.selectAll("line").data(va.ticks).join("line").attr("x1", m.l).attr("x2", ctx.width - m.r)
  .attr("y1", t => y(t)).attr("y2", t => y(t)).attr("stroke", th.line);
grid.selectAll("text").data(va.ticks).join("text").attr("x", m.l - 6).attr("y", t => y(t)).attr("dy", "0.35em")
  .attr("text-anchor", "end").attr("font-size", TICK).attr("fill", th.muted).text((t, i) => va.labels[i]);
if (va.unitText) svg.append("text").attr("x", m.l - 6).attr("y", m.t - TICK).attr("text-anchor", "end")
  .attr("font-size", TICK).attr("fill", th.muted).text(va.unitText);
svg.append("text").attr("transform", `translate(${TICK},${(m.t + ctx.height - m.b) / 2}) rotate(-90)`).attr("text-anchor", "middle")
  .attr("font-size", TICK).attr("fill", th.muted).text(ctx.text.fit(num.name, ctx.height - m.t - m.b, TICK));

// 凡例
let lx = m.l;
for (const [name, kind] of legend) {
  const g = svg.append("g").attr("transform", `translate(${lx},${legendH / 2})`);
  g.append("circle").attr("r", 5).attr("cx", 5).attr("fill", hc ? (kind === "down" ? th.background : th.text) : fill[kind])
    .attr("stroke", hc ? th.text : null);
  g.append("text").attr("x", 14).attr("dy", "0.35em").attr("font-size", SIZE).attr("fill", th.text).text(name);
  lx += 14 + ctx.text.width(name, SIZE) + 16;
}

// つなぎの線
svg.append("g").selectAll("line").data(bars.slice(0, -1)).join("line")
  .attr("x1", (b, i) => x(i) + x.bandwidth()).attr("x2", (b, i) => x(i + 1))
  .attr("y1", b => y(b.to)).attr("y2", b => y(b.to)).attr("stroke", th.muted).attr("stroke-dasharray", "2,2");

// 棒（ハイコントラストは、増加を塗り・減少を枠だけ・合計を斜線で分ける）
if (hc) {
  svg.append("defs").append("pattern").attr("id", "cv-hatch").attr("width", 6).attr("height", 6)
    .attr("patternUnits", "userSpaceOnUse").attr("patternTransform", "rotate(45)")
    .append("line").attr("y2", 6).attr("stroke", th.text).attr("stroke-width", 2);
}
svg.append("g").selectAll("rect").data(bars).join("rect")
  .attr("x", (b, i) => x(i)).attr("width", x.bandwidth())
  .attr("y", b => y(Math.max(b.from, b.to))).attr("height", b => Math.max(1, Math.abs(y(b.from) - y(b.to))))
  .attr("fill", b => hc ? (b.kind === "up" ? th.text : b.kind === "total" ? "url(#cv-hatch)" : th.background) : fill[b.kind])
  .attr("stroke", hc ? th.text : null)
  .attr("opacity", b => !b.row || ctx.isSelected(b.row) ? 1 : 0.4)
  .style("cursor", b => b.row ? "pointer" : null)
  .on("click", (e, b) => b.row ? ctx.select(b.row, e) : ctx.clearSelection())
  .on("contextmenu", (e, b) => ctx.contextMenu(b.row, e))
  .on("mousemove", (e, b) => b.row && ctx.tooltip(b.row, e))
  .on("mouseleave", () => ctx.hideTooltip());

// 0 の線
svg.append("line").attr("x1", m.l).attr("x2", ctx.width - m.r).attr("y1", y(0)).attr("y2", y(0)).attr("stroke", th.muted);

// 数のラベル：棒の外の端（負の棒は下）。合計は太字。重なるものは出さない（合計を優先。ctx.placeLabels）
const labels = bars.map((b, i) => {
  const p = ctx.barLabel({ from: y(b.from), to: y(b.to), end: b.to >= b.from ? "top" : "bottom", thickness: x.bandwidth(),
    middle: x(i) + x.bandwidth() / 2, text: labelOf(b), size: SIZE, bold: b.kind === "total", fill: fill[b.kind] });
  return { ...p, size: SIZE, bold: b.kind === "total", priority: b.kind === "total" ? 1 : 0 };
}).filter(p => p.show);
const barBoxes = bars.map((b, i) => ({ x: x(i), y: y(Math.max(b.from, b.to)), width: x.bandwidth(), height: Math.abs(y(b.from) - y(b.to)) }));
// 項目名の領域には置かない
const shown = ctx.placeLabels(labels, { obstacles: barBoxes, area: { x: 0, y: legendH, width: ctx.width, height: ctx.height - m.b - legendH } });
svg.append("g").selectAll("text").data(shown).join("text").attr("x", p => p.x).attr("y", p => p.y).attr("text-anchor", p => p.anchor)
  .attr("font-size", SIZE).attr("font-weight", p => p.bold ? 600 : null).attr("fill", p => hc ? th.text : p.color).text(p => p.text);

// 項目名
// 斜めの名前どうしの間隔（棒の間隔 × sin45°）が字の高さより狭いときは間引く
const every = slant ? Math.max(1, Math.ceil((SIZE + 2) / (x.step() * Math.SQRT1_2))) : 1;
const names = svg.append("g").selectAll("text").data(bars.filter((b, i) => i % every === 0)).join("text").attr("font-size", SIZE).attr("fill", th.muted)
  .attr("font-weight", b => b.kind === "total" ? 600 : null)
  // 斜めの名前は左下へ伸びるので、左端で切れないよう、棒の位置から左端までの長さに収める
  .text(b => slant ? ctx.text.fit(String(b.name), Math.min(maxSlant, x(bars.indexOf(b)) + x.bandwidth() / 2) / Math.SQRT1_2 - 4, SIZE) : nameOf(b));
if (slant) names.attr("text-anchor", "end")
  .attr("transform", b => `translate(${x(bars.indexOf(b)) + x.bandwidth() / 2},${ctx.height - m.b + 8}) rotate(-45)`);
else names.attr("text-anchor", "middle").attr("x", b => x(bars.indexOf(b)) + x.bandwidth() / 2).attr("y", ctx.height - m.b + SIZE + 4);
```

## ドーナツ

必要なフィールド：項目 ＋ 数値 1 つ

```js
// ドーナツ（標準の既定の見た目：内側の半径 50%、ラベルは外に「項目・割合」）。列：項目（文字か日付の列）1 つ、数値 1 つ
const cat = ctx.data.columns.find(c => !c.isMeasure);
const num = ctx.data.columns.find(c => c.isMeasure);
if (!cat || !num) return ctx.message("項目（文字か日付の列）と数値を 1 つずつ追加してください");
const F = ctx.fonts;
const rows = ctx.data.rows.filter(r => (r[num.name] ?? 0) > 0); // 0 以下は円に描画できない（標準も表示しない）
if (!rows.length) return ctx.message("正の値がありません");
const legend = ctx.legend(rows.map(r => ({ key: ctx.format(r[cat.name], cat.name), color: ctx.color(ctx.format(r[cat.name], cat.name)) })), { title: cat.name });
const shown = rows.filter(r => !legend.isHidden(ctx.format(r[cat.name], cat.name)));
const total = d3.sum(shown, r => r[num.name]);
const top = legend.height + 8, h = ctx.height - top, cx = ctx.width / 2, cy = top + h / 2;
// ラベルの分（左右 110px・上下 20px）を空けた半径
const R = Math.max(10, Math.min((ctx.width - 220) / 2, (h - 40) / 2));
const arcs = d3.pie().sort(null).value(r => r[num.name])(shown);
const arc = d3.arc().innerRadius(R * 0.5).outerRadius(R);
const svg = ctx.svg();
arcs.forEach(a => {
  const r = a.data;
  svg.append("path").attr("d", arc(a)).attr("transform", `translate(${cx},${cy})`)
    .attr("stroke", ctx.theme.background).attr("stroke-width", 1).call(ctx.paint, ctx.format(r[cat.name], cat.name))
    .attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${ctx.format(r[num.name], num.name)}`));
});
// 外のラベル：左右に分け、上から順に字の高さ分ずつ空けて並べる（標準と同じく、ずらしてすべて表示する）。収まらない分だけ表示しない
const outer = d3.arc().innerRadius(R * 1.1).outerRadius(R * 1.1);
const lineH = F.label.size + 4;
const sides = [[], []];
arcs.forEach(a => {
  const [px, py] = outer.centroid(a);
  sides[px >= 0 ? 0 : 1].push({ a, px: cx + px, py: cy + py, y: cy + py, right: px >= 0,
    name: String(a.data[cat.name]), pct: d3.format(".1%")(a.data[num.name] / total) });
});
// 入らないときは名前だけを「…」で切り、割合は残す
const room = Math.min(cx, ctx.width - cx) - R * 1.2 - 8; // 引き出し線の先（半径の 1.2 倍）から枠の端まで
const labelOf = l => {
  const w = ctx.text.width(` ${l.pct}`, F.label.size);
  return w >= room ? l.pct : `${ctx.text.fit(l.name, room - w, F.label.size)} ${l.pct}`;
};
sides.forEach(list => {
  list.sort((p, q) => p.py - q.py);
  // 上から押し下げ、はみ出した分を下から押し上げる
  list.forEach((l, i) => { l.y = Math.max(l.py, i ? list[i - 1].y + lineH : top + lineH / 2); });
  for (let i = list.length - 1; i >= 0; i--) list[i].y = Math.min(list[i].y, (i < list.length - 1 ? list[i + 1].y - lineH : ctx.height - lineH / 2));
  list.filter(l => l.y >= top + lineH / 2 - 1).forEach(l => {
    const ex = cx + (l.right ? R * 1.2 : -R * 1.2);
    const [mx, my] = arc.centroid(l.a);
    svg.append("polyline").attr("points", `${cx + mx * 1.4},${cy + my * 1.4} ${l.px},${l.py} ${ex},${l.y}`)
      .attr("fill", "none").attr("stroke", ctx.theme.muted).attr("stroke-width", 1);
    svg.append("text").attr("x", ex + (l.right ? 4 : -4)).attr("y", l.y).attr("dy", "0.32em").attr("text-anchor", l.right ? "start" : "end")
      .style("font", F.label.css).attr("fill", F.label.color).text(labelOf(l));
  });
});
```

## 散布図

必要なフィールド：詳細 ＋ 数値（横・縦の順に 2 つ。3 つ目で点の大きさ）

```js
// 散布図（標準の既定の見た目：点の半径 約 6px）。列：詳細（文字の列）1 つ、数値を 横・縦 の順に 2 つ（3 つ目を追加すると点の大きさ）
// 軸・目盛り線・単位・軸のタイトル・小さい枠での省略は ctx.xy が標準と同じ作法で行う
const cat = ctx.data.columns.find(c => !c.isMeasure);
const [xc, yc, sc] = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !yc) return ctx.message("詳細（文字の列）と、数値を 横・縦 の順に 2 つ追加してください");
const rows = ctx.data.rows.filter(r => r[xc.name] != null && r[yc.name] != null);
const chart = ctx.xy({
  x: { min: d3.min(rows, r => r[xc.name]), max: d3.max(rows, r => r[xc.name]), column: xc.name },
  y: { min: d3.min(rows, r => r[yc.name]), max: d3.max(rows, r => r[yc.name]), column: yc.name },
});
const { plot, x, y } = chart;
const size = sc ? d3.scaleSqrt().domain([0, d3.max(rows, r => Math.abs(r[sc.name] ?? 0)) || 1]).range([3, 24]) : () => 6;
// 大きい点を先に描画し、小さい点が隠れないようにする
[...rows].sort((a, b) => (sc ? Math.abs(b[sc.name] ?? 0) - Math.abs(a[sc.name] ?? 0) : 0)).forEach(r => {
  plot.append("circle").attr("cx", x(r[xc.name])).attr("cy", y(r[yc.name])).attr("r", sc ? size(Math.abs(r[sc.name] ?? 0)) : 6)
    .call(ctx.paint, xc.name).attr("fill-opacity", sc ? 0.7 : 1).attr("stroke", ctx.highContrast ? ctx.theme.text : ctx.theme.background)
    .attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${xc.name} ${ctx.format(r[xc.name], xc.name)}、${yc.name} ${ctx.format(r[yc.name], yc.name)}`));
});
```

## 表

必要なフィールド：表示する列をすべて

```js
// 表（標準の既定の見た目：12px、見出しは太字、行の区切り線、数値は右寄せ、下に合計）。列：追加した列をそのまま並べる。
// 見出しをクリックすると並べ替え（もう一度で逆順）。行をクリックすると、ほかのビジュアルを絞り込む
const cols = ctx.data.columns;
if (!cols.length) return ctx.message("列を追加してください");
const th = ctx.theme, F = ctx.fonts;
const isNum = c => c.type === "number";
// 合計は加算できる数値だけ（% の書式は合計しない。率は加算すると意味が変わる）
const summable = c => isNum(c) && !/%/.test(c.format ?? "");
const sort = ctx.state.sort ?? (ctx.state.sort = { key: null, dir: 1 });
const fmt = (v, c) => v == null ? "" : c.type === "date" ? v.toLocaleDateString("ja-JP") : ctx.format(v, c.name);
const draw = () => {
d3.select(ctx.el).selectAll("*").remove();
const rows = [...ctx.data.rows];
if (sort.key) {
  const c = cols.find(c => c.name === sort.key);
  if (c) rows.sort((a, b) => sort.dir * (isNum(c) ? (a[c.name] ?? -Infinity) - (b[c.name] ?? -Infinity) : String(a[c.name] ?? "").localeCompare(String(b[c.name] ?? ""), "ja")));
}
const wrap = d3.select(ctx.el).append("div").style("height", ctx.height + "px").style("overflow", "auto")
  .style("font", F.label.css).style("color", th.text).style("color-scheme", d3.hsl(th.background).l < 0.5 ? "dark" : "light");
const table = wrap.append("table").style("border-collapse", "collapse"); // 標準の表と同じく、列は中身の幅（枠いっぱいに広げない）
// 見出しはスクロールしても上に残す（不透明な地が要る）。長い見出しは標準と同じく折り返す
const head = table.append("thead").append("tr");
cols.forEach(c => {
  const mark = sort.key === c.name ? (sort.dir > 0 ? " ▲" : " ▼") : "";
  head.append("th").text(c.name + mark)
    .style("position", "sticky").style("top", 0).style("background", th.background).style("cursor", "pointer")
    .style("text-align", isNum(c) ? "right" : "left").style("padding", "6px 8px").style("font-weight", 600).style("white-space", "normal").style("max-width", "160px").style("vertical-align", "bottom")
    .style("border-bottom", `1px solid ${th.line}`)
    .on("click", e => {
      e.stopPropagation();
      if (sort.key === c.name) sort.dir = -sort.dir; else { sort.key = c.name; sort.dir = isNum(c) ? -1 : 1; }
      ctx.save("sort", sort); // レポートに保存（ページを移っても残る）
      draw();
    });
});
const body = table.append("tbody");
rows.forEach(r => {
  const tr = body.append("tr").style("cursor", "pointer").style("opacity", ctx.isSelected(r) ? 1 : 0.4)
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip());
  ctx.keyboard(tr, r, cols.map(c => `${c.name} ${fmt(r[c.name], c)}`).join("、"));
  cols.forEach(c => tr.append("td").text(fmt(r[c.name], c)).style("text-align", isNum(c) ? "right" : "left")
    .style("padding", "6px 8px").style("white-space", "nowrap").style("border-bottom", `1px solid ${th.line}`));
});
if (cols.some(summable)) {
  const tr = table.append("tfoot").append("tr").style("font-weight", 600);
  cols.forEach((c, i) => tr.append("td").text(i === 0 && !isNum(c) ? "合計" : summable(c) ? fmt(d3.sum(rows, r => r[c.name]), c) : "")
    .style("text-align", isNum(c) ? "right" : "left").style("padding", "6px 8px").style("white-space", "nowrap")
    .style("position", "sticky").style("bottom", 0).style("background", th.background).style("border-top", `1px solid ${th.text}`));
}
};
draw();
```

## 比較縦棒

必要なフィールド：項目 ＋ 数値（手前・奥の順に 2 つ以上）

```js
// 比較縦棒（棒グラフ作品の「比較」の既定と同じ重ね方）：1 つ目の数値を手前、2 つ目以降を奥に、同じ幅で少しずつ左へずらして重ね、
// 奥ほど薄くする（重なり 60%、いちばん奥の不透明度 30%）。予算・見込・実績のように並べると 1 項目の棒が細く割れない。
// 列：項目（文字か日付の列）1 つ、数値を 手前・奥 の順に 2 つ以上
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || nums.length < 2) return ctx.message("項目（文字か日付の列）と、数値を 手前・奥 の順に 2 つ以上追加してください");
const OVERLAP = 0.6, BACK_OPACITY = 0.3;
// k 番目（0 が手前）の不透明度：手前 100% から、いちばん奥の BACK_OPACITY まで同じ割合で薄くする
const opacityOf = (k, n) => k === 0 || n <= 1 ? 1 : 1 - (1 - BACK_OPACITY) * (k / (n - 1));
const base = ctx.color(nums[0].name);
const legend = ctx.legend(nums.map((c, k) => { const col = d3.color(base); col.opacity = opacityOf(k, nums.length); return { key: c.name, color: col.formatRgb() }; }));
const series = nums.filter(c => !legend.isHidden(c.name));
const rows = ctx.data.rows;
const values = rows.flatMap(r => series.map(c => r[c.name] ?? 0));
// 軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const chart = ctx.cartesian({ rows, category: cat.name, min: d3.min(values) ?? 0, max: d3.max(values) ?? 0, column: series[0].name, title: series.map(c => c.name).join("、"), top: legend.height });
const { plot, y, center, step } = chart;
// 棒の幅：手前の 1 本 ＋ 奥の本数 × ずらし幅 が項目の幅（step の 8 割）に入る
const band = step * 0.8, w = band / (1 + (series.length - 1) * (1 - OVERLAP));
rows.forEach(r => {
  const x0 = center(chart.indexOf(r)) - band / 2;
  // 奥から描画する（手前が上に重なる）。手前は右端、奥ほど左へ
  [...series].reverse().forEach(c => {
    const k = series.indexOf(c);
    const v = r[c.name] ?? 0, y0 = y(0), y1 = y(v);
    const bx = x0 + band - w - k * w * (1 - OVERLAP);
    plot.append("path")
      .attr("d", ctx.barPath({ x: bx, y: Math.min(y0, y1), width: w, height: Math.abs(y1 - y0), corner: "square", end: v < 0 ? "bottom" : "top" }))
      .call(sel => ctx.highContrast ? ctx.paint(sel, c.name) : sel.attr("fill", base).attr("fill-opacity", opacityOf(k, series.length))) // ハイコントラストでは濃淡が使えないので模様で区別.attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
      .on("click", e => ctx.select(r, e))
      .on("contextmenu", e => ctx.contextMenu(r, e))
      .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
      .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${c.name} ${ctx.format(v, c.name)}`));
  });
});
```

## パレート図

必要なフィールド：項目 ＋ 数値 1 つ

```js
// パレート図：大きい順の縦棒と、累計比の折れ線（右の軸 0〜100%）、80% の線。列：項目（文字か日付の列）1 つ、数値 1 つ
const cat = ctx.data.columns.find(c => !c.isMeasure);
const num = ctx.data.columns.find(c => c.isMeasure);
if (!cat || !num) return ctx.message("項目（文字か日付の列）と数値を 1 つずつ追加してください");
const P = ctx.params({ "基準線 (%)": { type: "number", default: 80 } });
const rows = ctx.data.rows.filter(r => (r[num.name] ?? 0) > 0).sort((a, b) => b[num.name] - a[num.name]);
if (!rows.length) return ctx.message("正の値がありません");
const total = d3.sum(rows, r => r[num.name]);
let run = 0;
const cum = rows.map(r => (run += r[num.name]) / total);
const legend = ctx.legend([{ key: num.name, color: ctx.color(num.name) }, { key: "累計比", color: ctx.theme.text, shape: "line" }], { toggle: false });
// 軸・右の 0〜100% の軸・スクロール・小さい枠での省略は ctx.cartesian が標準と同じ作法で行う
const chart = ctx.cartesian({
  rows, category: cat.name, min: 0, max: rows[0][num.name], column: num.name, top: legend.height,
  right: { min: 0, max: 1, title: "", format: d3.format(".0%") },
});
const { plot, y, y2, center, step } = chart;
const cx = i => center(chart.indexOf(rows[i]));
rows.forEach((r, i) => {
  plot.append("rect").attr("x", cx(i) - step * 0.4).attr("y", y(r[num.name])).attr("width", step * 0.8).attr("height", y(0) - y(r[num.name]))
    .call(ctx.paint, num.name).attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${ctx.format(r[num.name], num.name)}、累計比 ${d3.format(".1%")(cum[i])}`));
});
// 基準線（既定 80%）。累計比がそこを超えるまでの項目が「主な要因」
const limit = P["基準線 (%)"] / 100;
plot.append("line").attr("x1", 0).attr("x2", chart.width).attr("y1", y2(limit)).attr("y2", y2(limit)).attr("stroke", ctx.theme.bad).attr("stroke-dasharray", "4 3");
plot.append("path").attr("d", d3.line().x((_, i) => cx(i)).y(v => y2(v))(cum)).attr("fill", "none").call(ctx.paint, "累計比", "line", ctx.theme.text).attr("stroke-width", 2).attr("pointer-events", "none");
cum.forEach((v, i) => plot.append("circle").attr("cx", cx(i)).attr("cy", y2(v)).attr("r", 3).attr("fill", ctx.theme.text).attr("pointer-events", "none"));
```

## KPI カード

必要なフィールド：数値（1 つ以上）＋ 期間（月など、任意）

```js
// KPI カード：数値ごとに 1 枚。大きな値・前の期間との差（色つき）・推移の小さな線を、格子に並べる。
// 列：数値を 1 つ以上。期間の列（月・日付など）を 1 つ追加すると、最後の期間の値・前の期間との差・推移の線を表示する
const period = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!nums.length) return ctx.message("数値を 1 つ以上追加してください（期間の列を追加すると推移も表示されます）");
const F = ctx.fonts, th = ctx.theme, GAP = 8;
const rows = ctx.data.rows;
// 並べ方：枠の縦横の比に合わせて列の数を決める
const n = nums.length;
const colsN = Math.max(1, Math.min(n, Math.round(Math.sqrt(n * ctx.width / Math.max(1, ctx.height)))));
const rowsN = Math.ceil(n / colsN);
const cw = (ctx.width - GAP * (colsN + 1)) / colsN, ch = (ctx.height - GAP * (rowsN + 1)) / rowsN;
const svg = ctx.svg();
nums.forEach((c, k) => {
  const x0 = GAP + (k % colsN) * (cw + GAP), y0 = GAP + Math.floor(k / colsN) * (ch + GAP);
  const series = rows.filter(r => r[c.name] != null);
  const last = series[series.length - 1], prev = series[series.length - 2];
  const g = svg.append("g").attr("transform", `translate(${x0},${y0})`);
  g.append("rect").attr("width", cw).attr("height", ch).attr("rx", 4).attr("fill", th.background).attr("stroke", th.line);
  // 名前（と最後の期間）
  const title = period && last ? `${c.name}（${ctx.format(last[period.name], period.name)}）` : c.name;
  g.append("text").attr("x", 12).attr("y", 12 + F.label.size).style("font", F.label.css).attr("fill", th.muted).text(ctx.text.fit(title, cw - 24, F.label.size));
  if (!last) return g.append("text").attr("x", 12).attr("y", ch / 2).style("font", F.label.css).attr("fill", th.muted).text("値がありません");
  // 大きな値：枠の大きさに合わせた字の大きさ、単位は書式から（百万円など）
  const big = Math.max(14, Math.min(40, ch * 0.28, cw / 6));
  const unit = ctx.unit(Math.abs(last[c.name]), { column: c.name });
  g.append("text").attr("x", 12).attr("y", 18 + F.label.size + big).style("font-size", `${big}px`).style("font-family", F.label.family).style("font-weight", 600)
    .attr("fill", th.text).text(ctx.text.fit(unit.label(last[c.name]) + unit.text.replace(/^[万億千百]+/, ""), cw - 24, big));
  // 前の期間との差（良い・悪いの色。下がって良い数値なら better: "lower"）
  let lineTop = 24 + F.label.size + big;
  if (prev) {
    const d = ctx.diff(last[c.name], prev[c.name], { column: c.name });
    g.append("text").attr("x", 12).attr("y", lineTop + F.label.size + 2).style("font", F.label.css).attr("fill", d.color)
      .text(ctx.text.fit(`${d.diffText}（${d.rateText}）前の期間比`, cw - 24, F.label.size));
    lineTop += F.label.size + 8;
  }
  // 推移の小さな線（期間が 2 つ以上あり、枠に高さが残るとき）
  const sh = ch - lineTop - 10;
  if (series.length > 1 && sh >= 16) {
    const sx = d3.scaleLinear().domain([0, series.length - 1]).range([12, cw - 12]);
    const sy = d3.scaleLinear().domain(d3.extent(series, r => r[c.name])).range([lineTop + sh, lineTop + 4]);
    g.append("path").attr("d", d3.line().x((_, i) => sx(i)).y(r => sy(r[c.name]))(series)).attr("fill", "none").attr("stroke", ctx.color(c.name)).attr("stroke-width", 2);
    g.append("circle").attr("cx", sx(series.length - 1)).attr("cy", sy(last[c.name])).attr("r", 3).attr("fill", ctx.color(c.name));
  }
  // カード全体：最後の期間の行で絞り込み・ツールヒント
  g.select("rect").style("cursor", "pointer")
    .on("click", e => ctx.select(last, e))
    .on("contextmenu", e => ctx.contextMenu(last, e))
    .on("mousemove", e => ctx.tooltip(last, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, last, `${c.name} ${ctx.format(last[c.name], c.name)}`));
});
```

## KPI と推移

必要なフィールド：日付 ＋ 数値（1 つ以上。「売上実績」「売上計画」のような組にすると比較を表示）

```js
// KPI と推移：カードに合計と比較の相手との差、その下に月別の推移（2 か月以内のデータは日別）。カードをクリックすると推移の指標が切り替わる。
// 列：日付（1 つ。月初の日付・ふつうの日付・「2026年4月」のような文字のどれでもよい）＋ 数値（1 つ以上）
// 数値：「売上実績」「売上計画」のように名前を付けると、実績と比較の相手を 1 組にして差と比を表示する。複数の組を追加すると、指標をクリックで切り替えられる。
//   比較の相手は 計画・予算・目標・見込・前年 のどれか 1 種類。比較の相手が無くても使用できる。
// 率と単価は、率のメジャーを追加せず、下の RATES で分子と分母を指定する（まとめた行で、合計 ÷ 合計を計算するため）。
// 数値は合計できるメジャー（金額・数量・時間・件数）に限る。平均・重複を除いた件数・期末の残高は、合計が誤った数値になる。
// 棒をクリックすると、ほかのビジュアルが絞り込まれ、カードもその月の値になる。「内訳の表」と並べると、1 ページで全体と内訳を確認できる。

// ---- 設定 ----
const TITLE = "全体";
const RATES = [                                    // 率・単価。分子と分母の両方が追加されているときだけ表示する。unit を書かなければ %
  { name: "粗利率", top: "粗利", bottom: "売上" },
  { name: "単価", top: "売上", bottom: "数量", unit: "円" },
];
const LOWER = /(費|費用|原価|コスト|残業時間|不良数|クレーム件数)$/;   // 少ないほうが良い指標の名前
const VERSUS = ["計画", "予算", "目標", "見込", "前年"];   // 比較の相手を表す語
const FIRST_MONTH = 4;                             // 年度の開始月

const draw = () => {
  d3.select(ctx.el).selectAll("*").remove();
  const th = ctx.theme, F = ctx.fonts, hc = ctx.highContrast, st = ctx.state, R = ctx.data.rows, cols0 = ctx.data.columns;
  const isMonthText = c => c.type === "text" && R.some(r => r[c.name]) && R.every(r => r[c.name] == null || ctx.period(r[c.name]));
  const dateCol = cols0.find(c => c.type === "date") ?? cols0.find(isMonthText);
  const nums = cols0.filter(c => c.type === "number"), summable = nums.filter(c => !/%/.test(c.format ?? "")), skipped = nums.filter(c => !summable.includes(c));
  if (!dateCol) return ctx.message("日付の列を追加してください。年・四半期・月に分かれている場合は、日付の階層ではなく日付の列に切り替えてください。「4月」のように年の無い月は使用できません");
  if (!summable.length) return ctx.message("合計できる数値を追加してください（例：売上実績・売上計画）");
  if (!R.length) return ctx.message("この条件に該当するデータがありません");

  // ---- 指標：名前から実績と比較の相手を組にする（「売上実績」と「売上計画」→ 売上）----
  const word = VERSUS.find(w => summable.some(c => c.name.includes(w))) ?? null;
  const baseOf = name => [...VERSUS, "実績", "の合計"].reduce((s, w) => s.replace(w, ""), name).replace(/^[\s_・／/]+|[\s_・／/]+$/g, "");
  const metrics = [];
  for (const c of summable) {
    const w = VERSUS.find(v => c.name.includes(v)), key = baseOf(c.name);
    if (w && w !== word) continue;                 // 比較の相手が 2 種類あるときは、VERSUS の先の語だけを使用する
    let m = metrics.find(x => x.key === key); if (!m) metrics.push(m = { key, label: key || "実績", lower: LOWER.test(key) });
    m[w ? "plan" : "actual"] = c.name; m.column ??= c.name;
  }
  // 「売上」と「計画」のように、比較の相手の名前に指標の名前が無いときは、指標が 1 つなら組にする
  const bare = metrics.find(m => !m.actual && !m.key), single = metrics.filter(m => m.actual);
  if (bare && single.length === 1 && !single[0].plan) { single[0].plan = bare.plan; metrics.splice(metrics.indexOf(bare), 1); }
  const lone = metrics.filter(m => !m.actual).map(m => m.plan), list = metrics.filter(m => m.actual);
  if (!list.length) return ctx.message(`実績の数値を追加してください（現在は ${lone.join("・")} だけです）`);
  for (const m of list) m.get = (v, s) => m[s] ? v[m[s]] : null;
  for (const q of RATES) {
    const t = list.find(m => m.key === q.top), b = list.find(m => m.key === q.bottom);
    if (t && b) list.push({ key: q.name, label: q.name, rate: true, percent: !q.unit, unitText: q.unit ?? "", plan: t.plan && b.plan, get: (v, s) => { const x = t.get(v, s), y = b.get(v, s); return x != null && y > 0 ? x / y : null; } });
  }
  // null のままの値は 0 と区別する（計画の無い項目に「計画 0」と表示しない）
  const names = summable.map(c => c.name), sumOf = rows => { const v = {}; for (const k of names) { let s = null; for (const r of rows) if (r[k] != null) s = (s ?? 0) + r[k]; v[k] = s; } return v; };
  const all = sumOf(R), picked = new Set(ctx.hasSelection() ? R.filter(r => ctx.isSelected(r)) : []);
  // 単位は、このビジュアルに渡された行の合計から決める。並べたビジュアルも同じ絞り込みなら同じ単位になる
  for (const m of list) if (!m.rate) { const big = Math.max(Math.abs(m.get(all, "actual") ?? 0), Math.abs(m.get(all, "plan") ?? 0)); m.unit = ctx.unit(big, { fixed: big >= 1e9 ? "百万" : big >= 1e6 ? "千" : "なし", column: m.column }); m.div = big >= 1e9 ? 1e6 : big >= 1e6 ? 1e3 : 1; m.unitText = m.unit.text; }
  const num = (v, d = 0) => (Math.round(v * 10 ** d) === 0 ? 0 : v).toLocaleString("ja-JP", { minimumFractionDigits: d, maximumFractionDigits: d });
  const show = (m, v) => v == null ? "—" : m.percent ? num(v * 100, 1) + "%" : num(v / (m.div ?? 1));
  const gapOf = (m, v) => { const a = m.get(v, "actual"), p = m.get(v, "plan"); return a == null || p == null ? null : a - p; };
  const showGap = (m, d) => { if (d == null) return "—"; const k = m.percent ? 1 : 0, x = m.percent ? d * 100 : d / (m.div ?? 1); return (Math.round(x * 10 ** k) > 0 ? "+" : "") + num(x, k) + (m.percent ? "pt" : ""); };
  const toneOf = (m, d) => hc || d == null || /^[+-]?0(\.0)?(pt)?$/.test(showGap(m, d)) ? th.text : (m.lower ? d < 0 : d > 0) ? th.goodText : th.badText;
  const ratioOf = (m, v) => { const p = m.get(v, "plan"), a = m.get(v, "actual"); return a == null || !(p > 0) ? null : a / p; };
  const pct = v => v == null ? "—" : num(v * 100, 1) + "%";
  const cur = list.find(m => m.key === st.metric) ?? list[0];

  // ---- 外枠 ----
  const accent = hc ? th.text : ctx.color(0), stroke = hc ? th.text : d3.interpolateRgb(th.background, th.text)(0.12), soft = hc ? th.background : d3.interpolateRgb(th.background, accent)(0.14), fs = F.label.size;
  const app = d3.select(ctx.el).append("div").style("position", "absolute").style("inset", "0").style("display", "flex").style("flex-direction", "column").style("box-sizing", "border-box")
    .style("padding", "8px 10px").style("font", F.label.css).style("color", th.text).style("background", th.background).style("forced-color-adjust", "none").style("color-scheme", d3.hsl(th.background).l < 0.5 ? "dark" : "light");
  const ell = s => s.style("overflow", "hidden").style("text-overflow", "ellipsis").style("white-space", "nowrap");
  const button = (el, on, text, f) => el.append("button").attr("type", "button").attr("aria-pressed", on).style("all", "unset").style("cursor", "pointer").style("padding", "1px 8px").style("background", on ? soft : th.background).style("font-weight", on ? 600 : 400).style("text-decoration", hc && on ? "underline" : null).text(text)
    .on("click", e => { e.stopPropagation(); f(); draw(); }).on("focus", e => e.currentTarget.matches(":focus-visible") && d3.select(e.currentTarget).style("outline", `2px solid ${th.text}`).style("outline-offset", "-2px")).on("blur", e => d3.select(e.currentTarget).style("outline", null));
  const header = (title, note) => {
    const h = app.append("div").style("display", "flex").style("align-items", "center").style("gap", "8px").style("height", "24px").style("flex", "none");
    ell(h.append("span").style("font-size", fs + 2 + "px").style("font-weight", 600)).attr("title", title).text(title);
    const text = [note, skipped.length ? `${skipped.map(c => c.name).join("・")} は合計できないため表示していません（RATES で指定）` : "", lone.length ? `${lone.join("・")} に対応する実績がありません` : ""].filter(Boolean).join("。");
    ell(h.append("span").style("color", th.muted).style("min-width", 0).style("flex", 1)).attr("title", text).text(text);
    return h;
  };

  // ================ KPI と推移 ================
  const col = dateCol.name, toDate = v => { if (v instanceof Date) return v; const p = v == null ? null : ctx.period(v); return p ? new Date(p.calendarYear, p.month - 1, 1) : null; };
  const dateOf = new Map(R.map(r => [r, toDate(r[col])])), valid = R.filter(r => dateOf.get(r)), days = new Set(valid.map(r => +dateOf.get(r))).size, monthKey = d => d.getFullYear() * 12 + d.getMonth();
  if (!valid.length) return ctx.message(`「${col}」に日付がありません`);
  const daily = new Set(valid.map(r => monthKey(dateOf.get(r)))).size <= 2 && days > 2;
  const pts = d3.groups([...valid].sort((a, b) => dateOf.get(a) - dateOf.get(b)), r => daily ? +dateOf.get(r) : monthKey(dateOf.get(r))).map(([, rows]) => ({ rows, d: dateOf.get(rows[0]), v: sumOf(rows) }));
  const long = d => `${d.getFullYear()}年${d.getMonth() + 1}月` + (daily ? `${d.getDate()}日` : ""), on = o => o.rows.some(r => picked.has(r)), used = picked.size ? pts.filter(on) : pts;
  const total = sumOf(picked.size ? valid.filter(r => picked.has(r)) : valid);
  header(TITLE, (used.length > 1 ? `${long(used[0].d)}〜${long(used.at(-1).d)}` : long(used[0].d)) + (valid.length < R.length ? `。日付の無い ${R.length - valid.length} 行を除く` : ""));
  const inner = ctx.width - 20, per = Math.max(1, Math.min(list.length, Math.floor((inner + 6) / 104))), cards = app.append("div").style("display", "grid").style("grid-template-columns", `repeat(${per},minmax(0,1fr))`).style("gap", "6px").style("flex", "none").style("margin", "4px 0 6px");
  const lines = Math.max(1, Math.floor((ctx.height * 0.5) / 72)), shown = list.slice(0, per * lines);   // 推移の高さを残す
  if (!shown.includes(cur)) shown[shown.length - 1] = cur;
  for (const m of shown) {
    const sel = m === cur, a = m.get(total, "actual"), c = button(cards, sel, "", () => { st.metric = m.key; });
    c.style("box-sizing", "border-box").style("padding", "4px 8px").style("border-radius", "6px").style("min-width", 0).style("font-weight", 400).style("text-decoration", null).style("border", `${hc && sel ? 3 : 1}px solid ${sel ? accent : stroke}`);
    ell(c.append("div").style("color", th.muted)).attr("title", m.label).text(m.label);
    const big = c.append("div").style("font-size", "19px").style("font-weight", 600).style("white-space", "nowrap").style("overflow", "hidden").text(show(m, a));
    if (a != null && m.unitText && !m.percent) big.append("span").style("font-size", fs - 1 + "px").style("font-weight", 400).style("color", th.muted).style("margin-left", "2px").text(m.unitText);
    if (word) { const d = gapOf(m, total), r = ratioOf(m, total); ell(c.append("div").style("color", toneOf(m, d))).text(d == null ? `${word}なし` : m.percent || r == null ? `${word}差 ${showGap(m, d)}` : `${word}比 ${pct(r)}`); }
  }
  const m = cur, isLine = !!m.rate, hasPlan = !!m.plan && pts.some(o => m.get(o.v, "plan") != null);
  const cap = app.append("div").style("display", "flex").style("gap", "14px").style("align-items", "center").style("flex", "none").style("height", "18px");
  ell(cap.append("span").style("font-weight", 600)).text(`${m.label}の推移`);
  const mark = (text, plan) => { const s = cap.append("span").style("display", "flex").style("align-items", "center").style("gap", "5px").style("color", th.muted), flat = plan || isLine; s.append("span").style("width", "12px").style("height", flat ? "0" : "10px").style("border-top", flat ? `2px ${plan && isLine ? "dashed" : "solid"} ${plan ? th.text : accent}` : null).style("background", flat ? null : accent); s.append("span").text(text); };
  if (hasPlan) { mark("実績"); mark(word, true); }
  const box = app.append("div").style("flex", 1).style("min-height", 0).node(), W = Math.max(120, box.clientWidth), H = Math.max(60, box.clientHeight);
  const data = pts.map(o => ({ ...o, a: m.get(o.v, "actual"), p: hasPlan ? m.get(o.v, "plan") : null })), vals = data.flatMap(o => [o.a, o.p]).filter(v => v != null), top = 26, bottom = H - 34;
  const va = ctx.valueAxis({ min: d3.min(vals) ?? 0, max: d3.max(vals) ?? 1, length: bottom - top, size: F.axis.size, includeZero: !isLine });
  const step = Math.abs((va.ticks[1] ?? 1) - (va.ticks[0] ?? 0)) * (m.percent ? 100 : 1 / (m.div ?? 1)), dec = step >= 1 ? 0 : Math.min(2, Math.ceil(-Math.log10(step))), labels = va.ticks.map(t => m.percent ? num(t * 100, dec) + "%" : num(t / (m.div ?? 1), dec));
  const left = Math.max(...labels.map(t => ctx.text.width(t, F.axis.size))) + 8, y = d3.scaleLinear(va.domain, [bottom, top]), x = d3.scaleBand(data.map((_, i) => i), [left, W - 4]).paddingInner(0.25).paddingOuter(0.15), bw = x.bandwidth(), cx = i => x(i) + bw / 2;
  const svg = d3.select(box).append("svg").attr("width", W).attr("height", H).style("display", "block"), axisText = (s, tx, ty, anchor) => svg.append("text").attr("x", tx).attr("y", ty).attr("text-anchor", anchor).style("font", F.axis.css).attr("fill", F.axis.color).text(s);
  if (m.unitText && !m.percent) axisText(`(${m.unitText})`, 0, 11, "start");
  va.ticks.forEach((t, i) => { svg.append("line").attr("x1", left).attr("x2", W).attr("y1", y(t)).attr("y2", y(t)).attr("stroke", t === 0 ? th.muted : th.line).attr("stroke-dasharray", t === 0 ? null : "1 3"); axisText(labels[i], left - 5, y(t) + F.axis.size * 0.35, "end"); });
  // 横軸：月別は年度、日別は月で区切る
  const band = o => daily ? `${o.d.getFullYear()}年${o.d.getMonth() + 1}月` : `${o.d.getFullYear() - (o.d.getMonth() + 1 < FIRST_MONTH ? 1 : 0)}年度`;
  d3.groups(data.map((o, i) => ({ i, b: band(o) })), o => o.b).forEach(([b, a], k) => { const x0 = x(a[0].i), x1 = x(a.at(-1).i) + bw; if (k) svg.append("line").attr("x1", x0 - x.step() * 0.125).attr("x2", x0 - x.step() * 0.125).attr("y1", top).attr("y2", H).attr("stroke", th.muted).attr("stroke-dasharray", "1 2"); axisText(ctx.text.fit(b, Math.max(30, x1 - x0), F.axis.size), (x0 + x1) / 2, H - 4, "middle"); });
  const short = o => daily ? String(o.d.getDate()) : o.d.getMonth() + 1 + (x.step() >= 30 ? "月" : ""), every = [1, 2, 3, 6].find(k => ctx.text.width("12", F.axis.size) + 3 <= x.step() * k) ?? 12;
  data.forEach((o, i) => { if ((daily ? o.d.getDate() - 1 : (o.d.getMonth() + 1 - FIRST_MONTH + 12) % 12) % every === 0) axisText(short(o), cx(i), bottom + 14, "middle"); });
  if (isLine) for (const [k, c, w, dash] of [["p", th.text, 1.5, "4 3"], ["a", accent, 2, null]]) svg.append("path").attr("d", d3.line().defined(o => o[k] != null).x((_, i) => cx(i)).y(o => y(o[k]))(data)).attr("fill", "none").attr("stroke", c).attr("stroke-width", w).attr("stroke-dasharray", dash);
  const tip = o => `${long(o.d)} ${m.label} ${show(m, o.a)}${m.percent ? "" : m.unitText}` + (o.p == null ? "" : `、${word} ${show(m, o.p)}${m.percent ? "" : m.unitText}`);
  data.forEach((o, i) => {
    const g = svg.append("g").style("cursor", "pointer").attr("opacity", picked.size && !on(o) ? 0.35 : 1).on("click", e => ctx.select(o.rows, e)).on("contextmenu", e => ctx.contextMenu(o.rows, e));
    g.append("rect").attr("x", x(i) - x.step() * 0.125).attr("width", x.step()).attr("y", top).attr("height", bottom - top + 18).attr("fill", "transparent");
    if (o.a != null && isLine) g.append("circle").attr("cx", cx(i)).attr("cy", y(o.a)).attr("r", Math.min(4, bw / 2)).attr("fill", accent);
    if (o.a != null && !isLine) g.append("rect").attr("x", x(i)).attr("width", bw).attr("y", y(Math.max(0, o.a))).attr("height", Math.abs(y(o.a) - y(0))).attr("fill", accent);
    if (o.p != null && !isLine) for (const [c, w] of hc ? [[th.background, 6], [th.text, 2]] : [[th.text, 2]]) g.append("line").attr("x1", cx(i) - x.step() * 0.46).attr("x2", cx(i) + x.step() * 0.46).attr("y1", y(o.p)).attr("y2", y(o.p)).attr("stroke", c).attr("stroke-width", w);
    if (o.a != null && !isLine && ctx.text.width(show(m, o.a), fs) + 4 <= bw) { const b = ctx.barLabel({ from: y(0), to: y(o.a), end: o.a < 0 ? "bottom" : "top", thickness: bw, middle: cx(i), text: show(m, o.a), position: "insideBase", fill: accent }); if (b.show) g.append("text").attr("x", b.x).attr("y", b.y).attr("text-anchor", b.anchor).style("font", F.label.css).attr("fill", b.color).text(b.text); }
    g.append("title").text(tip(o)); ctx.keyboard(g.node(), o.rows, tip(o));
  });
};
draw();
```

## 内訳の表

必要なフィールド：項目（1 つ以上。2 つ以上は階層）＋ 数値（1 つ以上。「売上実績」「売上計画」のような組にすると比較を表示）

```js
// 内訳の表：文字の列ごとに、実績・比較の相手・差・比・差の棒を表示する。列が 2 つ以上なら、追加した順に階層になり、階層と順位を切り替えられる。
// 列：項目（文字の列を 1 つ以上。例：地域・店舗）＋ 数値（1 つ以上）＋ 並び順（任意。「並び順」という名前の数値）
// 数値：「売上実績」「売上計画」のように名前を付けると、実績と比較の相手を 1 組にして差と比を表示する。複数の組を追加すると、指標をクリックで切り替えられる。
//   比較の相手は 計画・予算・目標・見込・前年 のどれか 1 種類。比較の相手が無くても使用できる。
// 率と単価は、率のメジャーを追加せず、下の RATES で分子と分母を指定する（まとめた行で、合計 ÷ 合計を計算するため）。
// 数値は合計できるメジャー（金額・数量・時間・件数）に限る。平均・重複を除いた件数・期末の残高は、合計が誤った数値になる。
// 比較の相手が無ければ、実績・構成比・棒を表示する。行の順は実績の大きい順で、見出しをクリックすると並べ替えられる。
// 行をクリックすると、ほかのビジュアルが絞り込まれる。項目を変えて複数並べ、「KPI と推移」を追加すると、1 ページで全体と内訳を確認できる。

// ---- 設定 ----
const RATES = [                                    // 率・単価。分子と分母の両方が追加されているときだけ表示する。unit を書かなければ %
  { name: "粗利率", top: "粗利", bottom: "売上" },
  { name: "単価", top: "売上", bottom: "数量", unit: "円" },
];
const LOWER = /(費|費用|原価|コスト|残業時間|不良数|クレーム件数)$/;   // 少ないほうが良い指標の名前
const VERSUS = ["計画", "予算", "目標", "見込", "前年"];   // 比較の相手を表す語

const draw = () => {
  d3.select(ctx.el).selectAll("*").remove();
  const th = ctx.theme, F = ctx.fonts, hc = ctx.highContrast, st = ctx.state, R = ctx.data.rows, cols0 = ctx.data.columns;
  const dims = cols0.filter(c => c.type === "text"), orderCol = cols0.find(c => c.type === "number" && c.name === "並び順");
  const nums = cols0.filter(c => c.type === "number" && c !== orderCol), summable = nums.filter(c => !/%/.test(c.format ?? "")), skipped = nums.filter(c => !summable.includes(c));
  if (!dims.length) return ctx.message("文字の列（項目）を追加してください");
  if (!summable.length) return ctx.message("合計できる数値を追加してください（例：売上実績・売上計画）");
  if (!R.length) return ctx.message("この条件に該当するデータがありません");

  // ---- 指標：名前から実績と比較の相手を組にする（「売上実績」と「売上計画」→ 売上）----
  const word = VERSUS.find(w => summable.some(c => c.name.includes(w))) ?? null;
  const baseOf = name => [...VERSUS, "実績", "の合計"].reduce((s, w) => s.replace(w, ""), name).replace(/^[\s_・／/]+|[\s_・／/]+$/g, "");
  const metrics = [];
  for (const c of summable) {
    const w = VERSUS.find(v => c.name.includes(v)), key = baseOf(c.name);
    if (w && w !== word) continue;                 // 比較の相手が 2 種類あるときは、VERSUS の先の語だけを使用する
    let m = metrics.find(x => x.key === key); if (!m) metrics.push(m = { key, label: key || "実績", lower: LOWER.test(key) });
    m[w ? "plan" : "actual"] = c.name; m.column ??= c.name;
  }
  // 「売上」と「計画」のように、比較の相手の名前に指標の名前が無いときは、指標が 1 つなら組にする
  const bare = metrics.find(m => !m.actual && !m.key), single = metrics.filter(m => m.actual);
  if (bare && single.length === 1 && !single[0].plan) { single[0].plan = bare.plan; metrics.splice(metrics.indexOf(bare), 1); }
  const lone = metrics.filter(m => !m.actual).map(m => m.plan), list = metrics.filter(m => m.actual);
  if (!list.length) return ctx.message(`実績の数値を追加してください（現在は ${lone.join("・")} だけです）`);
  for (const m of list) m.get = (v, s) => m[s] ? v[m[s]] : null;
  for (const q of RATES) {
    const t = list.find(m => m.key === q.top), b = list.find(m => m.key === q.bottom);
    if (t && b) list.push({ key: q.name, label: q.name, rate: true, percent: !q.unit, unitText: q.unit ?? "", plan: t.plan && b.plan, get: (v, s) => { const x = t.get(v, s), y = b.get(v, s); return x != null && y > 0 ? x / y : null; } });
  }
  // null のままの値は 0 と区別する（計画の無い項目に「計画 0」と表示しない）
  const names = summable.map(c => c.name), sumOf = rows => { const v = {}; for (const k of names) { let s = null; for (const r of rows) if (r[k] != null) s = (s ?? 0) + r[k]; v[k] = s; } return v; };
  const all = sumOf(R), picked = new Set(ctx.hasSelection() ? R.filter(r => ctx.isSelected(r)) : []);
  // 単位は、このビジュアルに渡された行の合計から決める。並べたビジュアルも同じ絞り込みなら同じ単位になる
  for (const m of list) if (!m.rate) { const big = Math.max(Math.abs(m.get(all, "actual") ?? 0), Math.abs(m.get(all, "plan") ?? 0)); m.unit = ctx.unit(big, { fixed: big >= 1e9 ? "百万" : big >= 1e6 ? "千" : "なし", column: m.column }); m.div = big >= 1e9 ? 1e6 : big >= 1e6 ? 1e3 : 1; m.unitText = m.unit.text; }
  const num = (v, d = 0) => (Math.round(v * 10 ** d) === 0 ? 0 : v).toLocaleString("ja-JP", { minimumFractionDigits: d, maximumFractionDigits: d });
  const show = (m, v) => v == null ? "—" : m.percent ? num(v * 100, 1) + "%" : num(v / (m.div ?? 1));
  const gapOf = (m, v) => { const a = m.get(v, "actual"), p = m.get(v, "plan"); return a == null || p == null ? null : a - p; };
  const showGap = (m, d) => { if (d == null) return "—"; const k = m.percent ? 1 : 0, x = m.percent ? d * 100 : d / (m.div ?? 1); return (Math.round(x * 10 ** k) > 0 ? "+" : "") + num(x, k) + (m.percent ? "pt" : ""); };
  const toneOf = (m, d) => hc || d == null || /^[+-]?0(\.0)?(pt)?$/.test(showGap(m, d)) ? th.text : (m.lower ? d < 0 : d > 0) ? th.goodText : th.badText;
  const ratioOf = (m, v) => { const p = m.get(v, "plan"), a = m.get(v, "actual"); return a == null || !(p > 0) ? null : a / p; };
  const pct = v => v == null ? "—" : num(v * 100, 1) + "%";
  const cur = list.find(m => m.key === st.metric) ?? list[0];

  // ---- 外枠 ----
  const accent = hc ? th.text : ctx.color(0), stroke = hc ? th.text : d3.interpolateRgb(th.background, th.text)(0.12), soft = hc ? th.background : d3.interpolateRgb(th.background, accent)(0.14), fs = F.label.size;
  const app = d3.select(ctx.el).append("div").style("position", "absolute").style("inset", "0").style("display", "flex").style("flex-direction", "column").style("box-sizing", "border-box")
    .style("padding", "8px 10px").style("font", F.label.css).style("color", th.text).style("background", th.background).style("forced-color-adjust", "none").style("color-scheme", d3.hsl(th.background).l < 0.5 ? "dark" : "light");
  const ell = s => s.style("overflow", "hidden").style("text-overflow", "ellipsis").style("white-space", "nowrap");
  const button = (el, on, text, f) => el.append("button").attr("type", "button").attr("aria-pressed", on).style("all", "unset").style("cursor", "pointer").style("padding", "1px 8px").style("background", on ? soft : th.background).style("font-weight", on ? 600 : 400).style("text-decoration", hc && on ? "underline" : null).text(text)
    .on("click", e => { e.stopPropagation(); f(); draw(); }).on("focus", e => e.currentTarget.matches(":focus-visible") && d3.select(e.currentTarget).style("outline", `2px solid ${th.text}`).style("outline-offset", "-2px")).on("blur", e => d3.select(e.currentTarget).style("outline", null));
  const header = (title, note) => {
    const h = app.append("div").style("display", "flex").style("align-items", "center").style("gap", "8px").style("height", "24px").style("flex", "none");
    ell(h.append("span").style("font-size", fs + 2 + "px").style("font-weight", 600)).attr("title", title).text(title);
    const text = [note, skipped.length ? `${skipped.map(c => c.name).join("・")} は合計できないため表示していません（RATES で指定）` : "", lone.length ? `${lone.join("・")} に対応する実績がありません` : ""].filter(Boolean).join("。");
    ell(h.append("span").style("color", th.muted).style("min-width", 0).style("flex", 1)).attr("title", text).text(text);
    return h;
  };

  // ================ 内訳の表 ================
  const LEVELS = dims.map(c => c.name), leaf = LEVELS.at(-1), deep = LEVELS.length > 1, nodes = [];
  const node = (name, depth, path) => ({ name, depth, path, kids: new Map(), rows: [] }), root = node("合計", -1, "");
  for (const r of R) { let nd = root; nd.rows.push(r); LEVELS.forEach((l, d) => { const k = String(r[l] ?? "（空白）"); let c = nd.kids.get(k); if (!c) nd.kids.set(k, c = node(k, d, nd.path + "/" + k)); c.rows.push(r); nd = c; }); }
  const finish = nd => { nd.v = sumOf(nd.rows); if (nd !== root) nodes.push(nd); nd.kids.forEach(finish); }; finish(root);
  const flat = deep && (st.flat ?? false), m = cur, one = list.length === 1;
  // 実績はあるが比較の相手が無い行を含む項目。比は「実績の全部 ÷ 一部の計画」になるため、名前に ※ を付け、良い・悪いの色と棒を付けない
  const lacks = new Set(m.plan && m.get(root.v, "plan") != null ? R.filter(r => { const v = sumOf([r]); return m.get(v, "actual") != null && m.get(v, "plan") == null; }) : []);
  const partial = nd => lacks.size > 0 && m.get(nd.v, "plan") != null && nd.rows.some(r => lacks.has(r)), missing = lacks.size > 0;
  // 数値の名前が「実績」「計画」だけのときは、少ないほうが良いかを項目の名前で判定する（科目の表：売上高は多いほうが、材料費は少ないほうが良い）
  const costly = r => LEVELS.some(l => LOWER.test(r[l] ?? "")), byRow = !m.key && !m.rate, lowerOf = nd => m.lower || (byRow && nd.rows.every(costly));
  const mixes = rows => byRow && rows.some(costly) && !rows.every(costly), mixed = mixes(R);   // 収益と費用の合計は意味が無いので表示しない
  const h = header(`${flat || !deep ? leaf : LEVELS[0]}別`, [!m.percent && m.unitText ? `${m.label}（${m.unitText}）` : one ? "" : m.label, missing ? `※ ${word}なしを含む` : "", mixed ? "収益と費用が混在するため合計なし" : ""].filter(Boolean).join("。"));
  const group = () => h.append("span").style("display", "flex").style("flex", "none").style("border", `1px solid ${stroke}`).style("border-radius", "4px").style("overflow", "hidden");
  if (!one) { // 指標の切り替え。入りきらなければ、クリックするたびに次の指標にする
    const wide = d3.sum(list, q => ctx.text.width(q.label, fs) + 20) < (ctx.width - 20) * 0.5, g = group();
    if (wide) list.forEach(q => button(g, q === m, q.label, () => { st.metric = q.key; st.sort = null; })); else button(g, true, `${m.label} ›`, () => { st.metric = list[(list.indexOf(m) + 1) % list.length].key; st.sort = null; }).attr("title", "クリックで次の指標に切り替え");
  }
  if (deep) { const g = group(); [[false, "階層"], [true, "順位"]].forEach(([v, t]) => button(g, flat === v, t, () => { st.flat = v; })); }

  // ---- 列：計画・実績・差・比・差の棒。比較の相手が無ければ、実績・構成比・棒。幅が余れば、ほかの指標の実績を追加する ----
  const A = nd => m.get(nd.v, "actual"), P = nd => m.get(nd.v, "plan"), G = nd => gapOf(m, nd.v), tot = A(root);
  const share = !m.rate && !mixed && tot > 0 && [...root.kids.values()].every(k => (A(k) ?? 0) >= 0);
  const cols = m.plan ? [{ label: word, val: P, show: v => show(m, v) }, { label: "実績", val: A, show: v => show(m, v) }, { label: "差", val: G, show: v => showGap(m, v), color: (v, nd) => partial(nd) ? th.muted : toneOf({ ...m, lower: lowerOf(nd) }, v) }, ...(m.percent ? [] : [{ label: `${word}比`, val: nd => ratioOf(m, nd.v), show: pct }])]
    : [{ label: m.key ? m.label : "実績", val: A, show: v => show(m, v) }, ...(share ? [{ label: "構成比", val: nd => (A(nd) ?? 0) / tot, show: pct }] : [])];
  // 列の幅は、合計と、最も大きい項目・最も小さい項目の文字の長さで決める。余白は左右 8px ずつ
  const ends = c => { const v = nodes.map(c.val).filter(x => x != null); return v.length ? d3.extent(v) : [null]; };
  const wOf = c => Math.ceil(Math.max(ctx.text.width(c.label + " ▼", fs) * 1.08, ctx.text.width(c.show(c.val(root)), fs) * 1.08, ...ends(c).map(v => ctx.text.width(c.show(v), fs)))) + 18;
  const rank = c => c.val === A ? 0 : c.label.endsWith("比") ? 1 : c.val === G ? 2 : 3;   // 幅が狭いときに残す順：実績、比、差、比較の相手
  const inner = ctx.width - 20 - 16; let room = inner - Math.min(140, Math.max(inner * 0.34, 110)); const keep = new Set();
  for (const c of [...cols].sort((a, b) => rank(a) - rank(b))) { c.w = wOf(c); if (room >= c.w || !keep.size) { keep.add(c); room -= c.w; } }
  const use = cols.filter(c => keep.has(c));
  if (room >= 56) { const w = Math.min(90, room); use.push({ label: "", bar: true, w }); room -= w; }
  for (const q of list) if (q !== m) { const c = { label: q.label, title: q.label + (q.unitText && !q.percent ? `（${q.unitText}）` : ""), val: nd => q.get(nd.v, "actual"), show: v => show(q, v) }; c.w = wOf(c); if (room >= c.w) { use.push(c); room -= c.w; } }
  const sortCol = use.find(c => !c.bar && c.label === st.sort?.label) ?? (orderCol ? null : cols.find(c => c.val === A)), dir = st.sort && sortCol?.label === st.sort.label ? st.sort.dir : -1;
  const ord = nd => d3.min(nd.rows, r => r[orderCol.name]), order = a => [...a].sort((p, q) => { if (!sortCol) return ord(p) - ord(q); const i = sortCol.val(p), j = sortCol.val(q); return i == null ? (j == null ? 0 : 1) : j == null ? -1 : dir * (i - j); });
  const lines = flat ? order(nodes.filter(nd => !nd.kids.size)) : [], walk = nd => order(nd.kids.values()).forEach(k => { lines.push(k); walk(k); });
  if (!flat) walk(root);

  // ---- 差の棒。長さは、すべての項目の中で最も大きい値を基準にする（折りたたみで長さが変わらない）----
  const barVal = nd => m.plan ? G(nd) : A(nd), barMax = d3.max(lines.filter(l => !partial(l)), l => Math.abs(barVal(l) ?? 0)) || 1, both = m.plan || lines.some(l => barVal(l) < 0);
  const bar = (cell, _, { node: nd, kind }) => {
    if (kind === "total") return;
    const d = partial(nd) ? null : barVal(nd), good = m.plan ? (lowerOf(nd) ? d < 0 : d > 0) : true, b = d3.select(cell);
    b.append("i").style("position", "absolute").style("left", both ? "50%" : 0).style("top", "2px").style("bottom", "2px").style("border-width", "0 0 0 1px").style("border-color", stroke);
    if (d) b.append("i").style("position", "absolute").style("top", "26%").style("height", "48%").style("box-sizing", "border-box").style("width", Math.max(1, Math.abs(d) / barMax * (both ? 48 : 98)) + "%").style(d > 0 ? "left" : "right", both ? "50%" : 0).style("background", hc ? (good ? th.text : th.background) : !m.plan ? accent : good ? th.good : th.bad).style("border", hc ? `1px ${good ? "solid" : "dashed"} ${th.text}` : "0");
  };

  // ---- 表：罫線・階層の囲み・固定・折りたたみ・選択は ctx.table が行う ----
  const chosen = R.filter(r => picked.has(r)), totalRows = picked.size ? chosen : R;   // 選択中は選択した行の合計にし、KPI と一致させる
  const sumNode = { ...root, rows: totalRows, v: sumOf(totalRows) }, few = root.kids.size <= 6;   // 最初の階層の項目が少なければ、最初から展開する
  const row = (nd, i) => ({ names: [flat ? `${i + 1}. ${nd.name}` : [nd.name, nd.depth]], mark: partial(nd) ? "※" : "", node: nd, source: nd.rows, closed: nd.depth > 0 || !few });
  const total = { names: [picked.size ? "選択した行の合計" : "合計"], mark: partial(sumNode) ? "※" : "", kind: "total", node: sumNode, source: picked.size ? chosen : undefined };
  const heading = flat ? leaf : ctx.text.width(LEVELS.join(" ＞ "), fs) <= inner - d3.sum(use, c => c.w) ? LEVELS.join(" ＞ ") : LEVELS[0];
  ctx.table({
    key: flat ? "順位" : "階層", fill: true, dense: true, area: { x: 10, y: 36, width: ctx.width - 20, height: ctx.height - 44 },
    rowHeaders: [heading], rows: [...lines.map(row), ...(mixes(totalRows) ? [] : [total])],
    columns: use.map(c => c.bar ? { label: "", width: c.w, render: bar } : {
      label: c.label, title: c.title ?? c.label, width: c.w, format: (_, r) => c.show(c.val(r.node)),
      color: (_, r) => { const v = c.val(r.node); return v == null ? th.muted : c.color?.(v, r.node); },
      sorted: sortCol === c ? (dir < 0 ? "desc" : "asc") : undefined,
      onClick: () => { st.sort = { label: c.label, dir: sortCol === c ? -dir : -1 }; draw(); },
    }),
  });
};
draw();
```

## 階層軸の縦棒

必要なフィールド：年度・四半期・月など ＋ 数値 1 つ

```js
// 階層軸の縦棒（年度＞四半期＞月）。ctx.categoryAxis がレベルの重ね方（バンドか点線）を、ctx.valueAxis が値の軸と単位（書式の円まで）を描画する。
// バンドをクリックするとその区切りの月をまとめて選択する（Ctrl で追加）。右上の「累計」で累計に切り替え、区切り（年度など）で 0 に戻す
const STYLE = "boxed"; // "boxed"（バンド。モダンな表示）か "lines"（標準と同じ点線）
const texts = ctx.data.columns.filter(c => !c.isMeasure).map(c => c.name);
const num = ctx.data.columns.find(c => c.isMeasure);
if (!num || !texts.length) return ctx.message("文字の列（上の階層から）と数の列を 1 つずつ追加してください");
const v = r => r[num.name] ?? 0;
const SIZE = 12, RIGHT = 10;
// 累計の切り替えと区切り（閲覧者がクリックする。状態はレポートに保存される）
const cum = ctx.toggle("cumulative", "累計");
const reset = cum && texts.length > 1
  ? ctx.choose("cumulativeReset", "区切り", [{ value: "", label: "区切らない" }, ...texts.slice(0, -1).map(t => ({ value: t, label: t }))], texts[0])
  : "";
const TOP = ctx.toolbarHeight + 20;
const svg = ctx.svg().style("font-family", ctx.text.family).on("click", () => ctx.clearSelection());
const axisOf = (x0, maxH) => ctx.categoryAxis({ rows: ctx.data.rows, columns: texts, x0, x1: ctx.width - RIGHT, size: SIZE, maxHeight: maxH, style: STYLE });
let cat = axisOf(0, ctx.height * 0.4);
const valueOf = () => {
  const sums = cat.paths.map(() => 0);
  ctx.data.rows.forEach(r => { sums[cat.indexOf(r)] += v(r); });
  if (!cum) return sums;
  const level = texts.indexOf(reset);
  return ctx.cumulative(sums, level < 0 ? undefined : cat.paths.map(p => p.slice(0, level + 1)));
};
let values = valueOf();
let va = ctx.valueAxis({ min: d3.min(values), max: d3.max(values), length: ctx.height - TOP - cat.height, size: SIZE, column: num.name });
const left = 18 + va.width + 6;
cat = axisOf(left, ctx.height * 0.4);
values = valueOf();
const bottom = ctx.height - cat.height;
va = ctx.valueAxis({ min: d3.min(values), max: d3.max(values), length: bottom - TOP, size: SIZE, column: num.name });
const y = d3.scaleLinear().domain(va.domain).range([bottom, TOP]);
const fg = ctx.theme.text;
// 目盛り（点線）と単位・軸のタイトル
va.ticks.forEach((t, k) => {
  svg.append("line").attr("x1", left).attr("x2", ctx.width - RIGHT).attr("y1", y(t)).attr("y2", y(t))
    .attr("stroke", fg).attr("stroke-opacity", 0.2).attr("stroke-dasharray", "1 3");
  svg.append("text").attr("x", left - 6).attr("y", y(t) + SIZE * 0.35).attr("text-anchor", "end")
    .attr("font-size", SIZE).attr("fill", fg).attr("fill-opacity", 0.7).text(va.labels[k]);
});
if (va.unitText) svg.append("text").attr("x", 2).attr("y", TOP - 10).attr("font-size", SIZE).attr("fill", fg).attr("fill-opacity", 0.7).text(va.unitText);
svg.append("text").attr("transform", `translate(${SIZE},${(TOP + bottom) / 2}) rotate(-90)`).attr("text-anchor", "middle").attr("font-size", SIZE).attr("fill", fg)
  .text(cum ? `${num.name}（累計）` : num.name);
// 棒：同じ項目の行はまとめて合計する。クリックするとその項目の行を選択する
const rowsAt = cat.paths.map(() => []);
ctx.data.rows.forEach(r => rowsAt[cat.indexOf(r)].push(r));
const w = Math.max(1, cat.step * 0.6);
cat.paths.forEach((path, i) => {
  const val = values[i], rows = rowsAt[i];
  svg.append("rect").attr("x", cat.center(i) - w / 2).attr("width", w)
    .attr("y", Math.min(y(0), y(val))).attr("height", Math.abs(y(val) - y(0)))
    .attr("fill", ctx.color(0)).attr("opacity", ctx.isSelected(rows) ? 1 : 0.4)
    .on("click", e => ctx.select(rows, e))
    .on("mousemove", e => ctx.tooltip(rows[0], e))
    .on("mouseleave", () => ctx.hideTooltip())
    .on("contextmenu", e => ctx.contextMenu(rows, e))
    .call(sel => ctx.keyboard(sel, rows, `${path.join(" ")} ${va.unit.format(val)}${va.unit.text}`));
});
svg.append("line").attr("x1", left).attr("x2", ctx.width - RIGHT).attr("y1", y(0)).attr("y2", y(0)).attr("stroke", fg).attr("stroke-opacity", 0.4);
// 項目の軸：いちばん下の名前、上のレベル（バンドか点線）。y は軸の線から下向き
const g = svg.append("g").attr("transform", `translate(0,${bottom})`).attr("font-size", SIZE).attr("fill", fg);
cat.leaves.forEach(l => l.shown && g.append("text").attr("x", l.x).attr("y", l.y).attr("text-anchor", l.anchor).attr("fill-opacity", 0.8)
  .attr("transform", l.angle ? `rotate(${l.angle},${l.x},${l.y})` : null).text(l.shown).append("title").text(l.text));
const picked = run => ctx.hasSelection() && ctx.isSelected(run.rows);
cat.levels.forEach(lv => lv.runs.forEach(run => {
  // 区切りのクリック領域（クリック・Enter で、その区切りの行をまとめて選択する。Ctrl で追加）
  const hit = g.append("g").style("cursor", "pointer")
    .on("click", e => ctx.select(run.rows, e))
    .on("contextmenu", e => ctx.contextMenu(run.rows, e))
    .call(sel => ctx.keyboard(sel, run.rows, run.path.join(" ")));
  hit.append("rect").attr("x", run.left).attr("y", lv.top).attr("width", run.right - run.left).attr("height", lv.height).attr("fill", "transparent");
  if (run.box) hit.append("rect").attr("x", run.box.x).attr("y", run.box.y).attr("width", run.box.width).attr("height", run.box.height)
    .attr("rx", run.box.rx).attr("fill", fg).attr("fill-opacity", picked(run) ? 0.24 : 0.12);
  if (run.shown) hit.append("text").attr("x", run.x).attr("y", run.y).attr("text-anchor", "middle").attr("fill-opacity", 0.8).text(run.shown)
    .append("title").text(run.path.join(" "));
}));
cat.lines.forEach(l => g.append("line").attr("x1", l.x).attr("x2", l.x).attr("y1", l.y1).attr("y2", l.y2)
  .attr("stroke", fg).attr("stroke-opacity", 0.35).attr("stroke-dasharray", "1 2"));
```

## 比較表

必要なフィールド：項目 ＋ 数値 2 つ（比べる値・基準の順）

```js
// 比較表：項目ごとに 実績・計画・差異・達成率。達成率のセルに計画（100%）のマーク付きの横棒。
// 見出しをクリックすると並べ替え（もう一度クリックすると逆順）。行をクリックするとほかのビジュアルをフィルターする。下に合計の行
// 列：1 つ目の文字の列 = 項目、数の列を 実績・計画 の順（3 つ目以降は無視）
const cat = ctx.data.columns.find(c => !c.isMeasure);
const nums = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || nums.length < 2) { ctx.message("項目と、数の列を 2 つ（実績・計画）追加してください"); return; }
const [act, plan] = nums;
const hc = ctx.highContrast;
// 見た目は標準の表（テーブル）の既定に寄せる：Segoe UI 12px、見出しは太字、行の区切りは #E1DFDD
const th = ctx.theme ?? {}; // テーマの字・地・良い悪いの色（ハイコントラストでは前景と背景）
const fg = th.text ?? "#252423";
const line = th.line ?? (hc ? fg : "#E1DFDD");
const cBar = ctx.color(act.name);
const cMiss = hc ? fg : th.bad ?? "#D64550";
const cTrack = hc ? "none" : th.band ?? "#F3F2F1";
// 見出しを上に残すには不透明な背景が要る。ハイコントラストでも合うよう、外側の背景の色を拾う
const bg = th.background ?? "#ffffff"; // 見出しを残す行の地（透明だと下の行が透ける）

const rows = ctx.data.rows.map(r => {
  const a = r[act.name], p = r[plan.name];
  return { r, name: r[cat.name], a, p, diff: a != null && p != null ? a - p : null, rate: a != null && p > 0 ? a / p : null };
});
const sum = k => d3.sum(rows, d => d[k] ?? 0);
const total = { name: "合計", a: sum("a"), p: sum("p") };
total.diff = total.a - total.p;
total.rate = total.p > 0 ? total.a / total.p : null;

// 並べ替え（update をまたいで保持する）。見出しをクリックしたら、この draw で再描画する
const sort = ctx.state.sort ?? (ctx.state.sort = { key: null, dir: 1 });
const draw = (level = 0) => {
d3.select(ctx.el).selectAll("*").remove();
if (sort.key) rows.sort((x, y) => sort.dir * (sort.key === "name"
  ? String(x.name).localeCompare(String(y.name), "ja")
  : (x[sort.key] ?? -Infinity) - (y[sort.key] ?? -Infinity)));

const fmt = (v, col) => v == null ? "" : ctx.format(v, col.name);
const fmtDiff = v => v == null ? "" : (v > 0 ? "+" : "") + ctx.format(v, act.name);
const fmtRate = v => v == null ? "" : d3.format(".1%")(v);
const maxRate = Math.max(1.2, d3.max(rows, d => d.rate ?? 0) ?? 0);

const cols = [
  { key: "name", label: cat.name, align: "left", text: d => d.name },
  { key: "a", label: act.name, text: d => fmt(d.a, act) },
  { key: "p", label: plan.name, text: d => fmt(d.p, plan) },
  { key: "diff", label: "差異", text: d => fmtDiff(d.diff), color: d => d.diff < 0 ? cMiss : null },
  { key: "rate", label: "達成率", text: d => fmtRate(d.rate), color: d => d.rate != null && d.rate < 1 ? cMiss : null, bar: true },
];
const barW = Math.max(40, Math.min(120, ctx.width * 0.18));
// 狭いときは横棒を除外し、さらに狭ければ差異の列も除外して詰める（横にあふれさせない）。
// 幅で決めるほか、描画して横にあふれたら 1 列ずつ除外して描画し直す（level）
const narrow = ctx.width < 360 || level >= 1, tiny = ctx.width < 400 || level >= 2;
const shown = tiny ? cols.filter(c => c.key !== "diff") : cols;
const pad = narrow ? "4px 5px" : "5px 8px";
const nameMax = Math.max(60, Math.round(ctx.width * 0.35));

const wrap = d3.select(ctx.el).append("div")
  .style("height", ctx.height + "px").style("overflow", "auto")
  .style("color-scheme", d3.hsl(bg).l < 0.5 ? "dark" : "light") // スクロールバーを地の明るさに合わせる
  .style("font-family", "'Segoe UI', wf_segoe-ui_normal, helvetica, arial, sans-serif")
  .style("font-size", "12px").style("color", fg);
const t = wrap.append("table").style("border-collapse", "collapse").style("width", "100%")
  .style("font-variant-numeric", "tabular-nums");

// 見出し（下にスクロールしても上に残す。長い見出しは標準と同じく折り返す）
t.append("thead").append("tr").selectAll("th").data(shown).join("th")
  .style("position", "sticky").style("top", 0).style("background", bg)
  .style("text-align", c => c.align ?? "right").style("padding", pad).style("font-weight", 600)
  .style("box-shadow", `inset 0 -1px 0 ${fg}`).style("white-space", "normal").style("min-width", "4.5em").style("max-width", "160px").style("vertical-align", "bottom").style("cursor", "pointer")
  .text(c => c.label + (sort.key === c.key ? (sort.dir > 0 ? " ▲" : " ▼") : ""))
  .on("click", (e, c) => {
    e.stopPropagation();
    if (sort.key === c.key) sort.dir = -sort.dir; else { sort.key = c.key; sort.dir = c.key === "name" ? 1 : -1; }
    ctx.save("sort", sort); // レポートに保存（ページを移っても残る）
    draw();
  });

// 本体
const body = t.append("tbody");
const tr = body.selectAll("tr").data(rows).join("tr")
  .style("cursor", "pointer").style("opacity", d => ctx.isSelected(d.r) ? 1 : 0.4)
  .on("click", (e, d) => ctx.select(d.r, e))
  .on("contextmenu", (e, d) => ctx.contextMenu(d.r, e))
  .on("mousemove", (e, d) => ctx.tooltip(d.r, e))
  .on("mouseleave", () => ctx.hideTooltip());
const cell = (sel, d0) => sel.selectAll("td").data(d => shown.map(c => [c, d])).join("td")
  .style("text-align", ([c]) => c.align ?? "right").style("padding", pad).style("white-space", "nowrap")
  .style("border-bottom", `1px solid ${line}`)
  .style("color", ([c, d]) => c.color?.(d) ?? null)
  .each(function ([c, d]) {
    const td = d3.select(this);
    // 項目名は枠の 35% までにして「…」で省略する（長い名前で数値の列が押し出されないように。全体はツールヒントで見る）
    if (!c.bar && c.align === "left") { td.append("div").style("max-width", nameMax + "px").style("overflow", "hidden").style("text-overflow", "ellipsis").text(c.text(d)); return; }
    if (!c.bar) { td.text(c.text(d)); return; }
    // 達成率：数字の左に横棒。縦の線が計画（100%）
    const box = td.append("div").style("display", "flex").style("align-items", "center").style("justify-content", "flex-end").style("gap", "6px");
    if (!narrow) {
      const s = box.append("svg").attr("width", barW).attr("height", 12);
      s.append("rect").attr("width", barW).attr("height", 12).attr("fill", cTrack).attr("stroke", hc ? fg : null);
      if (d.rate != null) s.append("rect").attr("y", 2).attr("height", 8)
        .attr("width", Math.max(0, Math.min(1, d.rate / maxRate)) * barW).attr("fill", d.rate < 1 ? cMiss : cBar);
      s.append("line").attr("x1", barW / maxRate).attr("x2", barW / maxRate).attr("y1", 0).attr("y2", 12).attr("stroke", fg).attr("stroke-width", 1.5);
    }
    box.append("span").style("min-width", "52px").text(c.text(d));
  });
cell(tr);

// 合計
const foot = t.append("tfoot").append("tr").datum(total).style("font-weight", 600);
cell(foot);
// 合計は下に残す（見出しと同じく、スクロールしても見える）
// sticky のセルには border-collapse の線が描かれないことがある（Desktop で見た）ので、上の線は影で引く
foot.selectAll("td").style("border-bottom", null).style("box-shadow", `inset 0 1px 0 ${fg}`)
  .style("position", "sticky").style("bottom", 0).style("background", bg);
const box = wrap.node();
if (level < 2 && box.scrollWidth > box.clientWidth + 1) draw(level + 1);
};
draw();
```

## マトリックス（小計）

必要なフィールド：「行の階層（小計あり）」にレベルの列、「値（ハイライトを受ける）」にメジャー

```js
// マトリックス（小計）（「行の階層（小計あり）」にフィールドを追加した形）。小計は ctx.data.tree の values（Power BI の計算。利益率のような加算できないメジャーも一致する）。
// レベルの見出しをクリックすると折りたたむ（ctx.save で保存）。行・小計をクリックすると、その下の行をまとめて選択する
const tree = ctx.data.tree;
if (!tree) return ctx.message("「行の階層（小計あり）」にレベルの列を、「値」にメジャーを追加してください");
const measures = ctx.data.columns.filter(c => c.isMeasure).map(c => c.name);
const closed = new Set(ctx.state.closed ?? []);
const SIZE = 12, ROW = 24, INDENT = 16;
const fg = ctx.theme.text;
const wrap = d3.select(ctx.el).append("div").style("height", `${ctx.height}px`).style("overflow", "auto")
  .style("font-family", ctx.text.family).style("font-size", `${SIZE}px`).style("color", fg)
  .on("click", () => ctx.clearSelection());
const table = wrap.append("table").style("border-collapse", "collapse").style("width", "100%");
const head = table.append("thead").append("tr");
head.append("th").text(ctx.data.tree.children[0]?.column ?? "").style("text-align", "left");
measures.forEach(m => head.append("th").text(m).style("text-align", "right"));
head.selectAll("th").style("padding", "4px 8px").style("border-bottom", `1px solid ${ctx.theme.line}`).style("font-weight", 600)
  .style("position", "sticky").style("top", 0).style("background", ctx.theme.background);
const body = table.append("tbody");
const keyOf = n => n.path.join("\u001f");
// 行を並べる：レベルの見出し → 子（たたんでいなければ）→ 小計（標準の行列の「下に小計」と同じ）
const lines = [];
const visit = n => {
  const open = !closed.has(keyOf(n));
  if (n.children.length) {
    lines.push({ node: n, kind: "head", open });
    if (open) { n.children.forEach(visit); if (n.hasTotal) lines.push({ node: n, kind: "total" }); }
  } else lines.push({ node: n, kind: "leaf" });
};
tree.children.forEach(visit);
if (tree.hasTotal) lines.push({ node: tree, kind: "grand" });
const anySelected = ctx.hasSelection();
lines.forEach(({ node, kind, open }) => {
  const total = kind === "total" || kind === "grand" || (kind === "head" && !open);
  const tr = body.append("tr").style("cursor", "pointer")
    .style("opacity", !anySelected || ctx.isSelected(node.rows) ? 1 : 0.4)
    .on("click", e => ctx.select(node.rows, e))
    .on("contextmenu", e => ctx.contextMenu(node.rows, e));
  ctx.keyboard(tr.node(), node.rows, `${node.path.join(" ")}${kind === "total" ? " 計" : ""}`);
  if (kind === "grand") tr.style("border-top", `1px solid ${fg}`);
  const name = tr.append("td").style("padding", `4px 8px 4px ${8 + Math.max(0, node.level) * INDENT}px`).style("white-space", "nowrap");
  if (kind === "head") {
    name.append("span").text(open ? "▾ " : "▸ ").style("display", "inline-block").style("width", "14px")
      .on("click", e => { e.stopPropagation(); open ? closed.add(keyOf(node)) : closed.delete(keyOf(node)); ctx.save("closed", [...closed]); });
  }
  name.append("span").text(kind === "total" ? `${node.name} 計` : kind === "grand" ? "合計" : node.name);
  // 数値：レベルの見出しは折りたたんだときだけ小計を出す（開いていれば下の「計」の行に出す）
  const show = kind !== "head" || !open;
  measures.forEach(m => {
    const v = kind === "leaf" ? node.rows[0]?.[m] : node.values[m];
    tr.append("td").style("padding", "4px 8px").style("text-align", "right").style("font-variant-numeric", "tabular-nums")
      .text(show && v != null ? ctx.format(v, m) : "");
  });
  tr.selectAll("td").style("height", `${ROW - 8}px`).style("font-weight", total ? 600 : null)
    .style("border-bottom", `1px solid ${ctx.theme.line}`);
});
```

## 月次の損益表

必要なフィールド：区分・科目・月・シナリオ ＋ 金額

```js
// 月次の損益表：行は 区分 → 科目（区分はクリックすると折りたためる）と計算の行（粗利・店舗利益・粗利率）、
// 列は月（実績があれば実績、無ければ予算を斜体で）、四半期の小計、年度の 予算・見込・差異・達成率。
// 見出しの行と科目の列は、スクロールしても残す。
// 列：文字の列を 区分・科目・月・シナリオ の順、数の列を 1 つ（金額）。縦持ち（科目 × 月 × シナリオで 1 行）
// ---- 調整する値 ----
const PLAN = "予算", ACTUAL = "実績";
// 区分の並び。Power BI は文字の列を名前の順で渡すので、上から加減算する計算の行のために順を決める（ここに無い区分は後ろ）
const ORDER = ["売上", "原材料費", "人件費", "家賃", "店舗経費"];
const REVENUE = ["売上"];            // 加算する区分。ほかの区分は減算する（費用）
const CALC = [                       // 計算の行。after の区分の下に出す
  { name: "粗利", after: "原材料費", upTo: "原材料費" },
  { name: "粗利率", after: "原材料費", ratioOf: "粗利", per: "売上" },
  { name: "店舗利益", after: "店舗経費", upTo: "店舗経費" },
];
const UNIT = [10000, "万円"];        // 表示の単位
const FIRST_MONTH = 4;               // 年度の始まりの月（四半期の区切り）
// ---------------------

const texts = ctx.data.columns.filter(c => !c.isMeasure);
const val = ctx.data.columns.find(c => c.isMeasure);
if (texts.length < 4 || !val) { ctx.message("文字の列を 区分・科目・月・シナリオ の順に 4 つ、数の列（金額）を 1 つ追加してください"); return; }
const [cSec, cAcc, cMon, cScn] = texts;
const hc = ctx.highContrast;
const th = ctx.theme ?? {}; // テーマの字・地・良い悪いの色（ハイコントラストでは前景と背景）
const fg = th.text ?? "#252423";
const sub = th.muted ?? "#605E5C";
const line = th.line ?? (hc ? fg : "#E1DFDD");
const band = hc ? "transparent" : th.band ?? "#F3F2F1";
const bad = th.bad ?? "#D73C4A", good = th.good ?? "#378637";
const bg = th.background ?? "#ffffff"; // 見出しを残す行の地（透明だと下の行が透ける）

// 月の値を「年月」の並べられる形に（2025-04・Date・「4月」のどれでも）
const monthKey = v => v instanceof Date ? `${v.getFullYear()}-${String(v.getMonth() + 1).padStart(2, "0")}` : String(v);
const monthLabel = k => /^\d{4}-\d{2}/.test(k) ? `${Number(k.slice(5, 7))}月` : k;

// 集める：科目ごとに、月の並びの配列で 予算・実績 を持つ（あとで何度も合計し直さないよう、ここで一度だけ集計する）
const secs = [], accsOf = new Map(), months = new Set(), raw = new Map();
for (const r of ctx.data.rows) {
  const s = r[cSec.name] ?? "（区分なし）", a = r[cAcc.name] ?? "（科目なし）", m = monthKey(r[cMon.name]), e = r[cScn.name], v = r[val.name] ?? 0;
  let as = accsOf.get(s);
  if (!as) { secs.push(s); accsOf.set(s, as = new Map()); }
  let byMonth = as.get(a);
  if (!byMonth) as.set(a, byMonth = new Map());
  months.add(m);
  const key = m + "\u0000" + e;
  byMonth.set(key, (byMonth.get(key) ?? 0) + v);
}
const monthList = [...months].sort();
const M = monthList.length;
const rank = x => { const i = ORDER.indexOf(x); return i < 0 ? ORDER.length : i; };
secs.sort((x, y) => rank(x) - rank(y));
// 科目の系列：plan[i]・actual[i]（i は monthList の番号）。実績のある月は、どれかの科目に実績がある月
const actualAt = new Array(M).fill(false);
const series = new Map(); // 区分 → [ [科目, {plan, actual}] ]
for (const s of secs) {
  const list = [];
  for (const [a, byMonth] of accsOf.get(s)) {
    const plan = new Float64Array(M), actual = new Float64Array(M);
    monthList.forEach((m, i) => {
      plan[i] = byMonth.get(m + "\u0000" + PLAN) ?? 0;
      const v = byMonth.get(m + "\u0000" + ACTUAL);
      if (v != null) { actual[i] = v; actualAt[i] = true; }
    });
    list.push([a, { plan, actual }]);
  }
  series.set(s, list);
}
const actualMonths = new Set(monthList.filter((m, i) => actualAt[i]));
const idx = new Map(monthList.map((m, i) => [m, i]));

// 列：月、3 か月ごとの四半期、年度の 予算・見込・差異・達成率
const quarterOf = m => /^\d{4}-\d{2}/.test(m) ? Math.floor(((Number(m.slice(5, 7)) - FIRST_MONTH + 12) % 12) / 3) + 1 : null;
const cols = [];
monthList.forEach((m, i) => {
  cols.push({ kind: "month", key: m, label: monthLabel(m), months: [m], actual: actualMonths.has(m) });
  const q = quarterOf(m), next = monthList[i + 1];
  if (q && (!next || quarterOf(next) !== q)) cols.push({ kind: "quarter", key: "Q" + q + m, label: `Q${q}`, months: monthList.filter((x, j) => j <= i && quarterOf(x) === q && i - j < 3) });
});
cols.push({ kind: "plan", label: PLAN, group: "年度" }, { kind: "forecast", label: "見込", group: "年度" }, { kind: "diff", label: "差異", group: "年度" }, { kind: "rate", label: "達成率", group: "年度" });
cols.forEach(c => { if (c.months) c.at = c.months.map(m => idx.get(m)); });

// 系列の加算（k 倍して加算する）
const addInto = (to, from, k = 1) => { for (let i = 0; i < M; i++) { to.plan[i] += k * from.plan[i]; to.actual[i] += k * from.actual[i]; } return to; };
const zero = () => ({ plan: new Float64Array(M), actual: new Float64Array(M) });
// 系列から、列ごとの値を一度に計算して配列にする（描画するときは読むだけ）
const valuesOf = ser => {
  const mixed = i => actualAt[i] ? ser.actual[i] : ser.plan[i];
  let planY = 0, fcY = 0;
  for (let i = 0; i < M; i++) { planY += ser.plan[i]; fcY += mixed(i); }
  return cols.map(c => {
    if (c.at) {
      let v = 0, a = 0, p = 0;
      for (const i of c.at) { v += mixed(i); a += ser.actual[i]; p += ser.plan[i]; }
      const all = c.at.every(i => actualAt[i]);
      return { v, cmp: all ? { diff: a - p, rate: p ? a / p : null } : null };
    }
    if (c.kind === "plan") return { v: planY };
    if (c.kind === "forecast") return { v: fcY };
    if (c.kind === "diff") return { v: fcY - planY };
    return { v: planY ? fcY / planY : null };
  });
};
const sign = s => REVENUE.includes(s) ? 1 : -1;
const secSeries = new Map(secs.map(s => [s, series.get(s).reduce((t, [, x]) => addInto(t, x), zero())]));
const profitSeries = last => { const t = zero(); for (const s of secs) { addInto(t, secSeries.get(s), sign(s)); if (s === last) break; } return t; };
// 値は区分をたたんでも変わらないので、ここで一度だけ計算しておく
const secValues = new Map(secs.map(s => [s, valuesOf(secSeries.get(s))]));
const accValues = new Map(secs.map(s => [s, series.get(s).map(([a, x]) => [a, valuesOf(x)])]));
const calcValues = new Map();
for (const c of CALC) {
  if (c.upTo) calcValues.set(c.name, valuesOf(profitSeries(c.upTo)));
}
for (const c of CALC) {
  if (c.ratioOf && calcValues.has(c.ratioOf) && secValues.has(c.per)) {
    const n = calcValues.get(c.ratioOf), d = secValues.get(c.per);
    calcValues.set(c.name, cols.map((col, j) => ({ v: col.kind === "diff" || col.kind === "rate" || !d[j].v ? null : n[j].v / d[j].v })));
  }
}

// 行を組む
const closed = ctx.state.closed ?? (ctx.state.closed = {});
const draw = () => {
const old = ctx.el.querySelector("div");
if (old) ctx.state.scroll = [old.scrollLeft, old.scrollTop];
d3.select(ctx.el).selectAll("*").remove();
const rows = [];
for (const s of secs) {
  rows.push({ type: "section", label: s, sec: s, vals: secValues.get(s), good: sign(s) });
  if (!closed[s]) for (const [a, vals] of accValues.get(s)) rows.push({ type: "account", label: a, sec: s, vals, good: sign(s) });
  for (const c of CALC.filter(c => c.after === s && calcValues.has(c.name))) rows.push({ type: c.upTo ? "calc" : "ratio", label: c.name, vals: calcValues.get(c.name), good: 1 });
}

// 文字に
const num = v => v == null ? "" : (v < 0 ? "▲" : "") + d3.format(",.0f")(Math.abs(v) / UNIT[0]);
const signed = v => Math.round(v / UNIT[0]) === 0 ? "±0" : (v > 0 ? "+" : "") + num(v);
const text = (row, col, v) => {
  if (v == null || Number.isNaN(v)) return "";
  if (row.type === "ratio" || col.kind === "rate") return d3.format(".1%")(v);
  if (col.kind === "diff") return signed(v);
  return num(v);
};
// 差異・達成率が悪い向きなら赤（費用は増えると悪い）
const tone = (row, d) => d == null || Math.round(d / UNIT[0]) === 0 ? null : d * row.good > 0 ? good : bad;
const isBad = (row, col, v) => v != null && ((col.kind === "diff" && v * row.good < 0) || (col.kind === "rate" && (row.good > 0 ? v < 1 : v > 1)));

// 描画する
const font = "'Segoe UI', wf_segoe-ui_normal, helvetica, arial, sans-serif";
const wrap = d3.select(ctx.el).append("div").style("height", ctx.height + "px").style("overflow", "auto")
  .style("color-scheme", d3.hsl(bg).l < 0.5 ? "dark" : "light") // スクロールバーを地の明るさに合わせる
  .style("font-family", font).style("font-size", "12px").style("color", fg);
wrap.append("div").style("position", "sticky").style("left", 0).style("padding", "2px 6px").style("color", sub).style("font-size", "11px")
  .text(`(${UNIT[1]})　月：実績（斜体は予算）`);
const t = wrap.append("table").style("border-collapse", "separate").style("border-spacing", 0).style("font-variant-numeric", "tabular-nums");
const stickyTop = (sel, top) => sel.style("position", "sticky").style("top", top + "px").style("background", bg).style("z-index", 2);
const head = t.append("thead");
// 1 行目：月・四半期は空、年度は「年度」を 4 列まとめて
const h1 = head.append("tr");
stickyTop(h1.append("th"), 0).style("left", 0).style("z-index", 3).attr("rowspan", 2).style("text-align", "left").style("padding", "4px 8px")
  .style("box-shadow", `inset 0 -1px 0 ${fg}`).text(cSec.name + " / " + cAcc.name);
stickyTop(h1.append("th"), 0).attr("colspan", cols.length - 4);
stickyTop(h1.append("th"), 0).attr("colspan", 4).style("font-weight", 600).style("box-shadow", `inset 0 -1px 0 ${line}`).text("年度");
const h2 = head.append("tr");
h2.selectAll("th").data(cols).join("th").each(function (c) { stickyTop(d3.select(this), 22); })
  .style("padding", "4px 8px").style("text-align", "right").style("white-space", "nowrap").style("font-weight", 600)
  .style("box-shadow", `inset 0 -1px 0 ${fg}`)
  .style("background", c => c.kind === "quarter" ? (hc ? bg : band) : bg)
  .style("font-style", c => c.kind === "month" && !c.actual ? "italic" : null)
  .text(c => c.label);

// 本体：見えている行（と前後の少し）だけを描画する。行が数千あっても DOM を増やさないため。
// そのために行の高さと列の幅を固定する（描画する行が変わっても列の幅がずれないように）
const ROW_H = 30;
const hasCmp = cols.map((c, j) => rows.some(r => r.vals[j].cmp));
// 幅は canvas で測る（DOM で測るより速い）。実際の字形が測ったフォントと違うことがあるので 15% の余裕を持たせる
const measure = (() => { const cv = document.createElement("canvas").getContext("2d"); return (txt, w = 600) => { cv.font = `${w} 12px ${font}`; return cv.measureText(txt).width * 1.15; }; })();
const labelW = Math.ceil(Math.max(measure(cSec.name + " / " + cAcc.name, 600), ...rows.map(r => measure(r.label, 600) + (r.type === "account" ? 16 : 12)))) + 32;
const colW = cols.map((c, j) => {
  const widest = Math.max(measure(c.label, 600), ...rows.map(r => measure(text(r, c, r.vals[j].v), 600)));
  return Math.ceil(widest + 20 + (hasCmp[j] ? 56 : 0));
});
t.style("table-layout", "fixed").style("width", labelW + d3.sum(colW) + "px");
const cg = t.insert("colgroup", "thead");
cg.append("col").style("width", labelW + "px");
cg.selectAll("col.v").data(colW).join("col").attr("class", "v").style("width", w => w + "px");

const body = t.append("tbody");
const padTop = body.append("tr").attr("class", "pad-top");
const padBottom = t.append("tbody").append("tr").attr("class", "pad-bottom");
const headH = () => head.node().getBoundingClientRect().height + wrap.node().firstChild.getBoundingClientRect().height;
const renderRows = () => {
  const el = wrap.node();
  const first = Math.max(0, Math.floor((el.scrollTop - headH()) / ROW_H) - 10);
  const last = Math.min(rows.length, first + Math.ceil(ctx.height / ROW_H) + 20);
  padTop.style("height", first * ROW_H + "px");
  padBottom.style("height", (rows.length - last) * ROW_H + "px");
  const tr = body.selectAll("tr.r").data(rows.slice(first, last), r => r.type + "\u0000" + (r.sec ?? "") + "\u0000" + r.label)
    .join(enter => { const tr = enter.append("tr").attr("class", "r").style("height", ROW_H + "px"); fillRow(tr); return tr; });
  tr.order();
};
const fillRow = tr => {
  // 行の見出し（左に残す）
  tr.append("th").style("position", "sticky").style("left", 0).style("background", bg).style("z-index", 1)
    .style("text-align", "left").style("white-space", "nowrap").style("overflow", "hidden").style("padding", "0 8px")
    .style("padding-left", r => r.type === "account" ? "24px" : "8px")
    .style("font-weight", r => r.type === "account" ? 400 : 600)
    .style("cursor", r => r.type === "section" ? "pointer" : null)
    .style("box-shadow", r => r.type === "calc" ? `inset 0 1px 0 ${fg}` : `inset 0 -1px 0 ${line}`)
    .text(r => r.type === "section" ? `${closed[r.sec] ? "▸" : "▾"} ${r.label}` : r.label)
    .on("click", (e, r) => {
      if (r.type !== "section") return;
      e.stopPropagation();
      closed[r.sec] = !closed[r.sec];
      ctx.save("closed", closed); // レポートに保存（ページを移っても残る）
      draw();
    });
  tr.selectAll("td").data(r => cols.map((c, j) => ({ r, c, v: r.vals[j].v, cmp: r.type === "ratio" ? null : r.vals[j].cmp }))).join("td")
    .style("text-align", "right").style("white-space", "nowrap").style("overflow", "hidden").style("padding", "0 8px")
    .style("font-weight", d => d.r.type === "account" ? 400 : 600)
    .style("font-style", d => d.c.kind === "month" && !d.c.actual ? "italic" : null)
    .style("color", d => isBad(d.r, d.c, d.v) ? bad : (d.c.kind === "month" && !d.c.actual ? sub : null))
    .style("background", d => d.c.kind === "quarter" ? band : null)
    .style("box-shadow", d => d.r.type === "calc" ? `inset 0 1px 0 ${fg}` : `inset 0 -1px 0 ${line}`)
    .each(function (d) {
      const td = d3.select(this);
      const cmp = d.cmp;
      if (!cmp) { td.text(text(d.r, d.c, d.v)); return; }
      // 実績の右に、予算との差と比を小さく 2 行で（予実表の「予算差・予算比」の形）
      const box = td.append("div").style("display", "flex").style("align-items", "center").style("justify-content", "flex-end").style("gap", "6px");
      box.append("span").text(text(d.r, d.c, d.v));
      const st = box.append("span").style("display", "flex").style("flex-direction", "column").style("font-size", "10px").style("line-height", "12px").style("font-weight", 400).style("min-width", "42px");
      st.append("span").style("color", tone(d.r, cmp.diff)).text(signed(cmp.diff));
      st.append("span").style("color", cmp.rate == null ? null : tone(d.r, cmp.diff)).text(cmp.rate == null ? "" : d3.format(".1%")(cmp.rate));
    });
};
let pending = false;
wrap.on("scroll", () => { if (pending) return; pending = true; requestAnimationFrame(() => { pending = false; renderRows(); }); });
if (ctx.state.scroll) { wrap.node().scrollLeft = ctx.state.scroll[0]; wrap.node().scrollTop = ctx.state.scroll[1]; }
renderRows();
};
draw();
```

## 期間比較表

必要なフィールド：科目（上のレベルから 1〜3 列）＋ 数値 2 つ（前期・当期の順）＋ 並び順（任意）

```js
// 期間比較表：決算資料の損益計算書の形。科目の階層を入れ子の囲みで示し、前期・当期・増減・増減率を並べる。
// 列：科目の列（上のレベルから順に 1〜3 つ。例：大科目・科目・内訳）＋ 数値 2 つ（前期・当期の順）＋ 並び順（任意。「並び順」という名前の数値）
// 親の金額は子の合計。内訳の無い科目は、下のレベルの列を空白にする。▾ をクリックすると内訳を折りたたむ。
// Power BI は科目を名前の順で渡すので、損益計算書の順に並べるには「並び順」が必要。
// 行をクリックすると、ほかのビジュアルが絞り込まれる。見た目は書式の「このグラフの設定」で選択する。

// ---- 設定 ----
const CALC = [    // 計算する行。plus の科目を足し、minus の科目を引く。式にある最後の科目の下に表示する。科目が無ければ表示しない
  { name: "売上総利益", plus: ["売上高"], minus: ["売上原価"] },
  { name: "営業利益", plus: ["売上高"], minus: ["売上原価", "販売費及び一般管理費"], total: true },
];
const SUBTOTAL = "top";    // 親の行の位置。"top" は内訳の上、"bottom" は内訳の下
const LOOKS = { "薄い塗り": "soft", "線だけ": "line", "段階の塗り": "step" };
// --------------

const set = ctx.params({ "見た目": { type: "choice", options: Object.keys(LOOKS) }, "縦の罫線": { type: "toggle", default: false } });
const nameOf = c => c.name.replace(/ の(合計|平均)$/, "").replace(/^Sum of /, "");
const isOrder = c => c.type === "number" && /並び順|順序|順番|sort|order/i.test(c.name);
const levels = ctx.data.columns.filter(c => c.type === "text"), order = ctx.data.columns.find(isOrder);
const nums = ctx.data.columns.filter(c => c.type === "number" && !isOrder(c));
if (!levels.length || nums.length !== 2) return ctx.message("科目の列と、数値を 前期・当期 の順に 2 つ追加してください");
if (nums.some(c => /%/.test(c.format ?? ""))) return ctx.message("率は合計できません。金額や数量の数値を追加してください");
if (!ctx.data.rows.length) return ctx.message("この条件に該当するデータがありません");
// 追加した順が逆でも、名前で分かるときは前期を左にする
const past = nums.filter(c => /前|昨|計画|予算|目標/.test(c.name)), prev = past.length === 1 ? past[0] : nums[0], cur = nums.find(c => c !== prev);

// ---- 階層にまとめる ----
const rows = order ? [...ctx.data.rows].sort((a, b) => (a[order.name] ?? Infinity) - (b[order.name] ?? Infinity)) : ctx.data.rows;
const add = (a, b) => b == null ? a : (a ?? 0) + b;
const top = new Map();
for (const r of rows) {
  let map = top;
  for (const [i, c] of levels.entries()) {
    const v = r[c.name];
    if (i && (v == null || v === "")) break;    // 下のレベルが空白なら、ここまでの科目の金額
    const name = v == null || v === "" ? "（空白）" : ctx.format(v, c.name);
    if (!map.has(name)) map.set(name, { name, level: i, p: null, a: null, source: [], kids: new Map() });
    const node = map.get(name);
    node.p = add(node.p, r[prev.name]); node.a = add(node.a, r[cur.name]); node.source.push(r);
    map = node.kids;
  }
}

// ---- 表の行 ----
const values = (p, a) => ({ p, a, d: p == null || a == null ? null : a - p, g: p > 0 && a != null ? a / p - 1 : null });
const flat = n => {
  const me = { names: [[n.name, n.level]], values: values(n.p, n.a), source: n.source }, kids = [...n.kids.values()].flatMap(flat);
  return SUBTOTAL === "bottom" ? [...kids, me] : [me, ...kids];
};
const names = [...top.keys()], body = [];
names.forEach((name, i) => {
  body.push(...flat(top.get(name)));
  for (const c of CALC) {
    const used = [...c.plus, ...c.minus], at = used.map(x => names.indexOf(x));
    if (at.includes(-1) || Math.max(...at) !== i) continue;
    const calc = k => c.plus.reduce((s, x) => s + (top.get(x)[k] ?? 0), 0) - c.minus.reduce((s, x) => s + (top.get(x)[k] ?? 0), 0);
    body.push({ names: [c.name], kind: c.total ? "total" : "sub", values: values(calc("p"), calc("a")) });
  }
});

// ---- 数値の表記：単位は表全体で 1 つ。負の数は △ ----
const big = d3.max(body, r => Math.max(Math.abs(r.values.p ?? 0), Math.abs(r.values.a ?? 0))) || 0;
const unit = ctx.unit(big, { column: cur.name, fixed: big >= 1e9 ? "百万" : big >= 1e6 ? "千" : "なし" });
const num = v => { const n = Math.round(v / unit.divisor) || 0; return (n < 0 ? "△" : "") + Math.abs(n).toLocaleString("ja-JP"); };
const signed = v => v == null ? "–" : (Math.round(v / unit.divisor) > 0 ? "+" : "") + num(v);
const rate = v => { if (v == null) return "–"; const n = Math.round(v * 1000) / 10 || 0; return (n < 0 ? "△" : n > 0 ? "+" : "") + Math.abs(n).toFixed(1) + "%"; };
const show = v => v == null ? "–" : num(v);
ctx.table({
  rowHeaders: [levels.map(nameOf).join("・")],
  columns: [
    { label: nameOf(prev), key: "p", format: show },
    { label: nameOf(cur), key: "a", format: show, emphasis: true },
    { label: "増減", key: "d", format: signed },
    { label: "増減率", key: "g", format: rate },
  ],
  rows: body,
  subtotal: SUBTOTAL,
  unit: unit.text ? `（${unit.text}）` : "",
  look: LOOKS[set["見た目"]],
  lines: set["縦の罫線"] ? "grid" : "rows",
});
```

## 縦結合の表

必要なフィールド：項目（2 列以上。地域・店舗など）＋ 数値（1 つ以上）＋ 並び順（任意）

```js
// 縦結合の表：左の項目（地域など）が同じ行を 1 つのセルに結合し、まとまりごとの小計と合計を表示する。
// 列：項目の列（文字の列。左から順に 2 つ以上。例：地域・店舗）＋ 数値（1 つ以上）＋ 並び順（任意。「並び順」という名前の数値）
// 数値は合計できる金額・数量・件数に限る。書式が % の数値は、小計と合計を「–」にする（率は足しても平均しても誤った数値になるため）。
// 行をクリックすると、ほかのビジュアルが絞り込まれる。結合したセルをクリックすると、そのまとまりの行をすべて選択する。
// 見た目は書式の「このグラフの設定」で選択する。

// ---- 設定 ----
const SUBTOTAL = "小計";    // まとまりごとの小計の名前。"" なら表示しない
const TOTAL = "合計";       // 合計の名前。"" なら表示しない
const LOOKS = { "薄い塗り": "soft", "線だけ": "line", "段階の塗り": "step" };
// --------------

const set = ctx.params({ "見た目": { type: "choice", options: Object.keys(LOOKS) }, "縦の罫線": { type: "toggle", default: false } });
const nameOf = c => c.name.replace(/ の(合計|平均)$/, "").replace(/^Sum of /, "");
const isOrder = c => c.type === "number" && /並び順|順序|順番|sort|order/i.test(c.name);
const items = ctx.data.columns.filter(c => !c.isMeasure && !isOrder(c)), order = ctx.data.columns.find(isOrder);
const nums = ctx.data.columns.filter(c => c.isMeasure && c.type === "number" && !isOrder(c));
if (items.length < 2 || !nums.length) return ctx.message("項目の列を左から順に 2 つ以上と、数値を 1 つ以上追加してください（例：地域・店舗・売上）");
if (!ctx.data.rows.length) return ctx.message("この条件に該当するデータがありません");
const summable = c => !/%/.test(c.format ?? "");
const sum = (rows, c) => { if (!summable(c)) return null; let s = null; for (const r of rows) if (r[c.name] != null) s = (s ?? 0) + r[c.name]; return s; };

// ---- 左の項目から順にまとめる（同じ名前を続けて並べる）----
const rows = order ? [...ctx.data.rows].sort((a, b) => (a[order.name] ?? Infinity) - (b[order.name] ?? Infinity)) : ctx.data.rows;
const label = (r, c) => r[c.name] == null || r[c.name] === "" ? "（空白）" : ctx.format(r[c.name], c.name);
const total = list => Object.fromEntries(nums.map(c => [c.name, sum(list, c)]));
const build = (list, k, path) => [...d3.group(list, r => label(r, items[k]))].flatMap(([name, group]) => {
  const names = [...path, name];
  if (k === items.length - 1) return group.map(r => ({ names, values: Object.fromEntries(nums.map(c => [c.name, r[c.name]])), source: [r] }));
  const inner = build(group, k + 1, names);
  // 1 行だけのまとまりには小計を付けない
  if (k === 0 && SUBTOTAL && inner.length > 1) inner.push({ names: [name, SUBTOTAL], kind: "sub", values: total(group), source: group });
  return inner;
});
const body = build(rows, 0, []);
if (TOTAL) body.push({ names: [TOTAL], kind: "total", values: total(rows) });

ctx.table({
  rowHeaders: items.map((c, i) => ({ label: c.name, merge: i < items.length - 1 })),
  columns: nums.map(c => ({ label: nameOf(c), key: c.name, format: v => v == null ? "–" : ctx.format(v, c.name) })),
  rows: body,
  look: LOOKS[set["見た目"]],
  lines: set["縦の罫線"] ? "grid" : "rows",
});
```

## 月次推移表

必要なフィールド：項目（1〜2 列）＋ 日付 ＋ 数値 1 つ ＋ 並び順（任意）

```js
// 月次推移表：行に科目や製品、列に年度・四半期・月を並べ、四半期と年度の計を表示する。
// 列：項目の列（1〜2 つ。2 つなら 区分・科目 の順）＋ 日付（月ごとの日付の列、または「2026/04」の形の文字）＋ 数値 1 つ ＋ 並び順（任意。「並び順」という名前の数値）
// 日付は、自動の日付の階層（年・四半期・月・日）ではなく日付そのものを追加する。月の列はデータにある月だけを表示する。
// 数値は合計できる金額・数量・件数に限る（四半期・年度・合計は月の値の合計）。
// 横にスクロールしても項目の列は左に残る。行をクリックすると、ほかのビジュアルが絞り込まれる。見た目は書式の「このグラフの設定」で選択する。

// ---- 設定 ----
const START = 4;            // 年度の始まりの月
const TOTAL = "合計";       // 合計の名前。項目を足す意味が無い表（売上と費用が並ぶなど）では "" にして非表示にする
const LOOKS = { "薄い塗り": "soft", "線だけ": "line", "段階の塗り": "step" };
// --------------

const set = ctx.params({ "見た目": { type: "choice", options: Object.keys(LOOKS) }, "縦の罫線": { type: "toggle", default: false }, "四半期の計": { type: "toggle", default: true } });
const isOrder = c => c.type === "number" && /並び順|順序|順番|sort|order/i.test(c.name);
const cols = ctx.data.columns, order = cols.find(isOrder), nums = cols.filter(c => c.type === "number" && c.isMeasure && !isOrder(c));
const periodOf = v => v == null || v === "" ? null : ctx.period(v, { start: START });
const isMonth = c => !c.isMeasure && !isOrder(c) && ctx.data.rows.some(r => r[c.name] != null) && ctx.data.rows.every(r => r[c.name] == null || periodOf(r[c.name]));
if (!ctx.data.rows.length && cols.length) return ctx.message("この条件に該当するデータがありません");
const date = cols.find(c => c.type === "date") ?? cols.find(isMonth), items = cols.filter(c => !c.isMeasure && c !== date && !isOrder(c));
if (!date || !items.length || items.length > 2 || nums.length !== 1) return ctx.message("項目の列（1〜2 つ）と、日付の列、数値 1 つを追加してください。日付は「日付の階層」ではなく日付そのものを選択します");
const val = nums[0];
if (/%/.test(val.format ?? "")) return ctx.message("率は合計できません。金額や数量の数値を追加してください");

// ---- 列：年度 → 四半期 → 月 ----
const pad = n => String(n).padStart(2, "0");
const months = new Map(), blank = [];
const periods = new Map(ctx.data.rows.map(r => [r, periodOf(r[date.name])]));
for (const [r, p] of periods) if (p) months.set(`${p.calendarYear}-${pad(p.month)}`, p); else blank.push(r);
const list = [...months.entries()].sort((a, b) => a[0] < b[0] ? -1 : 1).map(([key, p]) => ({ key, p }));
const columns = [...d3.group(list, m => m.p.year)].map(([year, inYear]) => {
  const quarters = [...d3.group(inYear, m => m.p.quarter)].map(([q, ms]) => ({
    label: ms[0].p.quarterText,
    children: [...ms.map(m => ({ label: `${m.p.month}月`, key: m.key })), ...(set["四半期の計"] && ms.length > 1 ? [{ label: "計", key: `${year}Q${q}` }] : [])],
  }));
  return { label: inYear[0].p.yearText, children: [...quarters, { label: "年度計", key: `${year}`, emphasis: true }] };
});
const show = v => v == null ? "" : num(v);
const leaf = c => { if (c.children) c.children.forEach(leaf); else c.format = show; };
columns.forEach(leaf);

// ---- 行：1 回だけ走査して、項目ごとに月・四半期・年度へ足す ----
const rows = order ? [...ctx.data.rows].sort((a, b) => (a[order.name] ?? Infinity) - (b[order.name] ?? Infinity)) : ctx.data.rows;
const add = (node, r) => {
  node.source.push(r);
  const p = periods.get(r), v = r[val.name];
  if (!p || v == null) return;
  for (const k of [`${p.calendarYear}-${pad(p.month)}`, `${p.year}Q${p.quarter}`, `${p.year}`]) node.values[k] = (node.values[k] ?? 0) + v;
};
const create = name => ({ name, values: {}, source: [], kids: new Map() });
const label = (r, c) => r[c.name] == null || r[c.name] === "" ? "（空白）" : ctx.format(r[c.name], c.name);
const all = create(TOTAL);
for (const r of rows) {
  add(all, r);
  let node = all;
  for (const c of items) {
    const name = label(r, c);
    if (!node.kids.has(name)) node.kids.set(name, create(name));
    add(node = node.kids.get(name), r);
  }
}
const flat = (n, level) => [{ names: [[n.name, level]], values: n.values, source: n.source }, ...[...n.kids.values()].flatMap(k => flat(k, level + 1))];
const body = [...all.kids.values()].flatMap(n => flat(n, 0));
if (TOTAL) body.push({ names: [TOTAL], kind: "total", values: all.values });

// ---- 数値の表記：単位は表全体で 1 つ（いちばん大きい年度計から決める）。負の数は △ ----
const big = d3.max([all, ...all.kids.values()], n => d3.max(Object.values(n.values), Math.abs)) || 0;
const unit = ctx.unit(big, { column: val.name, fixed: big >= 1e9 ? "百万" : big >= 1e6 ? "千" : "なし" });
const num = v => { const n = Math.round(v / unit.divisor) || 0; return (n < 0 ? "△" : "") + Math.abs(n).toLocaleString("ja-JP"); };
ctx.table({
  rowHeaders: [items.map(c => c.name).join("・")],
  columns,
  rows: body,
  unit: unit.text ? `（${unit.text}）` : "",
  note: blank.length ? `日付が空白の ${blank.length.toLocaleString("ja-JP")} 行は含みません` : "",
  look: LOOKS[set["見た目"]],
  lines: set["縦の罫線"] ? "grid" : "rows",
});
```

## ダンベル

必要なフィールド：項目 ＋ 数値 2 つ（前・後の順）

```js
// ダンベル：項目ごとに 2 つの値を点で置き、線で結ぶ（前年と今年、計画と実績などの差を見る）。差の大きい順に並べる。
// 列：項目（文字か日付の列）1 つ、数値を 前・後 の順に 2 つ
const cat = ctx.data.columns.find(c => !c.isMeasure);
const [a, b] = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !b) return ctx.message("項目（文字か日付の列）と、数値を 前・後 の順に 2 つ追加してください");
const F = ctx.fonts, th = ctx.theme, R = 6;
const rows = ctx.data.rows.filter(r => r[a.name] != null && r[b.name] != null).sort((p, q) => (q[b.name] - q[a.name]) - (p[b.name] - p[a.name]));
const legend = ctx.legend([{ key: a.name, color: th.muted }, { key: b.name, color: ctx.color(b.name) }], { toggle: false });
const TOP = legend.height + 8, bottom = ctx.height - F.axis.size - 12;
const labelW = Math.min(ctx.width * 0.3, d3.max(rows, r => ctx.text.width(ctx.format(r[cat.name], cat.name), F.axis.size)) + 8);
const left = labelW + 8, right = ctx.width - 16;
const all = rows.flatMap(r => [r[a.name], r[b.name]]);
const va = ctx.valueAxis({ min: d3.min(all), max: d3.max(all), length: right - left, size: F.axis.size, column: b.name, horizontal: true, includeZero: false });
const x = d3.scaleLinear().domain(va.domain).range([left, right]);
const y = d3.scaleBand().domain(rows.map((_, i) => i)).range([TOP, bottom]).padding(0.3);
// 行が低いときは、項目名を間引き、差のラベルは表示しない（重ならないように）
const every = Math.max(1, Math.ceil((F.axis.size + 2) / y.step()));
const showDiff = y.step() >= F.label.size + 2;
const svg = ctx.svg();
va.ticks.forEach((t, k) => {
  svg.append("line").attr("x1", x(t)).attr("x2", x(t)).attr("y1", TOP).attr("y2", bottom).attr("stroke", th.line).attr("stroke-dasharray", "1 3");
  svg.append("text").attr("x", x(t)).attr("y", bottom + F.axis.size + 4).attr("text-anchor", "middle").style("font", F.axis.css).attr("fill", F.axis.color).text(va.labels[k]);
});
if (va.unitText) svg.append("text").attr("x", right).attr("y", TOP - 2).attr("text-anchor", "end").style("font", F.axis.css).attr("fill", F.axis.color).text(va.unitText);
rows.forEach((r, i) => {
  const cy = y(i) + y.bandwidth() / 2, x1 = x(r[a.name]), x2 = x(r[b.name]);
  const d = ctx.diff(r[b.name], r[a.name], { column: b.name });
  const g = svg.append("g").attr("opacity", ctx.isSelected(r) ? 1 : 0.4).style("cursor", "pointer")
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip());
  ctx.keyboard(g, r, `${ctx.format(r[cat.name], cat.name)} ${a.name} ${ctx.format(r[a.name], a.name)}、${b.name} ${ctx.format(r[b.name], b.name)}`);
  if (i % every === 0) g.append("text").attr("x", labelW).attr("y", cy).attr("dy", "0.32em").attr("text-anchor", "end").style("font", F.axis.css).attr("fill", F.axis.color).text(ctx.text.fit(ctx.format(r[cat.name], cat.name), labelW, F.axis.size));
  g.append("line").attr("x1", x1).attr("x2", x2).attr("y1", cy).attr("y2", cy).attr("stroke", d.color).attr("stroke-width", 3);
  // ハイコントラストでは色が前景色だけになるので、前の点は中抜きにして区別する
  g.append("circle").attr("cx", x1).attr("cy", cy).attr("r", R).attr("fill", ctx.highContrast ? th.background : th.muted).attr("stroke", ctx.highContrast ? th.text : null).attr("stroke-width", 2);
  g.append("circle").attr("cx", x2).attr("cy", cy).attr("r", R).attr("fill", ctx.color(b.name));
  // 差のラベル：後の点の外側（入らなければ出さない）
  const out = x2 >= x1 ? x2 + R + 4 : x2 - R - 4;
  const w = ctx.text.width(d.diffText, F.label.size);
  if (showDiff && (x2 >= x1 ? out + w <= right + 16 : out - w >= left)) g.append("text").attr("x", out).attr("y", cy).attr("dy", "0.32em").attr("text-anchor", x2 >= x1 ? "start" : "end")
    .style("font", F.label.css).attr("fill", d.color).text(d.diffText);
});
```

## カレンダーヒートマップ

必要なフィールド：日付 ＋ 数値 1 つ

```js
// カレンダーヒートマップ：日ごとの値を、週（列）× 曜日（行）のます目の濃さで表示する。年が変わると行を分ける。
// 列：日付の列 1 つ、数値 1 つ（日付の階層でなく日付そのものを追加する）
const date = ctx.data.columns.find(c => c.type === "date");
const num = ctx.data.columns.find(c => c.isMeasure);
if (!date || !num) return ctx.message("日付の列（日付の階層でなく日付そのもの）と数値を 1 つずつ追加してください");
const F = ctx.fonts, th = ctx.theme;
const rows = ctx.data.rows.filter(r => r[date.name] instanceof Date && r[num.name] != null);
if (!rows.length) return ctx.message("値がありません");
const years = d3.groups(rows, r => r[date.name].getFullYear()).sort((p, q) => p[0] - q[0]);
const WEEK_START = 1; // 週の始まり（0 = 日曜、1 = 月曜）
const dayIndex = d => (d.getDay() - WEEK_START + 7) % 7;
const weekOf = d => { const y0 = new Date(d.getFullYear(), 0, 1); return Math.floor((d3.timeDay.count(y0, d) + dayIndex(y0)) / 7); };
const LEFT = ctx.text.width("月", F.axis.size) + 10, YEAR_H = F.axis.size + 6, MONTH_H = F.axis.size + 4, LEGEND_H = 24, GAP = 8;
// 1 年を 1 行（1〜12 月）か 2 行（1〜6 月・7〜12 月）で表示する。ます目が大きくなるほうを選ぶ（縦長の枠では 2 行）
const segmentsOf = n => d3.range(n).map(s => {
  const m0 = s * 12 / n, m1 = (s + 1) * 12 / n;
  return { m0, m1 };
});
const layoutOf = n => {
  const segs = segmentsOf(n), lines = years.length * n;
  const weeks = d3.max(years, ([y]) => d3.max(segs, g => weekOf(new Date(y, g.m1, 0)) - weekOf(new Date(y, g.m0, 1)) + 1));
  const byWidth = (ctx.width - LEFT - 8) / weeks;
  const byHeight = (ctx.height - LEGEND_H - years.length * YEAR_H - lines * (MONTH_H + GAP)) / (7 * lines);
  return { n, segs, byWidth, byHeight, square: Math.min(byWidth, byHeight) };
};
const layout = [layoutOf(1), layoutOf(2)].sort((a, b) => b.square - a.square)[0];
// ます目の大きさ：横は幅で決め、高さに余りがあれば縦に伸ばす（横幅の 1.6 倍まで）
const cell = Math.max(4, Math.min(layout.byWidth, layout.byHeight));
const cellH = Math.max(4, Math.min(layout.byHeight, cell * 1.6));
const color = d3.scaleLinear().domain([d3.min(rows, r => r[num.name]), d3.max(rows, r => r[num.name])]).range([th.band, ctx.color(num.name)]);
const svg = ctx.svg();
let top = LEGEND_H;
years.forEach(([year, list]) => {
  svg.append("text").attr("x", 0).attr("y", top + F.axis.size).style("font", F.axisTitle.css).attr("fill", F.axisTitle.color).text(`${year}年`);
  top += YEAR_H;
  layout.segs.forEach(g => {
    const gy = top + MONTH_H, w0 = weekOf(new Date(year, g.m0, 1));
    // 月の名前（その月の 1 日の週の上）。前の月の名前と重なるときは表示しない（狭い枠）
    let nextX = -Infinity;
    d3.range(g.m0, g.m1).forEach(m => {
      const mx = LEFT + (weekOf(new Date(year, m, 1)) - w0) * cell, label = `${m + 1}月`;
      if (mx < nextX) return;
      svg.append("text").attr("x", mx).attr("y", gy - 4).style("font", F.axis.css).attr("fill", F.axis.color).text(label);
      nextX = mx + ctx.text.width(label, F.axis.size) + 4;
    });
    ["月", "水", "金"].forEach((t, k) => svg.append("text").attr("x", LEFT - 6).attr("y", gy + (k * 2 + (WEEK_START === 1 ? 0 : 1)) * cellH + cellH / 2).attr("dy", "0.32em").attr("text-anchor", "end").style("font", F.axis.css).attr("fill", F.axis.color).text(t));
    list.filter(r => { const m = r[date.name].getMonth(); return m >= g.m0 && m < g.m1; }).forEach(r => {
      const d = r[date.name];
      svg.append("rect").attr("x", LEFT + (weekOf(d) - w0) * cell + 1).attr("y", gy + dayIndex(d) * cellH + 1).attr("width", cell - 2).attr("height", cellH - 2).attr("rx", 2)
        .attr("fill", color(r[num.name])).attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
        .on("click", e => ctx.select(r, e))
        .on("contextmenu", e => ctx.contextMenu(r, e))
        .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
        .call(sel => ctx.keyboard(sel, r, `${d.toLocaleDateString("ja-JP")} ${ctx.format(r[num.name], num.name)}`));
    });
    top = gy + 7 * cellH + GAP;
  });
});
// 色の凡例（少ない ↔ 多い）
const lg = svg.append("g").attr("transform", `translate(4, 4)`);
lg.append("text").attr("x", 0).attr("y", 12).style("font", F.legend.css).attr("fill", F.legend.color).text(`${num.name}：少ない`);
const lx = ctx.text.width(`${num.name}：少ない`, F.legend.size) + 6;
d3.range(5).forEach(k => lg.append("rect").attr("x", lx + k * 14).attr("y", 2).attr("width", 12).attr("height", 12).attr("rx", 2).attr("fill", color(color.domain()[0] + (color.domain()[1] - color.domain()[0]) * k / 4)));
lg.append("text").attr("x", lx + 5 * 14 + 4).attr("y", 12).style("font", F.legend.css).attr("fill", F.legend.color).text("多い");
```

## ガント

必要なフィールド：タスク（＋フェーズ）＋ 開始・終了の日付（＋進捗）

```js
// ガント：タスクごとに開始〜終了の横棒を時間の軸に並べる。数値（0〜1 の進捗）があれば棒の中を濃く塗り、今日の線を引く。
// 列：文字の列（フェーズ・タスクの順。1 つならタスク）、日付の列を 開始・終了 の順に 2 つ、進捗（任意）
const texts = ctx.data.columns.filter(c => c.type === "text");
const [start, end] = ctx.data.columns.filter(c => c.type === "date");
const progress = ctx.data.columns.find(c => c.isMeasure);
if (!texts.length || !end) return ctx.message("タスク（文字の列）と、日付の列を 開始・終了 の順に 2 つ追加してください");
const task = texts[texts.length - 1], phase = texts.length > 1 ? texts[0] : null;
const F = ctx.fonts, th = ctx.theme;
const rows = ctx.data.rows.filter(r => r[start.name] instanceof Date && r[end.name] instanceof Date).sort((p, q) => p[start.name] - q[start.name]);
if (!rows.length) return ctx.message("開始・終了の日付がありません");
// 左の列：フェーズの名前の列（あれば）とタスクの名前の列
const phaseW = phase ? Math.min(ctx.width * 0.15, d3.max(rows, r => ctx.text.width(ctx.format(r[phase.name], phase.name), F.axisTitle.size)) + 12) : 0;
const labelW = phaseW + Math.min(ctx.width * 0.3, d3.max(rows, r => ctx.text.width(ctx.format(r[task.name], task.name), F.axis.size)) + 12);
const TOP = F.axis.size * 2 + 14, left = labelW + 8, right = ctx.width - 12;
const x = d3.scaleTime().domain([d3.min(rows, r => r[start.name]), d3.max(rows, r => r[end.name])]).nice().range([left, right]);
const ROW = Math.max(14, Math.min(28, (ctx.height - TOP - 8) / rows.length));
const svg = ctx.svg();
// 上の軸：月（太字）と週の目盛り
x.ticks(d3.timeMonth).forEach(m => {
  svg.append("line").attr("x1", x(m)).attr("x2", x(m)).attr("y1", F.axis.size + 4).attr("y2", TOP + rows.length * ROW).attr("stroke", th.line);
  svg.append("text").attr("x", x(m) + 4).attr("y", F.axis.size + 2).style("font", F.axisTitle.css).attr("fill", F.axisTitle.color).text(`${m.getMonth() + 1}月`);
});
const weeks = x.ticks(d3.timeMonday);
if ((right - left) / weeks.length > ctx.text.width("30", F.axis.size) + 6) weeks.forEach(w => {
  svg.append("line").attr("x1", x(w)).attr("x2", x(w)).attr("y1", TOP - 4).attr("y2", TOP + rows.length * ROW).attr("stroke", th.line).attr("stroke-dasharray", "1 3");
  svg.append("text").attr("x", x(w) + 2).attr("y", TOP - 6).style("font", F.axis.css).attr("fill", F.axis.color).text(w.getDate());
});
let lastPhase = null;
rows.forEach((r, i) => {
  const y = TOP + i * ROW, x1 = x(r[start.name]), x2 = Math.max(x1 + 2, x(r[end.name]));
  // フェーズが変わる所に区切りの線と名前
  if (phase && r[phase.name] !== lastPhase) {
    lastPhase = r[phase.name];
    svg.append("line").attr("x1", 0).attr("x2", right).attr("y1", y).attr("y2", y).attr("stroke", th.muted);
    svg.append("text").attr("x", 2).attr("y", y + ROW / 2).attr("dy", "0.32em").style("font", F.axisTitle.css).attr("fill", F.axisTitle.color).text(ctx.text.fit(ctx.format(r[phase.name], phase.name), phaseW - 8, F.axisTitle.size));
  }
  const g = svg.append("g").attr("opacity", ctx.isSelected(r) ? 1 : 0.4).style("cursor", "pointer")
    .on("click", e => ctx.select(r, e))
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip());
  ctx.keyboard(g, r, `${r[task.name]} ${r[start.name].toLocaleDateString("ja-JP")}〜${r[end.name].toLocaleDateString("ja-JP")}`);
  g.append("text").attr("x", labelW).attr("y", y + ROW / 2).attr("dy", "0.32em").attr("text-anchor", "end").style("font", F.axis.css).attr("fill", F.axis.color).text(ctx.text.fit(ctx.format(r[task.name], task.name), labelW - phaseW - 4, F.axis.size));
  const h = ROW * 0.6, by = y + (ROW - h) / 2;
  g.append("rect").attr("x", x1).attr("y", by).attr("width", x2 - x1).attr("height", h).attr("rx", 2).attr("fill", ctx.color(phase ? ctx.format(r[phase.name], phase.name) : task.name)).attr("fill-opacity", progress ? 0.35 : 1);
  if (progress && r[progress.name] > 0) g.append("rect").attr("x", x1).attr("y", by).attr("width", (x2 - x1) * Math.min(1, r[progress.name])).attr("height", h).attr("rx", 2).attr("fill", ctx.color(phase ? ctx.format(r[phase.name], phase.name) : task.name));
});
// 今日の線（範囲の中にあるときだけ）
const today = new Date();
if (today >= x.domain()[0] && today <= x.domain()[1]) {
  svg.append("line").attr("x1", x(today)).attr("x2", x(today)).attr("y1", TOP - 4).attr("y2", TOP + rows.length * ROW).attr("stroke", th.bad).attr("stroke-width", 2);
  svg.append("text").attr("x", x(today) + 3).attr("y", TOP + rows.length * ROW + F.axis.size + 2).style("font", F.axis.css).attr("fill", th.bad).text("今日");
}
```

## スモールマルチプル

必要なフィールド：分ける列（国など）＋ 項目（月など）＋ 数値 1 つ

```js
// スモールマルチプル：分ける列（国・支店など）ごとに小さな折れ線を格子に並べる。列：分ける列・項目（月など）・数値 1 つ
// 枠の割り付けは ctx.grid、各グラフの軸・目盛り・省略は ctx.cartesian の area が行う。値の軸は全グラフでそろえる（比べやすい）
const [split, cat] = ctx.data.columns.filter(c => !c.isMeasure);
const val = ctx.data.columns.find(c => c.isMeasure);
if (!split || !cat || !val) return ctx.message("分ける列（国など）・項目（月など）・数値を 1 つずつ追加してください");
const groups = d3.groups(ctx.data.rows, r => ctx.format(r[split.name], split.name));
const max = d3.max(ctx.data.rows, r => r[val.name]) ?? 0, min = Math.min(0, d3.min(ctx.data.rows, r => r[val.name]) ?? 0);
const F = ctx.fonts, TITLE = F.axisTitle.size + 6;
ctx.grid(groups.length, { gap: 12 }).forEach((box, i) => {
  const [name, rows] = groups[i];
  const chart = ctx.cartesian({ rows, category: cat.name, min, max, column: val.name, title: "", categoryTitle: "", top: TITLE, area: box, key: name });
  chart.svg.append("text").attr("x", 2).attr("y", F.axisTitle.size).style("font", F.axisTitle.css).style("font-weight", 600).attr("fill", F.axisTitle.color).text(ctx.text.fit(name, box.width - 4, F.axisTitle.size));
  const path = d3.line().x(r => chart.center(chart.indexOf(r))).y(r => chart.y(r[val.name] ?? 0));
  chart.plot.append("path").attr("d", path(rows)).attr("fill", "none").call(ctx.paint, val.name, "line").attr("stroke-width", 2);
  rows.forEach(r => chart.plot.append("circle").attr("cx", chart.center(chart.indexOf(r))).attr("cy", chart.y(r[val.name] ?? 0)).attr("r", 6).attr("fill", "transparent")
    .on("click", e => ctx.select(r, e)).on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip()));
});
```

## 範囲を拡大する時系列

必要なフィールド：日付 ＋ 数値 1 つ

```js
// 範囲を拡大する時系列：下の全体図をドラッグすると、上の詳細図がその期間に寄る（外をクリックで全体、← → で動かす）。
// 列：日付の列 1 つ、数値 1 つ。範囲の保存・読み戻し・解除は ctx.zoom が行う
const date = ctx.data.columns.find(c => c.type === "date");
const val = ctx.data.columns.find(c => c.isMeasure);
if (!date || !val) return ctx.message("日付の列と、数値を 1 つずつ追加してください");
const F = ctx.fonts, th = ctx.theme;
const rows = ctx.data.rows.filter(r => r[date.name] instanceof Date).sort((a, b) => a[date.name] - b[date.name]);
const OVERVIEW = Math.max(40, Math.round(ctx.height * 0.22)), GAP = 24, LEFT = 44, RIGHT = 12, TOP = 22;
const svg = ctx.svg();
const full = d3.scaleTime().domain(d3.extent(rows, r => r[date.name])).range([LEFT, ctx.width - RIGHT]);
const max = d3.max(rows, r => r[val.name]) ?? 0;
// 下：全体図（薄い面）とブラシ
const oy0 = ctx.height - 18, oy1 = oy0 - OVERVIEW;
const oy = d3.scaleLinear().domain([0, max]).range([oy0, oy1]);
svg.append("path").attr("d", d3.area().x(r => full(r[date.name])).y0(oy0).y1(r => oy(r[val.name] ?? 0))(rows)).attr("fill", ctx.color(val.name)).attr("fill-opacity", 0.3);
svg.append("g").attr("transform", `translate(0,${oy0})`).call(d3.axisBottom(full).ticks(Math.max(2, Math.floor((ctx.width - LEFT) / 90))).tickSizeOuter(0))
  .call(g => g.selectAll("text").style("font", F.axis.css).attr("fill", F.axis.color)).call(g => g.selectAll("line,path").attr("stroke", th.line));
const zoom = ctx.zoom({ svg, scale: full, area: { x: LEFT, y: oy1, width: ctx.width - LEFT - RIGHT, height: OVERVIEW } });
// 上：詳細図（選んだ範囲）
const bottom = oy1 - GAP;
const x = d3.scaleTime().domain(zoom.domain).range([LEFT, ctx.width - RIGHT]);
const shown = rows.filter(r => r[date.name] >= zoom.domain[0] && r[date.name] <= zoom.domain[1]);
const va = ctx.valueAxis({ min: 0, max: d3.max(shown, r => r[val.name]) ?? 0, length: bottom - TOP, size: F.axis.size, column: val.name });
const y = d3.scaleLinear().domain(va.domain).range([bottom, TOP]);
va.ticks.forEach((t, k) => {
  svg.append("line").attr("x1", LEFT).attr("x2", ctx.width - RIGHT).attr("y1", y(t)).attr("y2", y(t)).attr("stroke", th.line).attr("stroke-dasharray", t === 0 ? null : "1 3");
  svg.append("text").attr("x", LEFT - 6).attr("y", y(t)).attr("dy", "0.32em").attr("text-anchor", "end").style("font", F.axis.css).attr("fill", F.axis.color).text(va.labels[k]);
});
if (va.unitText) svg.append("text").attr("x", 2).attr("y", TOP - 8).style("font", F.axis.css).attr("fill", F.axis.color).text(va.unitText);
svg.append("g").attr("transform", `translate(0,${bottom})`).call(d3.axisBottom(x).ticks(Math.max(2, Math.floor((ctx.width - LEFT) / 90))).tickSizeOuter(0))
  .call(g => g.selectAll("text").style("font", F.axis.css).attr("fill", F.axis.color)).call(g => g.selectAll("line,path").attr("stroke", th.line));
svg.append("path").attr("d", d3.line().x(r => x(r[date.name])).y(r => y(r[val.name] ?? 0))(shown)).attr("fill", "none").call(ctx.paint, val.name, "line").attr("stroke-width", 2);
```

## なげなわ選択の散布図

必要なフィールド：詳細 ＋ 凡例（任意）＋ 数値（横・縦の順に 2 つ。3 つ目で点の大きさ）

```js
// なげなわ選択の散布図：点の無い所をドラッグして自由な形で囲むと、内側の点を選択し、ほかのビジュアルを絞り込む。
// 標準の散布図の四角形のなげなわ選択と同じく、Shift を押したまま囲むと追加、Ctrl を押したまま囲むと選択を切り替える（選択済みの点は外れる）。
// 点のクリック・空いた所のクリックで解除・Ctrl+Shift+C・右クリックのメニュー・ツールヒントは散布図と同じ。
// 列：詳細（文字の列）1 つ、凡例（文字の列、任意）、数値を 横・縦 の順に 2 つ（3 つ目を追加すると点の大きさ）
const [cat, grp] = ctx.data.columns.filter(c => !c.isMeasure);
const [xc, yc, sc] = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !yc) return ctx.message("詳細（文字の列）と、数値を 横・縦 の順に 2 つ追加してください");
const th = ctx.theme, F = ctx.fonts;
const keyOf = r => grp ? ctx.format(r[grp.name], grp.name) : xc.name;
let rows = ctx.data.rows.filter(r => r[xc.name] != null && r[yc.name] != null);
const legend = grp ? ctx.legend([...new Set(rows.map(keyOf))].map(k => ({ key: k, color: ctx.color(k) })), { title: grp.name }) : null;
if (legend) rows = rows.filter(r => !legend.isHidden(keyOf(r)));
const chart = ctx.xy({
  top: legend ? legend.height : 0,
  x: { min: d3.min(rows, r => r[xc.name]), max: d3.max(rows, r => r[xc.name]), column: xc.name },
  y: { min: d3.min(rows, r => r[yc.name]), max: d3.max(rows, r => r[yc.name]), column: yc.name },
});
const { plot, svg, x, y } = chart;
const size = sc ? d3.scaleSqrt().domain([0, d3.max(rows, r => Math.abs(r[sc.name] ?? 0)) || 1]).range([3, 24]) : () => 6;
const radiusOf = r => sc ? size(Math.abs(r[sc.name] ?? 0)) : 6;
const label = r => `${ctx.format(r[cat.name], cat.name)} ${xc.name} ${ctx.format(r[xc.name], xc.name)}、${yc.name} ${ctx.format(r[yc.name], yc.name)}`;

// なげなわ選択を受ける面（点より下）。点の上で押したときは点の選択になる
const hit = plot.append("rect").attr("x", chart.left).attr("y", chart.top).attr("width", Math.max(0, chart.right - chart.left))
  .attr("height", Math.max(0, chart.bottom - chart.top)).attr("fill", "transparent").style("cursor", "crosshair").style("touch-action", "none");

// 選択したときの囲み（選択が残っている間は、囲んだ形を薄く残す。Shift・Ctrl で重ねた囲みも）
if (!ctx.hasSelection()) ctx.state.lassos = null;
(ctx.state.lassos ?? []).forEach(poly => plot.append("path").attr("d", `M${poly.join("L")}Z`).attr("fill", th.text).attr("fill-opacity", 0.04)
  .attr("stroke", th.text).attr("stroke-opacity", 0.35).attr("stroke-dasharray", "4 3").style("pointer-events", "none"));

// 点（大きい点を先に描画し、小さい点が隠れないようにする）
[...rows].sort((a, b) => radiusOf(b) - radiusOf(a)).forEach(r => {
  plot.append("circle").attr("cx", x(r[xc.name])).attr("cy", y(r[yc.name])).attr("r", radiusOf(r))
    .call(ctx.paint, keyOf(r)).attr("fill-opacity", sc ? 0.7 : 1).attr("stroke", ctx.highContrast ? th.text : th.background)
    .attr("opacity", ctx.isSelected(r) ? 1 : 0.4)
    .on("click", e => { ctx.state.lassos = null; ctx.select(r, e); })
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, label(r)));
});

// ドラッグ中の線（点線が流れる）
const ink = plot.append("g").style("pointer-events", "none");
let pts = null;
hit.on("pointerdown", e => {
  if (e.button !== 0) return;
  e.preventDefault();
  hit.node().setPointerCapture(e.pointerId);
  pts = [d3.pointer(e, plot.node())];
  ink.selectAll("*").remove();
  ink.append("path").attr("class", "area").attr("fill", th.text).attr("fill-opacity", 0.06);
  ink.append("path").attr("class", "edge").attr("fill", "none").attr("stroke", th.text).attr("stroke-width", 1.5)
    .attr("stroke-dasharray", "5 4").attr("stroke-linejoin", "round")
    .append("animate").attr("attributeName", "stroke-dashoffset").attr("from", 0).attr("to", -18).attr("dur", "0.8s").attr("repeatCount", "indefinite");
  ctx.hideTooltip();
});
hit.on("pointermove", e => {
  if (!pts) return;
  const p = d3.pointer(e, plot.node()), q = pts[pts.length - 1];
  if (Math.hypot(p[0] - q[0], p[1] - q[1]) < 3) return;
  pts.push(p);
  const d = `M${pts.join("L")}`;
  ink.select(".edge").attr("d", d);
  ink.select(".area").attr("d", `${d}Z`);
});
const finish = e => {
  if (!pts) return;
  const poly = pts;
  pts = null;
  ink.selectAll("*").remove();
  const [x0, x1] = d3.extent(poly, p => p[0]), [y0, y1] = d3.extent(poly, p => p[1]);
  if (poly.length < 3 || (x1 - x0 < 6 && y1 - y0 < 6)) return; // 動かしていなければクリック（空いた所のクリックで選択を解除）
  // ドラッグのあとに来るクリックで選択が外れないように、この 1 回だけ止める
  const swallow = ev => { ev.preventDefault(); ev.stopPropagation(); };
  window.addEventListener("click", swallow, { capture: true, once: true });
  setTimeout(() => window.removeEventListener("click", swallow, { capture: true }), 0);
  const inside = rows.filter(r => d3.polygonContains(poly, [x(r[xc.name]), y(r[yc.name])]));
  const toggle = e.ctrlKey || e.metaKey, add = !toggle && e.shiftKey;
  const keep = (toggle || add) && ctx.hasSelection();
  // Shift はまだ選んでいない点だけを足す（選んである点を Ctrl 付きで渡すと外れる）。Ctrl はそのまま渡して切り替える
  const targets = add && keep ? inside.filter(r => !ctx.isSelected(r)) : inside;
  if (!targets.length) { if (!keep) { ctx.state.lassos = null; ctx.clearSelection(); } return; }
  const shape = poly.map(p => p.map(v => Math.round(v)));
  ctx.state.lassos = keep ? [...(ctx.state.lassos ?? []), shape] : [shape];
  // ctx.select は Ctrl（⌘）のイベントのときだけ今の選択に足すので、Shift のときは Ctrl のイベントとして渡す
  ctx.select(targets, keep ? { ctrlKey: true, stopPropagation() {} } : e);
};
hit.on("pointerup", finish).on("pointercancel", () => { pts = null; ink.selectAll("*").remove(); });

// 右上の案内：何件を選んでいるか・解除のボタン（選択が無ければ操作の案内）
const chosen = ctx.hasSelection() ? rows.filter(r => ctx.isSelected(r)).length : 0;
const chip = d3.select(ctx.el).style("position", "relative").append("div")
  .style("position", "absolute").style("right", `${ctx.width - chart.right}px`).style("top", `${chart.top + 4}px`)
  .style("display", "flex").style("align-items", "center").style("gap", "8px").style("padding", "4px 6px 4px 10px")
  .style("font", F.label.css).style("color", th.text).style("background", th.background)
  .style("border", `1px solid ${th.line}`).style("border-radius", "4px")
  .style("box-shadow", ctx.highContrast ? null : "0 0 2px rgba(0,0,0,.12), 0 2px 4px rgba(0,0,0,.14)");
if (!ctx.responsive.labels) chip.style("display", "none"); // 小さい枠では出さない
if (chosen) {
  chip.append("span").html(ctx.html`<b>${chosen}</b> 件を選択`);
  chip.append("button").text("解除").attr("title", "選択を解除（Ctrl+Shift+C）")
    .style("font", F.label.css).style("color", th.text).style("background", "transparent").style("border", `1px solid ${th.line}`)
    .style("border-radius", "4px").style("padding", "1px 8px").style("cursor", "pointer")
    .on("click", e => { e.stopPropagation(); ctx.state.lassos = null; ctx.clearSelection(); });
} else {
  chip.style("padding", "4px 10px").style("pointer-events", "none").style("color", th.muted).style("box-shadow", null)
    .text("ドラッグで囲んで選択・Shift で追加");
}
```

## 経営サマリー

必要なフィールド：「行の階層（小計あり）」に 区分（地域など）→ 日付（月まで展開）、「値」に 売上・計画・計画比 のメジャー

```js
// 経営サマリー（テンプレート。Web の管理画面の作法を Fluent 2 の見た目で）：左のナビ・上のバー（期間の切り替え）・KPI カード・
// 主役の推移・棒つきのランキング・状況のバッジつきの明細を、1 つのビジュアルの中に置く。ナビの項目ごとに画面を切り替える。
// フィールド：「行の階層（小計あり）」に 区分の列（例：地域）→ 日付の列の順、「値」にメジャー（例：売上・計画・計画比）。
// 日付は、月初の日付の列・ふつうの日付の列・自動の日付の階層（年・四半期・月・日）のどれでもよい。月ごとにまとめる（階層は月まで展開する）。
// KPI の値は Power BI が計算した合計（比のメジャーも合う）。期間を絞ったときと区分を複数選んだときは月の値を足す（比は分子と分母を足してから割る）。
// 区分のボタンとランキングを押すと、ほかのビジュアルも絞り込む。期間の切り替えはこのビジュアルの中だけに効く。
// 幅で KPI を 4 → 2 列、カードを 2 → 1 列にし、スマホほどの幅（480px 未満）ではナビを下のタブにする。

// ---- 設定（ここだけ直せば使い回せる）----
const TITLE = "経営サマリー";
const ACTUAL = "売上", PLAN = "計画";             // 推移の縦棒と点線にするメジャー
const KPIS = [                                   // KPI カード（4 つまでが読みやすい）
  { measure: "売上", vs: "計画" },                // vs：説明の行で比べる相手
  { measure: "計画" },
  { measure: "計画比", ratio: ["売上", "計画"], good: 1 },   // ratio：複数の月・区分は「分子の合計 ÷ 分母の合計」。good：この値以上なら良い
];
const PERIODS = [{ key: "3", label: "3か月", n: 3 }, { key: "6", label: "6か月", n: 6 }, { key: "all", label: "すべて" }];
const TOP = 5;                                    // ランキングに出す数（「すべて表示」で全部）
const PAGES = [
  { key: "home", label: "ホーム", icon: "home" },
  { key: "trend", label: "推移", icon: "chart" },
  { key: "rank", label: "ランキング", icon: "rank" },
  { key: "detail", label: "明細", icon: "table" },
];

// ---- 見た目（Fluent 2：角 4・8px、影 shadow4・16、線 neutralStroke2、選択の印は 3px の線）----
const th = ctx.theme, F = ctx.fonts, hc = ctx.highContrast;
const accent = hc ? th.text : ctx.color(0);
const mix = t => d3.interpolateRgb(th.background, th.text)(t);
const subtle = mix(0.04), hover = mix(0.07), stroke = hc ? th.text : mix(0.12);
const soft = c => hc ? th.background : d3.interpolateRgb(th.background, c)(0.14);
const phone = ctx.width < 480;
const st = ctx.state;
const navOpen = !phone && (st.navOpen ?? ctx.width >= 900);
const page = PAGES.some(p => p.key === st.page) ? st.page : PAGES[0].key;
const font = `"Segoe UI", "Segoe UI Web (West European)", ${F.label.family}`;
const shadow = n => hc ? "none" : `0 0 2px rgba(0,0,0,.12),0 ${n / 2}px ${n}px rgba(0,0,0,.14)`;
const mainW = ctx.width - (phone ? 0 : navOpen ? 200 : 48);
const kpiCols = !phone && mainW >= KPIS.length * 180 ? KPIS.length : mainW < 360 ? 1 : Math.min(2, KPIS.length);   // 4 → 2 → 1 列（2 列で余った 1 枚は横いっぱい）
const twoCols = mainW >= 720;
// forced-color-adjust:none：Windows のハイコントラストは HTML の背景の色を消す（棒が消える）。色は ctx.theme のハイコントラストの色を使う
const css = `
.app{position:absolute;inset:0;forced-color-adjust:none;display:flex;flex-direction:${phone ? "column-reverse" : "row"};font-family:${font};color:${th.text};background:${subtle};font-size:14px}
.nav{${phone ? `height:56px;flex-direction:row;justify-content:space-around;border-top:1px solid ${stroke}` : `width:${navOpen ? 200 : 48}px;flex-direction:column;border-right:1px solid ${stroke}`};background:${th.background};display:flex;padding:4px;gap:2px;box-sizing:border-box;overflow:hidden;flex:none}
.item{position:relative;display:flex;align-items:center;gap:12px;height:40px;padding:0 10px;border-radius:4px;border:0;background:none;color:${th.text};font:inherit;cursor:pointer;text-align:left;white-space:nowrap}
.nav.phone .item{flex-direction:column;justify-content:center;gap:2px;height:48px;flex:1;font-size:11px;padding:0}
.item:hover{background:${hover}}
button:focus-visible{outline:2px solid ${th.text};outline-offset:-2px}
.item[aria-current=page]{background:${phone ? "none" : hover};font-weight:600;color:${phone && !hc ? accent : th.text}}
.nav:not(.phone) .item[aria-current=page]::before{content:"";position:absolute;left:0;top:10px;bottom:10px;width:3px;border-radius:2px;background:${accent}}
.item svg{flex:none}
.main{flex:1;display:flex;flex-direction:column;min-width:0;min-height:0;position:relative}
.top{height:48px;display:flex;align-items:center;gap:12px;padding:0 ${phone ? 12 : 16}px;background:${th.background};border-bottom:1px solid ${stroke};flex:none}
.title{font-size:16px;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-width:0}
.muted{color:${th.muted};white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.spacer{flex:1}
.btn{height:32px;padding:0 12px;border-radius:4px;border:1px solid ${stroke};background:${th.background};color:${th.text};font:inherit;cursor:pointer;display:flex;align-items:center;gap:6px;white-space:nowrap;flex:none}
.btn:hover{background:${hover}}
.seg{display:flex;border:1px solid ${stroke};border-radius:4px;overflow:hidden;flex:none;background:${th.background}}
.seg button{height:30px;padding:0 ${phone ? 8 : 10}px;border:0;background:none;color:${th.text};font:inherit;font-size:13px;cursor:pointer;white-space:nowrap}
.seg button+button{border-left:1px solid ${stroke}}
.seg button:hover{background:${hover}}
.seg button[aria-pressed=true]{background:${soft(accent)};color:${hc ? th.text : accent};font-weight:600;${hc ? "text-decoration:underline" : ""}}
.body{flex:1;overflow:auto;padding:${phone ? 12 : 16}px;display:flex;flex-direction:column;gap:12px}
.banner{flex:none;padding:8px 12px;border-radius:4px;background:${soft(th.badText)};border:1px solid ${hc ? th.text : "transparent"};font-size:13px}
.chips{display:flex;${phone ? "flex-wrap:nowrap;overflow-x:auto;scrollbar-width:none" : "flex-wrap:wrap"};gap:8px;align-items:center;flex:none}
.chip{height:${phone ? 36 : 28}px;padding:0 ${phone ? 16 : 12}px;border-radius:18px;border:1px solid ${stroke};background:${th.background};color:${th.text};font:inherit;font-size:13px;cursor:pointer;display:flex;align-items:center;gap:6px;flex:none}
.chip:hover{background:${hover}}
.chip[aria-pressed=true]{background:${soft(accent)};border-color:${accent};color:${hc ? th.text : accent};font-weight:600}
.card{background:${th.background};border-radius:8px;box-shadow:${shadow(4)};border:${hc ? `1px solid ${th.text}` : "0"};padding:12px 16px;min-width:0;display:flex;flex-direction:column}
.card h3{margin:0 0 8px;font-size:14px;font-weight:600;display:flex;align-items:center;gap:12px;min-height:30px}
.card h3 .name{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.kpis{display:grid;grid-template-columns:repeat(${kpiCols},minmax(0,1fr));gap:12px;flex:none}
.kpi:last-child:nth-child(odd){grid-column:${kpiCols === 2 ? "1 / -1" : "auto"}}
.kpi{padding:${phone ? "10px 12px" : "12px 16px"}}
.kpi .head{display:flex;align-items:center;gap:8px;min-width:0}
.kpi .label{color:${th.muted};font-size:12px;flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.kpi .value{font-size:${phone ? 22 : 26}px;font-weight:600;margin-top:4px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;line-height:1.2}
.kpi .note{font-size:12px;color:${th.muted};margin-top:4px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.badge{display:inline-flex;align-items:center;gap:2px;height:20px;padding:0 6px;border-radius:10px;font-size:12px;font-weight:600;white-space:nowrap;flex:none;border:1px solid ${hc ? th.text : "transparent"}}
.row2{display:grid;grid-template-columns:${twoCols ? "2fr 1fr" : "1fr"};gap:12px;flex:none}
.legend{display:flex;gap:12px;font-size:12px;color:${th.muted};font-weight:400}
.legend span{display:flex;align-items:center;gap:4px}
.empty{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;color:${th.muted};font-size:13px;text-align:center;min-height:80px;padding:8px}
.empty b{color:${th.text};font-size:14px}
.rank{display:flex;flex-direction:column;gap:2px}
.rank button{display:grid;grid-template-columns:20px minmax(3em,1fr) auto;align-items:center;column-gap:8px;row-gap:4px;padding:6px 8px;border:0;border-radius:4px;background:none;color:${th.text};font:inherit;font-size:13px;cursor:pointer;text-align:left}
.rank button:hover{background:${hover}}
.rank button[aria-pressed=true]{background:${soft(accent)}}
.rank .no{color:${th.muted};font-size:12px;text-align:right}
.rank .nm{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.rank .v{font-variant-numeric:tabular-nums;white-space:nowrap}
.rank .track{grid-column:2 / 4;height:6px;border-radius:3px;background:${hc ? th.background : mix(0.08)};border:${hc ? `1px solid ${th.text}` : "0"};position:relative}
.rank .fill{position:absolute;left:0;top:0;bottom:0;border-radius:3px;background:${accent}}
.rank .mark{position:absolute;top:-3px;bottom:-3px;width:2px;background:${th.text}}
.link{border:0;background:none;color:${hc ? th.text : accent};font:inherit;font-size:13px;cursor:pointer;padding:4px 0;text-decoration:underline;align-self:flex-start}
.menu{position:absolute;right:16px;top:44px;min-width:200px;background:${th.background};border-radius:8px;box-shadow:${shadow(16)};padding:4px;z-index:3;border:${hc ? `1px solid ${th.text}` : "0"}}
.menu .item{height:32px;width:100%}
.menu hr{border:0;border-top:1px solid ${stroke};margin:4px 0}
.tip{position:absolute;pointer-events:none;background:${th.background};border-radius:4px;box-shadow:${shadow(8)};border:${hc ? `1px solid ${th.text}` : "0"};padding:6px 10px;font-size:12px;z-index:4;white-space:nowrap}
.tbl{overflow:auto;flex:1;min-height:0}
table{border-collapse:collapse;width:100%;font-size:13px}
th,td{padding:6px 8px;border-bottom:1px solid ${stroke};text-align:right;white-space:nowrap;font-variant-numeric:tabular-nums}
th:first-child,td:first-child{text-align:left}
th{color:${th.muted};font-weight:600;position:sticky;top:0;background:${th.background}}
tr.total td{font-weight:600;border-top:1px solid ${th.text}}
`;
const ICONS = {
  menu: "M3 5h14M3 10h14M3 15h14",
  home: "M3 9l7-6 7 6v8h-5v-5H8v5H3z",
  chart: "M3 17h14M5 14V9M9 14V5M13 14v-7",
  rank: "M3 5h10M3 10h14M3 15h7",
  table: "M3 4h14v12H3zM3 8h14M3 12h14M8 4v12",
  star: "M10 2.5l2.3 4.7 5.2.8-3.8 3.6.9 5.1L10 14.3l-4.6 2.4.9-5.1-3.8-3.6 5.2-.8z",
  filter: "M3 4h14l-5.5 6.5V16l-3 1.5v-7z",
  info: "M10 18a8 8 0 100-16 8 8 0 000 16zM10 9v5M10 6v.1",
};
const icon = (name, size = 20) => ctx.html.raw(`<svg width="${size}" height="${size}" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="${ICONS[name]}"/></svg>`);

// ---- 骨組み（データが足りないときも枠は出し、中に何を追加するかを書く）----
const root = d3.select(ctx.el).append("div").attr("class", "app");
root.on("click", e => e.preventDefault());   // 枠の中のクリックで、ボタンの選択が外れないように
root.append("style").text(css);
const tip = root.append("div").attr("class", "tip").style("display", "none");
const showTip = (e, html) => {
  const box = ctx.el.getBoundingClientRect();
  tip.style("display", null).html(html);
  const w = tip.node().offsetWidth, h = tip.node().offsetHeight;
  tip.style("left", `${Math.max(4, Math.min(e.clientX - box.left + 12, ctx.width - w - 4))}px`).style("top", `${Math.max(4, e.clientY - box.top - h - 8)}px`);
};
const hideTip = () => tip.style("display", "none");

const nav = root.append("nav").attr("class", phone ? "nav phone" : "nav").attr("aria-label", "ナビゲーション");
if (!phone) nav.append("button").attr("class", "item").attr("title", navOpen ? "折りたたむ" : "展開する").attr("aria-expanded", String(navOpen))
  .html(ctx.html`${icon("menu")}`).on("click", () => ctx.save("navOpen", !navOpen));
PAGES.forEach(p => nav.append("button").attr("class", "item").attr("aria-current", p.key === page ? "page" : null).attr("title", p.label)
  .html(ctx.html`${icon(p.icon)}${navOpen || phone ? ctx.html`<span>${p.label}</span>` : ""}`)
  .on("click", () => { if (p.key !== page) ctx.save("page", p.key); }));
const main = root.append("div").attr("class", "main");
const top = main.append("header").attr("class", "top");
top.append("div").attr("class", "title").text(phone ? PAGES.find(p => p.key === page).label : TITLE);
if (!phone && mainW >= 560) top.append("div").attr("class", "muted").text(`/ ${PAGES.find(p => p.key === page).label}`);
top.append("div").attr("class", "spacer");
const body = main.append("div").attr("class", "body");
const emptyState = (parent, title, text) => parent.append("div").attr("class", "empty").html(ctx.html`${icon("info", 24)}<b>${title}</b><span>${text}</span>`);

// ---- データ ----
const tree = ctx.data.tree;
const measures = ctx.data.columns.filter(c => c.isMeasure).map(c => c.name);
const need = [ACTUAL, PLAN, ...KPIS.map(k => k.measure)].filter((m, i, a) => !measures.includes(m) && a.indexOf(m) === i);
if (!tree || !tree.children.length) return void emptyState(body.append("div").attr("class", "card").style("flex", "1"), "データを追加してください",
  "「行の階層（小計あり）」に区分の列（地域など）→ 日付の列（月）を、「値」にメジャーを追加します");
if (need.length) return void emptyState(body.append("div").attr("class", "card").style("flex", "1"), `メジャー「${need.join("」「")}」がありません`,
  `「値」に追加するか、コードの冒頭の名前を合わせてください（今：${measures.join("・") || "なし"}）`);

// 日付の読み取り。月初や日ごとの日付の列・「2026/04」のような年月・日付の階層（年 → 四半期 → 月 → 日）から、年月を読む。
// 階層の年は 2026 という数で届くので、そのまま日付にしない（1970 年になる）。会計年度は暦の年が決まらないので読まない
const columnOf = name => ctx.data.columns.find(c => c.name === name);
const isYear = n => /(年|year)$/i.test(n.column) && !/会計|fiscal/i.test(n.column) && /^(19|20)\d{2}年?$/.test(String(n.value));
const EN = ["jan", "feb", "mar", "apr", "may", "jun", "jul", "aug", "sep", "oct", "nov", "dec"];
const monthNo = n => {
  if (!/(月|月番号|month)$/i.test(n.column) || /会計|fiscal/i.test(n.column)) return null;
  const s = String(n.value), m = /^\d{1,2}月?$/.test(s) ? parseInt(s, 10) : EN.indexOf(s.slice(0, 3).toLowerCase()) + 1;
  return m >= 1 && m <= 12 ? m : null;
};
const yearMonth = (n, year) => {
  if (n.value == null) return null;
  if (n.value instanceof Date || columnOf(n.column)?.type === "date") { const d = new Date(n.value); return isNaN(d) ? null : { t: +new Date(d.getFullYear(), d.getMonth(), 1), day: d.getDate() }; }
  const ym = /^((?:19|20)\d{2})[年/.-]?(\d{1,2})月?$/.exec(String(n.value)), y = ym ? +ym[1] : year, m = ym ? +ym[2] : year ? monthNo(n) : null;
  return m >= 1 && m <= 12 ? { t: +new Date(y, m - 1, 1), day: null } : null;
};
const found = { leaves: false, year: false, blank: false, unread: false, column: "", asIs: true };
// 区分の下の、月の節点（値は Power BI の小計）を集める。日の段まで展開されていても、月の節点で止める
const monthNodes = (node, year, out) => {
  node.children.forEach(c => {
    found.leaves = true;
    const at = yearMonth(c, year);
    if (at) {
      if (at.day !== 1) found.asIs = false;
      found.column = c.column;
      return out.push({ t: at.t, node: c });
    }
    const y = isYear(c) ? parseInt(c.value, 10) : year;
    if (y) found.year = true;
    if (c.children.length) monthNodes(c, y, out);
    else if (c.value == null) found.blank = true;
    else found.unread = true;
  });
  return out;
};
const monthsOf = new Map(tree.children.map(s => [s, monthNodes(s, null, [])]));
const HOW = "ビジュアルの見出しの「階層内で 1 レベル下をすべて展開」（二股の下向き矢印）を、月が出るまで押します";
const levelNames = ctx.data.columns.filter(c => !c.isMeasure).map(c => c.name).join("・");
const guide = (title, text) => emptyState(body.append("div").attr("class", "card").style("flex", "1"), title, text);
if (tree.children.every(s => isYear(s) || yearMonth(s, null))) return void guide("区分が表示されていません",
  `「行の階層（小計あり）」の先頭に区分の列（地域など）、次に日付の列を追加します。「次のレベルに移動」を押したときは、「ドリルアップ」で戻してから、${HOW}`);
if (!found.leaves || (found.unread && found.year)) return void guide("月まで展開してください", HOW);
if (found.unread || ![...monthsOf.values()].some(l => l.length)) return void guide("区分の下の列を日付として読み取れません",
  `今の行の階層：${levelNames}。区分の次に、日付の列か日付の階層を追加します（年度と月だけでは、暦の年が決まりません）`);
if (found.blank) body.append("div").attr("class", "banner").text("日付が空白の行があります。全期間の合計には含まれ、月別には含まれません");

const segName = tree.children[0].column;
// 月初の日付の列なら列の名前と書式のまま、ほかは「2026年4月」と書く
const monthCol = found.asIs ? columnOf(found.column) : null, monthName = monthCol?.name ?? "月";
const monthText = t => monthCol ? ctx.format(t, monthCol.name) : d3.timeFormat("%Y年%-m月")(t);
const segments = tree.children;                    // 区分の節点（値は Power BI の小計）
// 保存した押し方は、実際に選択が残っているときだけ使う（開き直したときなど、選択が消えていれば「すべて」）
const chips = ctx.hasSelection() ? (Array.isArray(st.chips) ? st.chips : []).filter(k => segments.some(s => s.name === k)) : [];
const chosen = chips.length ? segments.filter(s => chips.includes(s.name)) : segments;
const kpiDef = name => KPIS.find(k => k.measure === name);
// 節点の組の値：1 つなら Power BI の値そのまま。複数なら足す（比は分子と分母を足してから割る）
const valueOf = (nodes, m) => {
  if (!nodes.length) return null;
  if (nodes.length === 1) return nodes[0].values[m] ?? null;
  const r = kpiDef(m)?.ratio, sum = k => nodes.some(n => n.values[k] != null) ? d3.sum(nodes, n => n.values[k]) : null;   // すべて空白なら空白（0 にしない）
  if (!r) return sum(m);
  const a = sum(r[0]), b = sum(r[1]);
  return a != null && b ? a / b : null;
};
// 月の並び（区分をまたいで同じ月をまとめる）と、期間
const allTimes = [...new Set(segments.flatMap(s => monthsOf.get(s).map(d => d.t)))].sort((a, b) => a - b);
const period = PERIODS.find(p => p.key === st.period) ?? PERIODS[PERIODS.length - 1];
const n = Math.min(period.n ?? allTimes.length, allTimes.length);
const inPeriod = new Set(allTimes.slice(-n));
const prevTimes = period.n && allTimes.length >= n * 2 ? new Set(allTimes.slice(-n * 2, -n)) : null;
const wholeRange = n === allTimes.length;
// 区分の組・期間の値。全期間でそのままなら Power BI の小計を使う
const nodesIn = (segs, times) => segs.flatMap(s => monthsOf.get(s).filter(d => times.has(d.t)).map(d => d.node));
const valueIn = (segs, m, times = inPeriod) => times === inPeriod && wholeRange ? valueOf(segs.length === segments.length ? [tree] : segs, m) : valueOf(nodesIn(segs, times), m);
const months = allTimes.map(t => { const nodes = nodesIn(chosen, new Set([t])); return { t: new Date(t), nodes, on: inPeriod.has(t), a: valueOf(nodes, ACTUAL), p: valueOf(nodes, PLAN) }; });
const periodText = wholeRange ? `${months.length}か月` : `直近${n}か月`;

// 値の書き方：金額は書式の単位（百万円など）、比は書式の % のまま。
// 単位は画面全体で 1 つ（KPI・推移・ランキング・明細で「1.09億」と「百万」が混ざらないように）。月の値から選び、合計もその単位で書く
const unit = ctx.unit(d3.max(months, d => Math.max(Math.abs(d.a ?? 0), Math.abs(d.p ?? 0))) || 1, { column: ACTUAL, decimals: 2 });
const show = (v, m) => v == null ? "—" : kpiDef(m)?.ratio ? ctx.format(v, m) : unit.label(v) + unit.text.replace(/^[万億千百]+/, "");
const showMonth = show;
const kRatio = KPIS.find(k => k.ratio);
// 良い・悪いは表示した桁で比べる（99.96% は 100.0% と出るので良い側）
const isGood = (v, m) => { const g = kpiDef(m)?.good; return g == null || v == null ? null : Math.round(v * 1000) / 1000 >= g; };
const toneColor = ok => ok == null || hc ? th.text : ok ? th.goodText : th.badText;
const badge = (parent, text, ok, arrow) => parent.append("span").attr("class", "badge")
  .style("color", toneColor(ok)).style("background", ok == null || hc ? mix(hc ? 0 : 0.06) : soft(ok ? th.goodText : th.badText))
  .text(`${arrow ?? ""}${text}`);

// ---- 上のバー：期間の切り替え・ビュー ----
const periodBar = parent => {
  const g = parent.append("div").attr("class", "seg").attr("role", "group").attr("aria-label", "期間");
  PERIODS.forEach(p => g.append("button").attr("aria-pressed", String(p.key === period.key)).text(p.label)
    .attr("title", p.n ? `直近${p.n}か月（前の${p.n}か月と比べる）` : "受け取ったすべての月")
    .on("click", () => { if (p.key !== period.key) ctx.save("period", p.key); }));
};
if (!phone) periodBar(top);
// ビューのメニュー（区分・期間・画面の組を保存して呼び出す）。Esc で閉じ、↑↓ で動く
const viewBtn = top.append("button").attr("class", "btn").attr("aria-haspopup", "menu").attr("aria-expanded", "false").attr("title", "ビュー")
  .html(ctx.html`${icon("star", 16)}${phone || mainW < 640 ? "" : "ビュー"}`);
const views = Array.isArray(st.views) ? st.views : [];
const menu = main.append("div").attr("class", "menu").attr("role", "menu").style("display", "none");
const items = () => menu.selectAll("button").nodes();
const setMenu = open => {
  menu.style("display", open ? null : "none");
  viewBtn.attr("aria-expanded", String(open));
  if (open) items()[0]?.focus(); else viewBtn.node().focus();
};
viewBtn.on("click", e => { e.stopPropagation(); setMenu(menu.style("display") === "none"); });
menu.on("keydown", e => {
  const list = items(), i = list.indexOf(document.activeElement);
  if (e.key === "Escape") { e.preventDefault(); setMenu(false); }
  if (e.key === "ArrowDown" || e.key === "ArrowUp") { e.preventDefault(); list[(i + (e.key === "ArrowDown" ? 1 : list.length - 1)) % list.length]?.focus(); }
});
const applyChips = next => next.length ? ctx.select(segments.filter(s => next.includes(s.name)).flatMap(s => s.rows)) : ctx.clearSelection();
views.forEach(v => menu.append("button").attr("class", "item").attr("role", "menuitem").html(ctx.html`${icon("star", 16)}${v.name}`)
  .on("click", () => { setMenu(false); ctx.save("chips", v.chips); ctx.save("page", v.page); ctx.save("period", v.period); applyChips(v.chips); }));
if (views.length) menu.append("hr");
menu.append("button").attr("class", "item").attr("role", "menuitem").text("今の表示を保存")
  .on("click", () => {
    setMenu(false);
    const name = `${PAGES.find(p => p.key === page).label}：${chips.length ? chips.join("・") : "すべて"}・${period.label}`;
    ctx.save("views", [...views.filter(v => v.name !== name), { name, chips, page, period: period.key }]);
  });
if (views.length) menu.append("button").attr("class", "item").attr("role", "menuitem").text("保存したビューを消す")
  .on("click", () => { setMenu(false); ctx.save("views", []); });

// 区分のボタン（どの画面でも上に出す。スマホは期間の切り替えもここ）
const bar = body.append("div").attr("class", "chips").attr("role", "group").attr("aria-label", segName);
if (phone) periodBar(bar);
else bar.append("span").style("color", th.muted).style("display", "flex").html(ctx.html`${icon("filter", 16)}`);
bar.append("button").attr("class", "chip").attr("aria-pressed", String(!chips.length)).text("すべて")
  .on("click", () => { ctx.save("chips", []); applyChips([]); });
segments.forEach(s => bar.append("button").attr("class", "chip").attr("aria-pressed", String(chips.includes(s.name)))
  .html(ctx.html`${chips.includes(s.name) ? "✓ " : ""}${s.name}`)
  .on("click", () => {
    const next = chips.includes(s.name) ? chips.filter(x => x !== s.name) : [...chips, s.name];
    ctx.save("chips", next);
    applyChips(next);
  }));

// ---- 部品 ----
const card = (parent, title, extra) => {
  const c = parent.append("div").attr("class", "card");
  const h = c.append("h3");
  h.append("span").attr("class", "name").text(title);
  if (extra) { h.append("span").attr("class", "spacer"); extra(h); }
  return c;
};
// KPI カード：値・前の期間との増減のバッジ・1 行の説明・小さな折れ線（期間の月を濃く）
const kpiCards = parent => {
  const box = parent.append("div").attr("class", "kpis");
  KPIS.forEach(k => {
    const v = valueIn(chosen, k.measure);
    const c = box.append("div").attr("class", "card kpi");
    const head = c.append("div").attr("class", "head");
    head.append("span").attr("class", "label").text(`${k.measure}${chips.length ? `（${chips.join("・")}）` : ""}`);
    if (prevTimes) {
      const pv = valueIn(chosen, k.measure, prevTimes), d = ctx.diff(v, pv, { column: k.measure });
      const up = (d.diff ?? 0) > 0, flat = !d.diff;
      // 増減の色は「良い向き」の KPI だけ（計画のように良し悪しの無い数は色なし）
      const ok = flat || !(k.vs || k.good != null) ? null : up;
      const text = k.ratio ? d.diffText : d.rateText;
      if (text && text !== "-") badge(head, text, ok, flat ? "→ " : up ? "↗ " : "↘ ").attr("title", `前の${n}か月と比べて`);
    }
    c.append("div").attr("class", "value").style("color", toneColor(isGood(v, k.measure))).text(show(v, k.measure));
    // 説明の行：相手と比べた一言（無ければ期間）
    let note = periodText;
    if (k.vs) {
      const p = valueIn(chosen, k.vs), d = ctx.diff(v, p, { column: k.measure });
      note = d.rate == null ? `${k.vs}なし` : `${k.vs}を ${d.rateText.replace(/^[+-]/, "")} ${d.rate >= 0 ? "上回る" : "下回る"}`;
    } else if (k.good != null && v != null) note = isGood(v, k.measure) ? `目標 ${ctx.format(k.good, k.measure)} を達成` : `目標 ${ctx.format(k.good, k.measure)} に届かない`;
    c.append("div").attr("class", "note").text(note).attr("title", note);
    const ys = months.map(m => valueOf(m.nodes, k.measure));
    if (months.length > 1 && ys.some(y => y != null)) {
      const sx = d3.scaleLinear().domain([0, months.length - 1]).range([1, 99]);
      const sy = d3.scaleLinear().domain(d3.extent(ys.filter(y => y != null))).nice().range([21, 3]);
      const line = d3.line().defined(y => y != null).x((_, i) => sx(i)).y(y => sy(y));
      const svg = c.append("svg").attr("viewBox", "0 0 100 24").attr("preserveAspectRatio", "none").style("width", "100%").style("height", "24px").style("display", "block").style("margin-top", "6px").attr("aria-hidden", "true");
      const first = months.findIndex(m => m.on);
      svg.append("path").attr("d", line(ys)).attr("fill", "none").attr("stroke", hc ? th.text : mix(0.3)).attr("stroke-width", 1.5).attr("vector-effect", "non-scaling-stroke");
      svg.append("path").attr("d", line(ys.map((y, i) => i >= first ? y : null))).attr("fill", "none").attr("stroke", accent).attr("stroke-width", 2).attr("vector-effect", "non-scaling-stroke");
    }
  });
};
const legend = h => {
  const l = h.append("span").attr("class", "legend");
  l.append("span").html(ctx.html`<svg width="10" height="10"><rect width="10" height="10" rx="2" fill="${accent}"/></svg>${ACTUAL}`);
  l.append("span").html(ctx.html`<svg width="16" height="10"><line x1="0" x2="16" y1="5" y2="5" stroke="${th.text}" stroke-width="2" stroke-dasharray="4 3"/></svg>${PLAN}`);
};
// 推移：実績の縦棒（期間の外は薄く）と計画の点線。マウスを乗せると月の値
const trendChart = (c, h) => {
  if (months.every(d => d.a == null)) return emptyState(c, "この期間のデータはありません", "期間か区分のボタンを変えてください");
  const holder = c.append("div").style("position", "relative").style("flex", "1").style("min-height", `${h}px`);
  const w = Math.max(160, holder.node().clientWidth), hh = Math.max(h, holder.node().clientHeight);
  const svg = holder.append("svg").attr("width", w).attr("height", hh).style("display", "block");
  const x = d3.scaleBand().domain(months.map(d => +d.t)).range([48, w - 4]).padding(0.3);
  const y = d3.scaleLinear().domain([0, d3.max(months, d => Math.max(d.a ?? 0, d.p ?? 0)) || 1]).nice(4).range([hh - 20, 6]);
  const yUnit = ctx.unit(y.domain()[1], { column: ACTUAL, fixed: unit.word || "なし" });
  y.ticks(4).forEach(t => {
    svg.append("line").attr("x1", 48).attr("x2", w - 4).attr("y1", y(t)).attr("y2", y(t)).attr("stroke", stroke).attr("stroke-opacity", hc ? 1 : 0.8);
    svg.append("text").attr("x", 42).attr("y", y(t) + 4).attr("text-anchor", "end").style("font", F.axis.css).attr("fill", th.muted).text(yUnit.label(t));
  });
  const first = months.find(d => d.on);
  if (!wholeRange && first) svg.append("rect").attr("x", x(+first.t) - x.step() * x.padding() / 2).attr("width", w - 4 - x(+first.t) + x.step() * x.padding() / 2)
    .attr("y", 0).attr("height", hh - 20).attr("fill", hc ? "none" : mix(0.035)).attr("stroke", hc ? th.text : "none").attr("stroke-dasharray", "2 2");
  const every = Math.ceil(months.length / Math.max(1, Math.floor(w / 44)));
  months.forEach((d, i) => {
    const g = svg.append("g");
    g.append("rect").attr("x", x(+d.t) - x.step() * x.padding() / 2).attr("width", x.step()).attr("y", 0).attr("height", hh - 20).attr("fill", "transparent");
    g.append("path").attr("d", ctx.barPath({ x: x(+d.t), y: y(d.a ?? 0), width: x.bandwidth(), height: y(0) - y(d.a ?? 0), corner: "round", end: "top" }))
      .attr("fill", d.on || hc ? accent : mix(0.25)).attr("fill-opacity", hc && !d.on ? 0.4 : 1);
    if (i % every === 0) svg.append("text").attr("x", x(+d.t) + x.bandwidth() / 2).attr("y", hh - 4).attr("text-anchor", "middle").style("font", F.axis.css).attr("fill", th.muted).text(d3.timeFormat("%-m月")(d.t));
    g.on("mousemove", e => {
      const r = kRatio ? valueOf(d.nodes, kRatio.measure) : null;
      showTip(e, ctx.html`<b>${monthText(d.t)}</b><br>${ACTUAL} ${showMonth(d.a, ACTUAL)}<br>${PLAN} ${showMonth(d.p, PLAN)}${kRatio ? ctx.html`<br><span style="color:${toneColor(isGood(r, kRatio.measure))}">${kRatio.measure} ${showMonth(r, kRatio.measure)}</span>` : ""}`);
    }).on("mouseleave", hideTip);
  });
  svg.append("path").attr("d", d3.line().defined(d => d.p != null).x(d => x(+d.t) + x.bandwidth() / 2).y(d => y(d.p))(months)).attr("fill", "none").attr("stroke", th.text).attr("stroke-width", 2).attr("stroke-dasharray", "4 3").attr("pointer-events", "none");
};
// ランキング：名前・細い棒（縦の線は計画）・値・計画比のバッジ。押すとその区分で絞り込む（もう一度押すと解除）
const ranking = (c, limit) => {
  const list = segments.map(s => ({ s, a: valueIn([s], ACTUAL), p: valueIn([s], PLAN), r: kRatio ? valueIn([s], kRatio.measure) : null }))
    .filter(d => d.a != null).sort((x, y) => y.a - x.a);
  if (!list.length) return emptyState(c, "この期間のデータはありません", "期間を変えてください");
  const max = d3.max(list, d => Math.max(d.a, d.p ?? 0)) || 1;
  // 単位は画面と同じ。狭い列なので、単位で割って 100 以上なら小数なし・10 以上なら 1 桁にして名前の幅を残す
  const big = max / unit.divisor, ru = ctx.unit(max, { column: ACTUAL, fixed: unit.word || "なし", decimals: big >= 100 ? 0 : big >= 10 ? 1 : 2 });
  const rankShow = v => ru.label(v) + ru.text.replace(/^[万億千百]+/, "");
  const box = c.append("div").attr("class", "rank");
  const showAll = st.rankAll === true;
  list.slice(0, showAll ? list.length : limit).forEach((d, i) => {
    const on = chips.includes(d.s.name);
    const b = box.append("button").attr("aria-pressed", String(on)).attr("title", `${d.s.name}で絞り込む`)
      .on("click", () => { const next = on && chips.length === 1 ? [] : [d.s.name]; ctx.save("chips", next); applyChips(next); })
      .on("mousemove", e => showTip(e, ctx.html`<b>${d.s.name}</b>（${periodText}）<br>${ACTUAL} ${show(d.a, ACTUAL)}<br>${PLAN} ${show(d.p, PLAN)}`))
      .on("mouseleave", hideTip);
    b.append("span").attr("class", "no").text(i + 1);
    b.append("span").attr("class", "nm").text(d.s.name);
    const v = b.append("span").attr("class", "v").style("display", "flex").style("gap", "6px").style("align-items", "center");
    v.append("span").text(rankShow(d.a));
    if (kRatio && d.r != null) badge(v, ctx.format(d.r, kRatio.measure), isGood(d.r, kRatio.measure));
    const tr = b.append("span").attr("class", "track");
    tr.append("span").attr("class", "fill").style("width", `${(d.a / max) * 100}%`).style("opacity", !chips.length || on ? 1 : 0.4);
    if (d.p != null) tr.append("span").attr("class", "mark").style("left", `calc(${(d.p / max) * 100}% - 1px)`);
  });
  if (list.length > limit) c.append("button").attr("class", "link").text(showAll ? "上位だけ表示" : `すべて表示（${list.length}）`)
    .on("click", () => ctx.save("rankAll", !showAll));
};
// 明細：タブで月別・区分別。状況のバッジ（達成・未達）。最後に合計
const detail = c => {
  const tab = st.tab === "seg" ? "seg" : "month";
  const tabs = c.select("h3").append("span").attr("class", "seg").attr("role", "tablist");
  [["month", "月別"], ["seg", `${segName}別`]].forEach(([k, label]) => tabs.append("button").attr("role", "tab").attr("aria-selected", String(k === tab)).attr("aria-pressed", String(k === tab)).text(label)
    .on("click", () => { if (k !== tab) ctx.save("tab", k); }));
  const cols = [ACTUAL, PLAN, ...(kRatio ? [kRatio.measure] : [])];
  const lines = tab === "month"
    ? months.filter(d => d.on).map(d => ({ name: monthText(d.t), nodes: d.nodes }))
    : chosen.map(s => ({ name: s.name, nodes: wholeRange ? [s] : nodesIn([s], inPeriod) }));
  if (!lines.some(l => l.nodes.length)) return emptyState(c, "この期間のデータはありません", "期間か区分のボタンを変えてください");
  const u = tab === "month" ? showMonth : show;
  const status = v => { const ok = isGood(v, kRatio?.measure); return ok == null ? "" : ctx.html`<span class="badge" style="color:${toneColor(ok)};background:${hc ? th.background : soft(ok ? th.goodText : th.badText)}">${ok ? "達成" : "未達"}</span>`; };
  const cell = (v, m) => ctx.html`<td style="color:${toneColor(isGood(v, m))}">${u(v, m)}</td>`;
  const total = valueIn(chosen, ACTUAL), totalR = kRatio ? valueIn(chosen, kRatio.measure) : null;
  c.append("div").attr("class", "tbl").html(ctx.html`<table><thead><tr><th>${tab === "month" ? monthName : segName}</th>${cols.map(m => ctx.html`<th>${m}</th>`)}${kRatio ? ctx.html`<th>状況</th>` : ""}</tr></thead><tbody>${
    lines.map(l => ctx.html`<tr><td>${l.name}</td>${cols.map(m => cell(valueOf(l.nodes, m), m))}${kRatio ? ctx.html`<td>${status(valueOf(l.nodes, kRatio.measure))}</td>` : ""}</tr>`)
  }<tr class="total"><td>合計</td>${cols.map(m => cell(m === ACTUAL ? total : valueIn(chosen, m), m))}${kRatio ? ctx.html`<td>${status(totalR)}</td>` : ""}</tr></tbody></table>`);
};

// ---- 画面ごとの中身 ----
const trendTitle = `${ACTUAL}と${PLAN}の推移`;
if (page === "home") {
  kpiCards(body);
  if (phone) ranking(card(body, `${segName}のランキング`), TOP);
  else {
    trendChart(card(body, trendTitle, legend), 160);
    const row = body.append("div").attr("class", "row2");
    detail(card(row, "明細").style("max-height", "320px"));
    ranking(card(row, `${segName}のランキング`), TOP);
  }
} else if (page === "trend") {
  trendChart(card(body, trendTitle, legend).style("flex", "1"), 200);
} else if (page === "rank") {
  ranking(card(body, `${segName}のランキング（${ACTUAL}・縦の線は${PLAN}）`), segments.length);
} else {
  detail(card(body, "明細").style("flex", "1").style("min-height", "0"));
}
```

## 予実の損益

必要なフィールド：並び順 ＋ 科目 ＋ 区分（収益・費用）＋ 数値（計画・実績の順に 2 つ）

```js
// 予実の損益（テンプレート）：左に予実表（計画・実績・差・比、差は良い・悪いの色と棒）、右に計画の営業利益から実績へ動いた分の
// ウォーターフォール（科目ごとの差が利益をどれだけ押し上げ・押し下げたか）。上の「見通し」で売上・費用を ±% 動かすと、
// 実績を見通しに置き換えて組み直す（ビジュアルの中だけの試算。データは変わらない）。科目の行を押すと、ほかのビジュアルも絞り込む。
// 列：並び順（数の列。任意）、科目、区分（「収益」か「費用」）、数値を 計画・実績 の順に 2 つ
const REVENUE = "収益";       // 区分の値のうち、利益に足す側。それ以外は費用として引く
const RESULT = "営業利益";    // ウォーターフォールの両端の名前
// 見出しの名前：暗黙の集計の「計画 の合計」は「計画」と書く
const nameOf = c => c.name.replace(/ の(合計|平均|最小値|最大値)$/, "").replace(/^(Sum|Average|Min|Max) of /, "");
// 列の見分け：数の列は既定で「合計」になり、並び順もメジャーとして届く（「並び順 の合計」）。追加した順だけで選ぶと並び順を計画と取り違えるので、
// 名前と「集計しない」かどうかで並び順を外し、計画・実績も名前で分かれば名前で選ぶ。決められないときは描かずに知らせる
const numbers = ctx.data.columns.filter(c => c.type === "number");
const isOrder = c => /(順|順序|順番|番号|コード|ソート|sort|order|index|code|no\.?)$/i.test(nameOf(c));
const measures = numbers.filter(c => c.isMeasure && !isOrder(c));
const amounts = measures.length >= 2 ? measures : numbers.filter(c => !isOrder(c));
const ORDER = numbers.find(isOrder) ?? numbers.find(c => !amounts.includes(c));
const named = re => { const hit = amounts.filter(c => re.test(nameOf(c)) && !/[比率差%]/.test(nameOf(c))); return hit.length === 1 ? hit[0] : null; };
let planC = named(/計画|予算|目標|plan|budget|target/i), actC = named(/実績|actual/i);
if (amounts.length === 2 && !(planC && actC)) {
  // 片方だけ名前で分かれば残りがもう片方。どちらも分からなければ 計画・実績 の順
  if (planC || actC) { planC ??= amounts.find(c => c !== actC); actC ??= amounts.find(c => c !== planC); } else [planC, actC] = amounts;
}
const texts = ctx.data.columns.filter(c => !c.isMeasure && c.type !== "number");
if (texts.length < 2 || amounts.length < 2) return ctx.message("科目・区分（収益か費用）の列と、数値を 計画・実績 の順に 2 つ追加してください（並び順の列もあれば追加）");
if (!planC || !actC || planC === actC) return ctx.message(`計画と実績の列を判別できません（数値：${amounts.map(nameOf).join("・")}）。数値は計画・実績の 2 つだけにするか、名前に「計画」「実績」を付けてください`);
// 区分は「収益」（無ければ「費用」）の値がある列。科目より先に追加しても取り違えない
const has = (c, v) => ctx.data.rows.some(r => r[c.name] === v);
const kind = [...texts].reverse().find(c => has(c, REVENUE)) ?? texts.find(c => has(c, "費用"));
if (ctx.data.rows.length && !kind) return ctx.message(`区分の列に「${REVENUE}」がありません。売上などの科目の区分を「${REVENUE}」にするか、コードの先頭の REVENUE を区分の値に合わせてください`);
if (!kind) return ctx.message("データがありません");
const acc = texts.find(c => c !== kind);
const planName = nameOf(planC);
const th = ctx.theme, F = ctx.fonts, hc = ctx.highContrast;
// 並び順の列があればその順、無ければ受け取った順（Power BI は名前の順で渡すので、並び順の列を追加する）
const rows = ORDER ? [...ctx.data.rows].sort((a, b) => (a[ORDER.name] ?? 0) - (b[ORDER.name] ?? 0)) : ctx.data.rows;
const sign = r => r[kind.name] === REVENUE ? 1 : -1;
const st = ctx.state;
st.rev ??= 0; st.cost ??= 0;

const draw = () => {
  d3.select(ctx.el).selectAll("*").remove();
  const whatIf = st.rev !== 0 || st.cost !== 0;
  const actual = r => (r[actC.name] ?? 0) * (1 + (sign(r) > 0 ? st.rev : st.cost) / 100);
  // 表の単位は列ごとに 1 回だけ決める（差も同じ単位で書き、行ごとに百万・億が混ざらないように）
  const unit = ctx.unit(d3.max(rows, r => Math.max(Math.abs(r[planC.name] ?? 0), Math.abs(actual(r)))) || 1, { column: actC.name });
  const lines = rows.map(r => {
    const p = r[planC.name] ?? 0, a = actual(r);
    return { r, name: ctx.format(r[acc.name], acc.name), p, a, effect: sign(r) * (a - p), d: ctx.diff(a, p, { column: actC.name, unit, better: sign(r) > 0 ? undefined : "lower" }) };
  });
  const profitP = d3.sum(lines, l => sign(l.r) * l.p), profitA = d3.sum(lines, l => sign(l.r) * l.a);
  const actLabel = whatIf ? "見通し" : nameOf(actC);
  const shadow = hc ? "none" : "0 0 2px rgba(0,0,0,.12),0 2px 4px rgba(0,0,0,.14)";
  const app = d3.select(ctx.el).append("div").style("position", "absolute").style("inset", "0").style("display", "flex").style("flex-direction", "column")
    .style("gap", "8px").style("forced-color-adjust", "none") // Windows のハイコントラストで差の棒（背景の色）が消えないように
    .style("font", F.label.css).style("color", th.text).style("color-scheme", d3.hsl(th.background).l < 0.5 ? "dark" : "light");
  app.on("click", e => e.preventDefault()); // スライダーなどのクリックで選択が外れないように

  // 上：題名と見通しのスライダー
  const top = app.append("div").style("display", "flex").style("align-items", "center").style("gap", "16px").style("flex-wrap", "wrap").style("flex", "none");
  top.append("div").style("font-size", "14px").style("font-weight", 600).text(`${RESULT}の予実`);
  top.append("div").style("color", th.muted).text(unit.text ? `(${unit.text})` : "");
  top.append("div").style("flex", "1");
  const slider = (key, label) => {
    const g = top.append("label").style("display", "flex").style("align-items", "center").style("gap", "6px").style("white-space", "nowrap");
    g.append("span").style("color", th.muted).text(`${label}の見通し`);
    const out = g.append("span").style("min-width", "44px").style("text-align", "right").style("font-weight", 600);
    const show = v => out.text(`${v > 0 ? "+" : ""}${v}%`);
    show(st[key]);
    g.insert("input", "span:last-child").attr("type", "range").attr("min", -20).attr("max", 20).attr("step", 1).property("value", st[key])
      .attr("aria-label", `${label}の見通し（%）`).style("width", ctx.width >= 700 ? "96px" : "64px").style("accent-color", hc ? th.text : ctx.color(0))
      .on("input", e => show(+e.target.value)).on("change", e => { st[key] = +e.target.value; draw(); });
  };
  slider("rev", "売上");
  slider("cost", "費用");
  if (whatIf) top.append("button").text("元に戻す").style("font", "inherit").style("color", th.text).style("background", "transparent")
    .style("border", `1px solid ${th.line}`).style("border-radius", "4px").style("padding", "1px 8px").style("cursor", "pointer")
    .on("click", () => { st.rev = 0; st.cost = 0; draw(); });

  // KPI の帯：売上・営業利益・営業利益率（計画との差をバッジで。良い向きは緑、悪い向きは赤）
  const revP = d3.sum(lines.filter(l => sign(l.r) > 0), l => l.p), revA = d3.sum(lines.filter(l => sign(l.r) > 0), l => l.a);
  const kpis = app.append("div").style("display", "grid").style("gap", "12px").style("flex", "none")
    .style("grid-template-columns", `repeat(${ctx.width >= 480 ? 3 : 1},minmax(0,1fr))`);
  const margin = (num, den) => den ? num / den : null;
  [
    { label: `売上（${actLabel}）`, a: revA, p: revP },
    { label: `${RESULT}（${actLabel}）`, a: profitA, p: profitP },
    { label: `${RESULT}率`, a: margin(profitA, revA), p: margin(profitP, revP), rate: true },
  ].forEach(k => {
    const c = kpis.append("div").style("background", th.background).style("border-radius", "8px").style("box-shadow", shadow)
      .style("border", hc ? `1px solid ${th.text}` : "0").style("padding", ctx.width >= 480 ? "8px 12px" : "4px 12px").style("min-width", "0")
      .style("display", "flex").style("align-items", "baseline").style("gap", "8px").style("flex-wrap", "wrap");
    c.append("div").style("color", th.muted).style("width", "100%").style("white-space", "nowrap").style("overflow", "hidden").style("text-overflow", "ellipsis").text(k.label);
    const pct = v => v == null ? "—" : `${(v * 100).toFixed(1)}%`;
    c.append("div").style("font-size", ctx.width >= 480 ? "22px" : "16px").style("font-weight", 600).style("white-space", "nowrap").text(k.rate ? pct(k.a) : unit.label(k.a) + unit.text.replace(/^[万億千百]+/, ""));
    // 率は pt、金額は差と比。色は利益が増える向きが良い
    const d = k.rate ? null : ctx.diff(k.a, k.p, { column: actC.name, unit });
    const delta = k.rate ? (k.a == null || k.p == null ? null : (k.a - k.p) * 100) : null;
    const text = k.rate ? (delta == null ? "" : `${delta >= 0 ? "+" : ""}${delta.toFixed(1)}pt`) : `${d.diffText}（${d.ratioText}）`;
    const ok = k.rate ? (delta == null || Math.abs(delta) < 0.05 ? null : delta > 0) : d.tone == null ? null : d.tone === "good";
    const col = ok == null || hc ? th.text : ok ? th.goodText : th.badText;
    if (text) c.append("span").style("font-size", "12px").style("font-weight", 600).style("padding", "1px 8px").style("border-radius", "10px").style("white-space", "nowrap")
      .style("color", col).style("border", hc ? `1px solid ${th.text}` : "0")
      .style("background", ok == null || hc ? "transparent" : d3.interpolateRgb(th.background, col)(0.14)).text(`${planName}比 ${text}`);
  });

  const body = app.append("div").style("flex", "1").style("min-height", "0").style("display", "grid").style("gap", "12px")
    .style("grid-template-columns", ctx.width >= 760 ? "minmax(0,1.1fr) minmax(0,1fr)" : "1fr");
  const card = () => body.append("div").style("background", th.background).style("border-radius", "8px").style("box-shadow", shadow)
    .style("border", hc ? `1px solid ${th.text}` : "0").style("padding", "8px 12px").style("min-height", "0").style("overflow", "auto");

  // 左：予実表（差の列に小さい棒。棒の長さは全科目で同じ尺度）
  const tbl = card().append("table").style("border-collapse", "collapse").style("width", "100%");
  const cell = (tr, text, opt = {}) => tr.append(opt.head ? "th" : "td").text(text).style("padding", "5px 6px").style("white-space", "nowrap")
    .style("text-align", opt.left ? "left" : "right").style("border-bottom", `1px solid ${opt.strong ? th.text : th.line}`)
    .style("font-weight", opt.head || opt.strong ? 600 : null).style("color", opt.color ?? (opt.head ? th.muted : null));
  const hr = tbl.append("tr");
  [acc.name, planName, actLabel, "差", "比"].forEach((t, i) => cell(hr, t, { head: true, left: i === 0 }));
  // 差の棒：右に伸びれば実績が計画より多い。色は利益への影響（費用が増えれば赤）
  cell(hr, "差（利益への影響）", { head: true }).style("width", "30%").style("text-align", "center");
  const maxDiff = d3.max(lines, l => Math.abs(l.a - l.p)) || 1;
  lines.forEach(l => {
    const tr = tbl.append("tr").style("cursor", "pointer").style("opacity", ctx.isSelected(l.r) ? 1 : 0.4)
      .on("click", e => ctx.select(l.r, e)).on("contextmenu", e => ctx.contextMenu(l.r, e))
      .on("mousemove", e => ctx.tooltip(l.r, e)).on("mouseleave", () => ctx.hideTooltip());
    ctx.keyboard(tr, l.r, `${l.name} ${planName} ${unit.label(l.p)}、${actLabel} ${unit.label(l.a)}、差 ${l.d.diffText}`);
    cell(tr, l.name, { left: true });
    cell(tr, unit.format(l.p));
    cell(tr, unit.format(l.a));
    cell(tr, l.d.diffText.replace(unit.word, ""), { color: l.d.color });
    cell(tr, l.d.ratioText, { color: th.muted });
    const w = Math.abs(l.a - l.p) / maxDiff * 50;
    const bar = tr.append("td").style("border-bottom", `1px solid ${th.line}`).append("div").style("position", "relative").style("height", "10px");
    bar.append("div").style("position", "absolute").style("left", "50%").style("top", "-3px").style("bottom", "-3px").style("border-left", `1px solid ${th.muted}`);
    bar.append("div").style("position", "absolute").style("top", "0").style("height", "10px").style("width", `${w}%`)
      .style(l.a >= l.p ? "left" : "right", "50%").style("background", hc ? (l.effect >= 0 ? th.text : th.background) : l.effect >= 0 ? th.good : th.bad).style("border-radius", "2px")
      .style("border", hc && l.effect < 0 ? `1px dashed ${th.text}` : null).style("box-sizing", "border-box"); // ハイコントラストは利益を減らす差を破線の枠（ウォーターフォールと同じ）
  });
  const dP = ctx.diff(profitA, profitP, { column: actC.name, unit });
  const tot = tbl.append("tr");
  cell(tot, RESULT, { left: true, strong: true });
  cell(tot, unit.format(profitP), { strong: true });
  cell(tot, unit.format(profitA), { strong: true });
  cell(tot, dP.diffText.replace(unit.word, ""), { strong: true, color: dP.color });
  cell(tot, dP.ratioText, { strong: true, color: th.muted });
  tot.append("td").style("border-bottom", `1px solid ${th.text}`);

  // 右：計画の営業利益 → 科目ごとの差の影響 → 実績（見通し）の営業利益
  const wf = card().style("position", "relative").style("overflow", "hidden"); // ハイコントラストの枠の 1px でスクロールバーが出ないように
  wf.append("div").style("font-weight", 600).style("margin-bottom", "4px").text(`${RESULT}の差の内訳`);
  const box = wf.node().getBoundingClientRect();
  const W = Math.max(200, box.width - 24), H = Math.max(140, box.height - 40);
  const bars = [{ name: planName, from: 0, to: profitP, total: true }];
  // 傾けた名前が重ならない棒の数（間隔 × sin35° が字の高さ以上）。科目が多くて入らなければ、影響の大きい科目だけを棒にし、残りは「その他」1 本にまとめる（合計は変わらない）
  const moved = lines.filter(l => Math.round(l.effect) !== 0);
  const room = Math.max(4, Math.floor((W - 60) / (F.axis.size * 1.1 / Math.sin(35 * Math.PI / 180)))) - 2; // 60px は縦軸の分、2 本は両端の合計
  const big = moved.length <= room ? moved : [...moved].sort((a, b) => Math.abs(b.effect) - Math.abs(a.effect)).slice(0, room - 1);
  const shown = moved.filter(l => big.includes(l)), rest = moved.filter(l => !big.includes(l)); // 並びは表と同じ
  let run = profitP;
  shown.forEach(l => { bars.push({ name: l.name, from: run, to: run + l.effect, r: l.r }); run += l.effect; });
  if (rest.length) {
    bars.push({ name: "その他", full: `その他（${rest.length} 科目）`, from: run, to: run + d3.sum(rest, l => l.effect), r: rest.map(l => l.r) });
    wf.select("div").append("span").style("font-weight", 400).style("color", th.muted).style("margin-left", "8px").text(`影響の大きい ${shown.length} 科目と、その他 ${rest.length} 科目`);
  }
  bars.push({ name: actLabel, from: 0, to: profitA, total: true });
  const va = ctx.valueAxis({ min: d3.min(bars, b => Math.min(b.from, b.to)), max: d3.max(bars, b => Math.max(b.from, b.to)), length: H - 48 - 26, size: F.axis.size, column: actC.name });
  const left = va.width + 10, bottom = H - 48;
  const svg = wf.append("svg").attr("width", W).attr("height", H).style("display", "block");
  const xs = d3.scaleBand().domain(bars.map((_, i) => i)).range([left, W - 4]).padding(0.3);
  const ys = d3.scaleLinear().domain(va.domain).range([bottom, 26]); // 上の 26px は単位の字の分
  va.ticks.forEach((t, k) => {
    svg.append("line").attr("x1", left).attr("x2", W - 4).attr("y1", ys(t)).attr("y2", ys(t)).attr("stroke", th.line).attr("stroke-dasharray", t === 0 ? null : "1 3");
    svg.append("text").attr("x", left - 6).attr("y", ys(t)).attr("dy", "0.32em").attr("text-anchor", "end").style("font", F.axis.css).attr("fill", F.axis.color).text(va.labels[k]);
  });
  const fillOf = b => b.total ? (hc ? th.text : ctx.color(RESULT)) : (hc ? th.background : b.to >= b.from ? th.good : th.bad);
  bars.forEach((b, i) => {
    const y0 = ys(Math.max(b.from, b.to)), h = Math.max(1, Math.abs(ys(b.from) - ys(b.to)));
    const rect = svg.append("rect").attr("x", xs(i)).attr("y", y0).attr("width", xs.bandwidth()).attr("height", h).attr("fill", fillOf(b))
      .attr("stroke", hc ? th.text : null).attr("stroke-dasharray", hc && !b.total && b.to < b.from ? "3 2" : null)
      .attr("opacity", !b.r || ctx.isSelected(b.r) ? 1 : 0.4);
    if (b.r) rect.style("cursor", "pointer").on("click", e => ctx.select(b.r, e)).on("mousemove", e => ctx.tooltip(b.r, e)).on("mouseleave", () => ctx.hideTooltip())
      .call(sel => ctx.keyboard(sel, b.r, `${b.full ?? b.name} ${b.to >= b.from ? "+" : ""}${unit.label(b.to - b.from)}`));
    if (b.full) rect.append("title").text(`${b.full} ${b.to >= b.from ? "+" : ""}${unit.label(b.to - b.from)}`); // 複数の行なので、行のツールヒントの代わり
    if (i < bars.length - 1) svg.append("line").attr("x1", xs(i) + xs.bandwidth()).attr("x2", xs(i + 1)).attr("y1", ys(b.to)).attr("y2", ys(b.to))
      .attr("stroke", th.muted).attr("stroke-dasharray", "2 2");
    const v = b.total ? va.unit.format(b.to) : `${b.to >= b.from ? "+" : ""}${va.unit.format(b.to - b.from)}`;
    if (ctx.text.width(v, F.label.size) <= xs.step() + 4) svg.append("text").attr("x", xs(i) + xs.bandwidth() / 2).attr("y", y0 - 4).attr("text-anchor", "middle")
      .style("font", F.label.css).attr("font-weight", b.total ? 600 : null).attr("fill", hc ? th.text : b.total ? th.text : b.to >= b.from ? th.goodText : th.badText).text(v);
    // 項目名は 45° に傾けて「…」で切る
    svg.append("text").attr("transform", `translate(${xs(i) + xs.bandwidth() / 2},${bottom + 10}) rotate(-35)`).attr("text-anchor", "end")
      .style("font", F.axis.css).attr("fill", F.axis.color).attr("font-weight", b.total ? 600 : null).text(ctx.text.fit(b.name, 56, F.axis.size));
  });
  if (va.unitText) svg.append("text").attr("x", 0).attr("y", 8).style("font", F.axis.css).attr("fill", F.axis.color).text(va.unitText);
};
draw();
```

## 現場の監視

必要なフィールド：対象（ラインなど）＋ 日時 ＋ 数値 1 つ（稼働率など）

```js
// 現場の監視（テンプレート。監視の画面の作法：暗い背景・しきい値で色が変わる数字・密な時系列・しきい値を外れた一覧）：
// 製造のライン、コールセンターの窓口、サーバーなど、対象ごとの今の値と異常を 1 画面で見る。
// 列：対象（文字の列）、日時（日付の列。1 時間ごとなど）、数値 1 つ（稼働率・サービス レベルなど）
// 数字のパネルと一覧を押すと、その対象・時間でほかのビジュアルも絞り込む。期間の切り替えはこのビジュアルの中だけに効く。
// 自動で更新はしない（データの更新は Power BI のモデルの更新か、DirectQuery のページの自動更新に従う）。

// ---- 設定 ----
const TITLE = "ラインの稼働の監視";
const WARN = 0.85, ALERT = 0.7;     // しきい値（注意・異常）
const BETTER = "higher";            // "higher"：高いほど良い（稼働率）、"lower"：低いほど良い（待ち時間・不良率）
const RANGES = [{ key: "24", label: "24時間", hours: 24 }, { key: "72", label: "3日", hours: 72 }, { key: "all", label: "すべて" }];

const objC = ctx.data.columns.find(c => !c.isMeasure && c.type !== "date"), timeC = ctx.data.columns.find(c => !c.isMeasure && c.type === "date");
const [valC, ...others] = ctx.data.columns.filter(c => c.isMeasure);
if (!objC || !timeC || !valC) return ctx.message("対象（文字の列）・日時（日付の階層でなく日付そのもの）・数値を 1 つ追加してください");
// 数の列は既定で「合計」になる（ライン番号なども数値として届く）。どれを監視するか決められないので、先頭を黙って選ばない
if (others.length) return ctx.message(`数値は 1 つだけにしてください（今：${[valC, ...others].map(c => c.name).join("・")}）。番号などの数の列は、外すか「集計しない」にしてください`);
const opt = ctx.params({ 暗い背景: { type: "toggle", default: true } });
const hc = ctx.highContrast, th = ctx.theme, F = ctx.fonts, st = ctx.state;
const dark = opt.暗い背景 && !hc;
// 色：暗い背景は監視の画面でよく使う配色。明るい背景はレポートのテーマ。状態の色は文字にも使える濃さ
const C = hc ? { bg: th.background, panel: th.background, text: th.text, muted: th.text, grid: th.text, ok: th.text, warn: th.text, alert: th.text }
  : dark ? { bg: "#111217", panel: "#181b1f", text: "#d8d9e0", muted: "#8e8e9b", grid: "#2c3235", ok: "#73bf69", warn: "#f2cc0c", alert: "#ff5c6c" }
  : { bg: d3.interpolateRgb(th.background, th.text)(0.04), panel: th.background, text: th.text, muted: th.muted, grid: th.line, ok: th.goodText, warn: "#8a6a00", alert: th.badText };
const stateOf = v => v == null ? null : (BETTER === "higher" ? v < ALERT : v > ALERT) ? "alert" : (BETTER === "higher" ? v < WARN : v > WARN) ? "warn" : "ok";
const STATE_TEXT = { ok: "正常", warn: "注意", alert: "異常" };
const fmt = v => v == null ? "—" : ctx.format(v, valC.name);
const timeText = t => d3.timeFormat("%-m/%-d %H:%M")(t);

// ---- データ：対象ごとに時刻の順 ----
const rows = ctx.data.rows.filter(r => r[timeC.name] instanceof Date && r[objC.name] != null);
if (!rows.length) return ctx.message("データがありません");
const last = d3.max(rows, r => +r[timeC.name]);
const range = RANGES.find(x => x.key === st.range) ?? RANGES[0];
const from = range.hours ? last - range.hours * 3_600_000 : -Infinity;
const objects = d3.groups(rows, r => r[objC.name]).map(([name, list]) => {
  const all = list.sort((a, b) => a[timeC.name] - b[timeC.name]);
  const shown = all.filter(r => +r[timeC.name] > from);
  const latest = all[all.length - 1];
  return { name, label: ctx.format(name, objC.name), all, shown, latest, v: latest[valC.name], state: stateOf(latest[valC.name]), avg: d3.mean(shown, r => r[valC.name]) };
}).sort((a, b) => ["alert", "warn", "ok"].indexOf(a.state) - ["alert", "warn", "ok"].indexOf(b.state) || d3.ascending(a.label, b.label));
// しきい値を外れた続きの時間（注意・異常）を 1 件にまとめる。新しい順
const episodes = objects.flatMap(o => {
  const out = [];
  let cur = null;
  o.shown.forEach(r => {
    const s = stateOf(r[valC.name]);
    if (s === "ok" || s == null) { cur = null; return; }
    if (!cur) out.push(cur = { o, rows: [], state: s });
    cur.rows.push(r);
    if (s === "alert") cur.state = "alert";
  });
  return out.map(e => ({ ...e, start: e.rows[0][timeC.name], end: e.rows[e.rows.length - 1][timeC.name], worst: (BETTER === "higher" ? d3.min : d3.max)(e.rows, r => r[valC.name]), open: +e.rows[e.rows.length - 1][timeC.name] === +o.latest[timeC.name] }));
}).sort((a, b) => b.end - a.end);

// ---- 骨組み ----
const W = ctx.width, phone = W < 480;
const font = `"Segoe UI", ${F.label.family}`;
const css = `
.m-mon{position:absolute;inset:0;forced-color-adjust:none;display:flex;flex-direction:column;gap:8px;padding:8px;box-sizing:border-box;background:${C.bg};color:${C.text};font-family:${font};font-size:13px;overflow:auto}
.m-bar{display:flex;align-items:center;gap:10px;flex:none;flex-wrap:wrap}
.m-ttl{font-size:15px;font-weight:600;white-space:nowrap}
.m-sum{display:flex;gap:6px}
.m-pill{display:inline-flex;align-items:center;gap:4px;height:20px;padding:0 8px;border-radius:10px;font-size:12px;font-weight:600;white-space:nowrap;border:1px solid currentColor}
.m-mut{color:${C.muted};white-space:nowrap}
.m-sp{flex:1}
.m-seg{display:flex;border:1px solid ${C.grid};border-radius:4px;overflow:hidden}
.m-seg button{height:26px;padding:0 10px;border:0;background:none;color:${C.text};font:inherit;font-size:12px;cursor:pointer}
.m-seg button+button{border-left:1px solid ${C.grid}}
.m-seg button[aria-pressed=true]{background:${hc ? th.text : dark ? "#2c3235" : d3.interpolateRgb(th.background, th.text)(0.1)};color:${hc ? th.background : C.text};font-weight:600}
button:focus-visible{outline:2px solid ${C.text};outline-offset:-2px}
.m-stats{display:grid;grid-template-columns:repeat(${phone ? 2 : Math.min(objects.length, Math.max(2, Math.floor(W / 170)))},minmax(0,1fr));gap:8px;flex:none}
.m-stat{position:relative;border-radius:4px;padding:8px 10px;border:0;text-align:left;font:inherit;color:${C.text};cursor:pointer;min-width:0;overflow:hidden}
.m-stat .m-nm{display:flex;justify-content:space-between;gap:6px;font-size:12px}
.m-stat .m-nm span:first-child{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.m-stat .m-val{font-size:${phone ? 24 : 28}px;font-weight:600;line-height:1.15;font-variant-numeric:tabular-nums}
.m-stat .m-sub{font-size:11px;color:${C.muted}}
.m-stat svg{display:block;width:100%;height:22px;margin-top:2px}
.m-grid{${W >= 760 ? "display:grid;grid-template-columns:minmax(0,1fr) 260px;flex:1;min-height:200px" : "display:flex;flex-direction:column;flex:none"};gap:8px}
.m-panel{background:${C.panel};border-radius:4px;border:1px solid ${hc ? th.text : dark ? "#22252b" : "transparent"};box-shadow:${dark || hc ? "none" : "0 0 2px rgba(0,0,0,.12),0 1px 2px rgba(0,0,0,.14)"};padding:8px 10px;display:flex;flex-direction:column;min-height:0;min-width:0}
.m-panel h4{margin:0 0 6px;font-size:13px;font-weight:600;display:flex;gap:8px;align-items:center;white-space:nowrap;overflow:hidden}
.m-panel h4 .m-mut{overflow:hidden;text-overflow:ellipsis}
.m-list{overflow:auto;flex:1;display:flex;flex-direction:column;gap:2px}
.m-ev{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:2px 8px;align-items:center;padding:6px 6px;border:0;border-left:3px solid;border-radius:2px;background:none;color:${C.text};font:inherit;font-size:12px;text-align:left;cursor:pointer}
.m-ev:hover,.m-stat:hover{filter:brightness(${dark ? 1.15 : 0.97})}
.m-ev .m-t{grid-column:2 / 4;color:${C.muted}}
.m-tip{position:absolute;pointer-events:none;background:${dark ? "#22252b" : C.panel};color:${C.text};border:1px solid ${C.grid};border-radius:4px;padding:6px 8px;font-size:12px;z-index:3;white-space:nowrap}
.m-empty{color:${C.muted};padding:12px 4px}
`;
const root = d3.select(ctx.el).append("div").attr("class", "m-mon");
root.on("click", e => e.preventDefault());  // 枠の中のクリックで選択が外れないように
root.append("style").text(css);
const colorOf = s => s ? C[s] : C.muted;
const tint = s => hc ? th.background : d3.interpolateRgb(C.panel, colorOf(s))(dark ? 0.22 : 0.12);

// 上のバー：題名・状態の件数・最終の時刻・期間
const bar = root.append("div").attr("class", "m-bar");
bar.append("div").attr("class", "m-ttl").text(TITLE);
const sum = bar.append("div").attr("class", "m-sum");
["alert", "warn", "ok"].forEach(s => {
  const n = objects.filter(o => o.state === s).length;
  if (n || s === "ok") sum.append("span").attr("class", "m-pill").style("color", colorOf(s)).text(`${STATE_TEXT[s]} ${n}`);
});
bar.append("div").attr("class", "m-sp");
if (!phone) bar.append("div").attr("class", "m-mut").text(`最終 ${timeText(new Date(last))}`);
const seg = bar.append("div").attr("class", "m-seg").attr("role", "group").attr("aria-label", "期間");
RANGES.forEach(x => seg.append("button").attr("aria-pressed", String(x.key === range.key)).text(x.label)
  .on("click", () => { if (x.key !== range.key) ctx.save("range", x.key); }));

const tip = root.append("div").attr("class", "m-tip").style("display", "none");
const showTip = (e, html) => {
  const box = ctx.el.getBoundingClientRect();
  tip.style("display", null).html(html);
  const w = tip.node().offsetWidth;
  tip.style("left", `${Math.max(4, Math.min(e.clientX - box.left + 12, W - w - 4))}px`).style("top", `${Math.max(4, e.clientY - box.top - tip.node().offsetHeight - 10)}px`);
};
const hideTip = () => tip.style("display", "none");
const selected = o => !ctx.hasSelection() || o.all.some(r => ctx.isSelected(r));

// 数字のパネル：今の値（しきい値で色）・期間の平均・小さな折れ線としきい値の線
const stats = root.append("div").attr("class", "m-stats");
objects.forEach(o => {
  const b = stats.append("button").attr("class", "m-stat").style("background", tint(o.state)).style("opacity", selected(o) ? 1 : 0.45)
    .style("border", hc ? `1px solid ${th.text}` : "0").attr("aria-label", `${o.label} ${fmt(o.v)} ${STATE_TEXT[o.state] ?? ""}`)
    .on("click", e => ctx.select(o.all, e));
  const nm = b.append("div").attr("class", "m-nm");
  nm.append("span").text(o.label);
  nm.append("span").style("color", colorOf(o.state)).style("font-weight", 600).text(STATE_TEXT[o.state] ?? "");
  b.append("div").attr("class", "m-val").style("color", colorOf(o.state)).text(fmt(o.v));
  b.append("div").attr("class", "m-sub").text(`${range.label}の平均 ${fmt(o.avg)}`);
  const ys = o.shown.map(r => r[valC.name]);
  if (ys.length > 1) {
    const lo = Math.min(d3.min(ys), ALERT), hi = Math.max(d3.max(ys), WARN);
    const sx = d3.scaleLinear().domain([0, ys.length - 1]).range([0, 100]), sy = d3.scaleLinear().domain([lo, hi]).range([21, 1]);
    const svg = b.append("svg").attr("viewBox", "0 0 100 22").attr("preserveAspectRatio", "none").attr("aria-hidden", "true");
    svg.append("line").attr("x1", 0).attr("x2", 100).attr("y1", sy(WARN)).attr("y2", sy(WARN)).attr("stroke", C.warn).attr("stroke-dasharray", "2 2").attr("vector-effect", "non-scaling-stroke").attr("opacity", 0.7);
    svg.append("path").attr("d", d3.line().defined(v => v != null).x((_, i) => sx(i)).y(v => sy(v))(ys)).attr("fill", "none").attr("stroke", colorOf(o.state)).attr("stroke-width", 1.5).attr("vector-effect", "non-scaling-stroke");
  }
});

const grid = root.append("div").attr("class", "m-grid");

// 時系列：対象ごとの線、注意・異常の帯。マウスの位置の時刻の値をまとめて出す
const chartPanel = grid.append("div").attr("class", "m-panel");
chartPanel.append("h4").text(`${valC.name.replace(/ の(合計|平均)$/, "")}の推移`).append("span").attr("class", "m-mut").style("font-weight", 400).text(`（${range.label}・破線は注意 ${fmt(WARN)}・異常 ${fmt(ALERT)}）`);
// 凡例（色の線と名前）。高さを測る前に置く
const lg = chartPanel.append("div").style("display", "flex").style("gap", "12px").style("flex-wrap", "wrap").style("font-size", "11px").style("color", C.muted).style("margin-bottom", "4px");
// 狭い枠では縦に積むので、推移の高さを決めておく（広い枠は残りの高さいっぱい）
const holder = chartPanel.append("div").style("flex", W >= 760 ? "1" : "none").style("height", W >= 760 ? null : `${Math.max(160, Math.min(260, ctx.height * 0.4))}px`).style("min-height", "140px").style("position", "relative");
const cw = Math.max(200, holder.node().clientWidth), ch = Math.max(140, holder.node().clientHeight);
const svg = holder.append("svg").attr("width", cw).attr("height", ch).style("display", "block");
const shown = objects.flatMap(o => o.shown);
const vmin = Math.min(d3.min(shown, r => r[valC.name]) ?? 0, ALERT), vmax = Math.max(d3.max(shown, r => r[valC.name]) ?? 1, WARN);
// 下の端は時刻の行の高さを空ける（字の大きさから。縦の軸の一番下の数字と時刻が重ならないように）
const bottom = ch - Math.ceil(F.axis.size * 1.4) - 8;
const va = ctx.valueAxis({ min: vmin, max: vmax, length: bottom - 8, size: F.axis.size, column: valC.name, includeZero: false });
const left = va.width + 8, right = cw - 4;
const x = d3.scaleTime().domain(d3.extent(shown, r => r[timeC.name])).range([left, right]);
const y = d3.scaleLinear().domain(va.domain).range([bottom, 8]);
const band = (a, b, s) => svg.append("rect").attr("x", left).attr("width", right - left).attr("y", y(Math.min(Math.max(a, b), va.domain[1]))).attr("height", Math.max(0, Math.abs(y(Math.max(a, va.domain[0])) - y(Math.min(b, va.domain[1])))))
  .attr("fill", hc ? "none" : colorOf(s)).attr("opacity", dark ? 0.08 : 0.06);
if (BETTER === "higher") { band(va.domain[0], ALERT, "alert"); band(ALERT, WARN, "warn"); } else { band(ALERT, va.domain[1], "alert"); band(WARN, ALERT, "warn"); }
va.ticks.forEach((t, i) => {
  svg.append("line").attr("x1", left).attr("x2", right).attr("y1", y(t)).attr("y2", y(t)).attr("stroke", C.grid).attr("stroke-opacity", hc ? 0.5 : 1);
  svg.append("text").attr("x", left - 6).attr("y", y(t)).attr("dy", "0.32em").attr("text-anchor", "end").style("font", F.axis.css).attr("fill", C.muted).text(va.labels[i]);
});
[[WARN, "warn"], [ALERT, "alert"]].forEach(([v, s]) => svg.append("line").attr("x1", left).attr("x2", right).attr("y1", y(v)).attr("y2", y(v)).attr("stroke", colorOf(s)).attr("stroke-dasharray", "4 3"));
x.ticks(Math.max(2, Math.floor((right - left) / 90))).forEach(t => svg.append("text").attr("x", x(t)).attr("y", ch - 4).attr("text-anchor", "middle").style("font", F.axis.css).attr("fill", C.muted)
  .text(range.hours && range.hours <= 24 ? d3.timeFormat("%H:%M")(t) : d3.timeFormat(t.getHours() ? "%H:%M" : "%-m/%-d")(t)));
// 線の色：系列の色（暗い背景では明るめに）。選択していない対象は薄く
const lineColor = o => hc ? th.text : dark ? d3.interpolateRgb(ctx.color(o.name), "#ffffff")(0.25) : ctx.color(o.name);
objects.forEach((o, i) => svg.append("path").attr("d", d3.line().defined(r => r[valC.name] != null).x(r => x(r[timeC.name])).y(r => y(r[valC.name]))(o.shown))
  .attr("fill", "none").attr("stroke", lineColor(o)).attr("stroke-width", 1.5).attr("stroke-dasharray", hc ? ["", "4 2", "1 2", "6 2 1 2"][i % 4] || null : null).attr("opacity", selected(o) ? 1 : 0.2));
const rule = svg.append("line").attr("y1", 8).attr("y2", bottom).attr("stroke", C.muted).style("display", "none");
svg.append("rect").attr("x", left).attr("y", 0).attr("width", right - left).attr("height", bottom).attr("fill", "transparent")
  .on("mousemove", e => {
    const [mx] = d3.pointer(e), t = x.invert(mx);
    const at = objects.map(o => ({ o, r: o.shown[d3.bisector(r => r[timeC.name]).center(o.shown, t)] })).filter(d => d.r);
    if (!at.length) return;
    rule.style("display", null).attr("x1", x(at[0].r[timeC.name])).attr("x2", x(at[0].r[timeC.name]));
    showTip(e, ctx.html`<b>${timeText(at[0].r[timeC.name])}</b>${at.map(d => ctx.html`<br><span style="color:${lineColor(d.o)}">■</span> ${d.o.label} <b style="color:${colorOf(stateOf(d.r[valC.name]))}">${fmt(d.r[valC.name])}</b>`)}`);
  })
  .on("mouseleave", () => { rule.style("display", "none"); hideTip(); });
const dashOf = i => hc ? ["", "4 2", "1 2", "6 2 1 2"][i % 4] : "";
objects.forEach((o, i) => lg.append("span").style("display", "flex").style("align-items", "center").style("gap", "4px")
  .html(ctx.html`<svg width="16" height="8"><line x1="0" x2="16" y1="4" y2="4" stroke="${lineColor(o)}" stroke-width="2" stroke-dasharray="${dashOf(i)}"/></svg>${o.label}`));

// しきい値を外れた一覧：新しい順。押すと、その時間の行でほかのビジュアルも絞り込む
const listPanel = grid.append("div").attr("class", "m-panel");
listPanel.append("h4").text("しきい値を外れた時間").append("span").attr("class", "m-mut").style("font-weight", 400).text(`${episodes.length} 件`);
const list = listPanel.append("div").attr("class", "m-list");
if (!episodes.length) list.append("div").attr("class", "m-empty").text(`${range.label}の間、すべて正常です`);
episodes.forEach(e => {
  const hours = Math.round((e.end - e.start) / 3_600_000) + 1;
  const b = list.append("button").attr("class", "m-ev").style("border-left-color", colorOf(e.state)).style("background", tint(e.state))
    .style("opacity", !ctx.hasSelection() || ctx.isSelected(e.rows) ? 1 : 0.45)
    .on("click", ev => ctx.select(e.rows, ev));
  b.append("span").attr("class", "m-pill").style("color", colorOf(e.state)).text(STATE_TEXT[e.state]);
  b.append("span").style("font-weight", 600).style("white-space", "nowrap").style("overflow", "hidden").style("text-overflow", "ellipsis").text(e.o.label);
  b.append("span").style("font-variant-numeric", "tabular-nums").style("color", colorOf(e.state)).text(`${BETTER === "higher" ? "最低" : "最高"} ${fmt(e.worst)}`);
  b.append("span").attr("class", "m-t").text(`${timeText(e.start)}${e.open ? "〜続いている" : +e.start === +e.end ? "" : `〜${d3.timeFormat(e.start.getDate() === e.end.getDate() ? "%H:%M" : "%-m/%-d %H:%M")(e.end)}`}（${hours} 時間）`);
});
```

## 分析の作業台

必要なフィールド：詳細 ＋ 凡例（任意）＋ 数値（横・縦の順に 2 つ）

```js
// 分析の作業台（テンプレート）：左の散布図をドラッグで自由な形に囲むと、右に「選択した n 件」の要約・内訳・上位の明細が出る。
// 囲んだ点でほかのビジュアルも絞り込む（標準のなげなわ選択と同じく、Shift で追加・Ctrl で切り替え）。何も選んでいなければ全体の要約。
// 列：詳細（文字の列）1 つ、凡例（文字の列、任意）、数値を 横・縦 の順に 2 つ（横は合計できる量、縦は率など）
const [cat, grp] = ctx.data.columns.filter(c => !c.isMeasure);
const [xc, yc, ...others] = ctx.data.columns.filter(c => c.isMeasure);
if (!cat || !yc) return ctx.message("詳細（文字の列）と、数値を 横・縦 の順に 2 つ追加してください");
// 数の列は既定で「合計」になる（店舗コードなども数値として届く）。横・縦がずれるので、3 つ以上なら黙って選ばない
if (others.length) return ctx.message(`数値は横・縦の 2 つだけにしてください（今：${[xc, yc, ...others].map(c => c.name).join("・")}）。コードなどの数の列は、外すか「集計しない」にしてください`);
const TOP = 5; // 明細に出す件数
const th = ctx.theme, F = ctx.fonts, hc = ctx.highContrast;
const keyOf = r => grp ? ctx.format(r[grp.name], grp.name) : xc.name;
const all = ctx.data.rows.filter(r => r[xc.name] != null && r[yc.name] != null);
const wide = ctx.width >= 640;
const panelW = wide ? Math.min(300, Math.round(ctx.width * 0.38)) : 0;
const area = { x: 0, y: 0, width: ctx.width - panelW, height: ctx.height };

// ---- 左：散布図となげなわ選択 ----
const chart = ctx.xy({
  area,
  x: { min: d3.min(all, r => r[xc.name]), max: d3.max(all, r => r[xc.name]), column: xc.name },
  y: { min: d3.min(all, r => r[yc.name]), max: d3.max(all, r => r[yc.name]), column: yc.name },
});
const { plot, x, y } = chart;
const hit = plot.append("rect").attr("x", chart.left).attr("y", chart.top).attr("width", Math.max(0, chart.right - chart.left))
  .attr("height", Math.max(0, chart.bottom - chart.top)).attr("fill", "transparent").style("cursor", "crosshair").style("touch-action", "none");
if (!ctx.hasSelection()) ctx.state.lassos = null;
(ctx.state.lassos ?? []).forEach(poly => plot.append("path").attr("d", `M${poly.join("L")}Z`).attr("fill", th.text).attr("fill-opacity", 0.04)
  .attr("stroke", th.text).attr("stroke-opacity", 0.35).attr("stroke-dasharray", "4 3").style("pointer-events", "none"));
all.forEach(r => {
  plot.append("circle").attr("cx", x(r[xc.name])).attr("cy", y(r[yc.name])).attr("r", 5)
    .call(ctx.paint, keyOf(r)).attr("stroke", hc ? th.text : th.background).attr("opacity", ctx.isSelected(r) ? 1 : 0.3)
    .on("click", e => { ctx.state.lassos = null; ctx.select(r, e); })
    .on("contextmenu", e => ctx.contextMenu(r, e))
    .on("mousemove", e => ctx.tooltip(r, e)).on("mouseleave", () => ctx.hideTooltip())
    .call(sel => ctx.keyboard(sel, r, `${ctx.format(r[cat.name], cat.name)} ${xc.name} ${ctx.format(r[xc.name], xc.name)}、${yc.name} ${ctx.format(r[yc.name], yc.name)}`));
});
const ink = plot.append("g").style("pointer-events", "none");
let pts = null;
hit.on("pointerdown", e => {
  if (e.button !== 0) return;
  e.preventDefault();
  hit.node().setPointerCapture(e.pointerId);
  pts = [d3.pointer(e, plot.node())];
  ink.selectAll("*").remove();
  ink.append("path").attr("class", "area").attr("fill", th.text).attr("fill-opacity", 0.06);
  ink.append("path").attr("class", "edge").attr("fill", "none").attr("stroke", th.text).attr("stroke-width", 1.5).attr("stroke-dasharray", "5 4")
    .append("animate").attr("attributeName", "stroke-dashoffset").attr("from", 0).attr("to", -18).attr("dur", "0.8s").attr("repeatCount", "indefinite");
  ctx.hideTooltip();
});
hit.on("pointermove", e => {
  if (!pts) return;
  const p = d3.pointer(e, plot.node()), q = pts[pts.length - 1];
  if (Math.hypot(p[0] - q[0], p[1] - q[1]) < 3) return;
  pts.push(p);
  ink.select(".edge").attr("d", `M${pts.join("L")}`);
  ink.select(".area").attr("d", `M${pts.join("L")}Z`);
});
hit.on("pointerup", e => {
  if (!pts) return;
  const poly = pts;
  pts = null;
  ink.selectAll("*").remove();
  const [x0, x1] = d3.extent(poly, p => p[0]), [y0, y1] = d3.extent(poly, p => p[1]);
  if (poly.length < 3 || (x1 - x0 < 6 && y1 - y0 < 6)) return; // 動かしていなければクリック（空いた所のクリックで解除）
  const swallow = ev => { ev.preventDefault(); ev.stopPropagation(); }; // ドラッグのあとの click で選択が外れないように
  window.addEventListener("click", swallow, { capture: true, once: true });
  setTimeout(() => window.removeEventListener("click", swallow, { capture: true }), 0);
  const inside = all.filter(r => d3.polygonContains(poly, [x(r[xc.name]), y(r[yc.name])]));
  const toggle = e.ctrlKey || e.metaKey, add = !toggle && e.shiftKey;
  const keep = (toggle || add) && ctx.hasSelection();
  const targets = add && keep ? inside.filter(r => !ctx.isSelected(r)) : inside;
  if (!targets.length) { if (!keep) { ctx.state.lassos = null; ctx.clearSelection(); } return; }
  const shape = poly.map(p => p.map(v => Math.round(v)));
  ctx.state.lassos = keep ? [...(ctx.state.lassos ?? []), shape] : [shape];
  ctx.select(targets, keep ? { ctrlKey: true, stopPropagation() {} } : e);
}).on("pointercancel", () => { pts = null; ink.selectAll("*").remove(); });

// ---- 右：選択の要約・内訳・上位の明細 ----
if (!wide) return; // 狭い枠では散布図だけ
const picked = ctx.hasSelection() ? all.filter(r => ctx.isSelected(r)) : all;
const sumX = d3.sum(picked, r => r[xc.name]), totalX = d3.sum(all, r => r[xc.name]);
const unit = ctx.unit(Math.abs(totalX), { column: xc.name });
const shadow = hc ? "none" : "0 0 2px rgba(0,0,0,.12),0 2px 4px rgba(0,0,0,.14)";
const panel = d3.select(ctx.el).style("position", "relative").append("div")
  .style("position", "absolute").style("left", `${area.width}px`).style("top", "0").style("width", `${panelW}px`).style("height", `${ctx.height}px`)
  .style("box-sizing", "border-box").style("padding", "4px 4px 4px 12px").style("overflow", "auto").style("display", "flex").style("flex-direction", "column").style("gap", "10px")
  .style("forced-color-adjust", "none") // Windows のハイコントラストで棒（背景の色）が消えないように
  .style("font", F.label.css).style("color", th.text).style("color-scheme", d3.hsl(th.background).l < 0.5 ? "dark" : "light");
const card = () => panel.append("div").style("background", th.background).style("border-radius", "8px").style("box-shadow", shadow)
  .style("border", hc ? `1px solid ${th.text}` : "0").style("padding", "10px 12px").style("flex", "none");
const head = card();
const title = head.append("div").style("display", "flex").style("align-items", "center").style("gap", "8px");
title.append("div").style("font-weight", 600).style("font-size", "14px").style("flex", "1")
  .html(ctx.hasSelection() ? ctx.html`選択した ${picked.length} 件` : ctx.html`全体 ${all.length} 件`);
if (ctx.hasSelection()) title.append("button").text("解除").attr("title", "選択を解除（Ctrl+Shift+C）")
  .style("font", "inherit").style("color", th.text).style("background", "transparent").style("border", `1px solid ${th.line}`).style("border-radius", "4px")
  .style("padding", "1px 8px").style("cursor", "pointer").on("click", e => { e.stopPropagation(); ctx.state.lassos = null; ctx.clearSelection(); });
else head.append("div").style("color", th.muted).style("margin-top", "2px").text("散布図をドラッグで囲むと、選択した分の要約になります");
const tiles = head.append("div").style("display", "grid").style("grid-template-columns", "1fr 1fr").style("gap", "8px").style("margin-top", "8px");
const tile = (label, value, note) => {
  const t = tiles.append("div");
  t.append("div").style("color", th.muted).style("font-size", "12px").text(label);
  t.append("div").style("font-size", "20px").style("font-weight", 600).style("white-space", "nowrap").text(value);
  if (note) t.append("div").style("color", th.muted).style("font-size", "12px").text(note);
};
tile(`${xc.name}の合計`, unit.label(sumX) + unit.text.replace(unit.word, ""), ctx.hasSelection() ? `全体の ${d3.format(".0%")(totalX ? sumX / totalX : 0)}` : null);
// 縦の値は率のことが多く、足せない（平均は誤り）ので範囲と中央値で出す
tile(`${yc.name}の中央値`, ctx.format(d3.median(picked, r => r[yc.name]), yc.name),
  `${ctx.format(d3.min(picked, r => r[yc.name]), yc.name)}〜${ctx.format(d3.max(picked, r => r[yc.name]), yc.name)}`);

// 凡例ごとの内訳（横の合計。薄い棒は全体、濃い棒は選択した分）
if (grp) {
  const box = card();
  box.append("div").style("font-weight", 600).style("margin-bottom", "6px").text(`${grp.name}ごとの${xc.name}`);
  const groups = d3.rollups(all, rs => d3.sum(rs, r => r[xc.name]), keyOf).sort((a, b) => b[1] - a[1]);
  const max = d3.max(groups, g => g[1]) || 1;
  groups.forEach(([k, total]) => {
    const part = d3.sum(picked.filter(r => keyOf(r) === k), r => r[xc.name]);
    const row = box.append("div").style("display", "grid").style("grid-template-columns", "88px 1fr auto").style("align-items", "center").style("gap", "6px").style("margin", "3px 0");
    // 名前の前に散布図と同じ印（ハイコントラストでは模様で地域を見分けるので、凡例を兼ねる）
    const name = row.append("div").style("display", "flex").style("align-items", "center").style("gap", "4px").style("min-width", "0");
    name.append("svg").attr("width", 12).attr("height", 12).style("flex", "none").append("circle").attr("cx", 6).attr("cy", 6).attr("r", 4.5)
      .call(ctx.paint, k).attr("stroke", hc ? th.text : th.background);
    name.append("span").style("white-space", "nowrap").style("overflow", "hidden").style("text-overflow", "ellipsis").attr("title", k).text(k);
    const bar = row.append("div").style("position", "relative").style("height", "10px");
    bar.append("div").style("position", "absolute").style("inset", "0").style("width", `${(total / max) * 100}%`).style("background", ctx.color(k)).style("opacity", hc ? 0 : 0.25)
      .style("border", hc ? `1px solid ${th.text}` : null).style("border-radius", "2px");
    bar.append("div").style("position", "absolute").style("left", "0").style("top", "0").style("bottom", "0").style("width", `${(part / max) * 100}%`)
      .style("background", hc ? th.text : ctx.color(k)).style("border-radius", "2px");
    row.append("div").style("color", th.muted).style("font-size", "12px").style("white-space", "nowrap").text(unit.format(part));
  });
}

// 上位の明細（横の大きい順）。行を押すとその 1 件を選ぶ
const list = card();
list.append("div").style("font-weight", 600).style("margin-bottom", "4px").text(`${xc.name}の上位 ${Math.min(TOP, picked.length)} 件`);
const table = list.append("table").style("border-collapse", "collapse").style("width", "100%").style("font-size", "12px");
[...picked].sort((a, b) => b[xc.name] - a[xc.name]).slice(0, TOP).forEach(r => {
  const tr = table.append("tr").style("cursor", "pointer").on("click", e => { ctx.state.lassos = null; ctx.select(r, e); })
    .on("contextmenu", e => ctx.contextMenu(r, e));
  ctx.keyboard(tr, r, `${ctx.format(r[cat.name], cat.name)} ${xc.name} ${ctx.format(r[xc.name], xc.name)}`);
  tr.append("td").style("padding", "3px 0").style("border-bottom", `1px solid ${th.line}`).style("white-space", "nowrap").style("overflow", "hidden")
    .style("text-overflow", "ellipsis").style("max-width", `${panelW - 140}px`).text(ctx.format(r[cat.name], cat.name));
  tr.append("td").style("padding", "3px 0 3px 8px").style("border-bottom", `1px solid ${th.line}`).style("text-align", "right").style("white-space", "nowrap").text(unit.format(r[xc.name]));
  tr.append("td").style("padding", "3px 0 3px 8px").style("border-bottom", `1px solid ${th.line}`).style("text-align", "right").style("white-space", "nowrap").style("color", th.muted).text(ctx.format(r[yc.name], yc.name));
});
if (unit.text) list.append("div").style("color", th.muted).style("font-size", "11px").style("text-align", "right").style("margin-top", "4px").text(`(${unit.text})`);
```
