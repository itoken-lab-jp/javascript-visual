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
14. 階層軸の縦棒：年度・四半期・月など ＋ 数値 1 つ
15. 比較表：項目 ＋ 数値 2 つ（比べる値・基準の順）
16. マトリックス（小計）：「行の階層（小計あり）」にレベルの列、「値（ハイライトを受ける）」にメジャー
17. 月次の損益表：区分・科目・月・シナリオ ＋ 金額
18. ダンベル：項目 ＋ 数値 2 つ（前・後の順）
19. カレンダーヒートマップ：日付 ＋ 数値 1 つ
20. ガント：タスク（＋フェーズ）＋ 開始・終了の日付（＋進捗）
21. スモールマルチプル：分ける列（国など）＋ 項目（月など）＋ 数値 1 つ
22. 範囲を拡大する時系列：日付 ＋ 数値 1 つ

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
