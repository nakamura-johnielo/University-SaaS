# 大学の履修・開講計画を支援するWebアプリケーション
## 概要

本プロジェクトは、学生の成績とカリキュラムをもとに、履修状況の確認、開講科目の検討、時間割の編集をつなぐアプリケーションです。学生・科目・教員・教室の情報を扱い、スペイン語を中心とした業務画面を実装しています。

現行は Next.js 16 / TypeScript とブラウザ内DBを中心とした構成です。複雑な業務条件を画面から分離し、次の機能へ展開しています。

- **共通の検索パイプライン**：一覧とDiagramで同じ条件判定を利用。
- **前提科目の可視化**：科目間の関係と履修の順序を確認。
- **時間割編集**：教員・教室などの制約を確認しながら配置を調整。
## アプリ画面

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>開講科目の検討</strong><br>
      <a href="assets/offering-course.gif"><img src="assets/offering-course.gif" alt="開講科目を検討する操作デモ" width="100%"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>時間割の編集</strong><br>
      <a href="assets/schedule-builder.gif"><img src="assets/schedule-builder.gif" alt="時間割を編集する操作デモ" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>履修条件・前提科目のつながり</strong><br>
      <a href="assets/diagram-svgconnection.gif"><img src="assets/diagram-svgconnection.gif" alt="Diagramで科目間の接続を表示するデモ" width="100%"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Diagramの範囲外サポート表示</strong><br>
      <a href="assets/diagram-outrange.gif"><img src="assets/diagram-outrange.gif" alt="Diagramの範囲外表示のデモ" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>テーブル・ダイアグラム表示切り替え</strong><br>
      <a href="assets/view-switch_with-filter.gif"><img src="assets/view-switch_with-filter.gif" alt="フィルター条件を保って表示を切り替える操作デモ" width="100%"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>テーブルの絞り込み</strong><br>
      <a href="assets/table-filter.gif"><img src="assets/table-filter.gif" alt="テーブルをフィルターで絞り込む操作デモ" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>数値条件で絞り込み</strong><br>
      <a href="assets/table-filter-number.gif"><img src="assets/table-filter-number.gif" alt="数値条件でテーブルを絞り込む操作デモ" width="100%"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>選択肢で絞り込み</strong><br>
      <a href="assets/table-filter-enum.gif"><img src="assets/table-filter-enum.gif" alt="選択肢でテーブルを絞り込む操作デモ" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>列の表示切り替え</strong><br>
      <a href="assets/table-hidden.gif"><img src="assets/table-hidden.gif" alt="テーブルの列を非表示にする操作デモ" width="100%"></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>ソート変更</strong><br>
      <a href="assets/table-sort.gif"><img src="assets/table-sort.gif" alt="テーブルのソートを変更するデモ" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>ピボット表示</strong><br>
      <a href="assets/table-pivot.gif"><img src="assets/table-pivot.gif" alt="テーブルのピボット表示を操作するデモ" width="100%"></a>
    </td>
  </tr>
</table>



## 設計・実装・運用の観点で見る特徴

| 観点 | 実装で示していること | 詳しく読む |
| --- | --- | --- |
| 設計 | 画面、業務判断、データアクセスを分離。フィールド定義を検索・表・表示設定へ展開し、画面ごとの重複を抑える | [全体アーキテクチャ](architecture.md) |
| 実装 | 条件検索と関連度計算、前提科目のグラフ探索、ドラッグ＆ドロップと時間割の競合判定を組み合わせる | [検索パイプライン](search-feature.md)・[Diagram](diagram.md)・[履修・開講計画](curriculum-planning.md) |

## 利用者の判断を支える流れ

```mermaid
flowchart LR
    A[学生・成績CSV] --> B[履修状況の確認]
    P[カリキュラム・前提科目] --> B
    B --> C[履修資格と対象学生の確認]
    C --> D[開講科目・クラス数の選択]
    D --> E[時間割への配置]
    E --> F[教員・教室・推奨学期の競合を確認]
```

- **探す**：一覧を絞り込むほか、Diagram上で位置を保ったまま検索結果に強弱を付けて表示。
- **履修の順序を確認する**：科目を選び、前提科目の連鎖をたどる。
- **配置を検討する**：開講候補を時間割へ配置し、担当教員や教室の競合を確認。

## 主な技術と役割

| 技術 | このプロジェクトでの役割 |
| --- | --- |
| Next.js 16 / React 19 / TypeScript | ルーティング、対話的な画面、型によるデータ契約 |
| Dexie / IndexedDB | 学生・成績・科目などのブラウザ内保存 |
| Zustand | 検索領域ごとの条件と時間割編集中の状態管理 |
| TanStack Table / 独自パイプライン | 表の構築と、表以外でも共有する検索・並び替え |
| dnd-kit / CSS Grid / SVG | 時間割操作、科目配置、前提科目の接続線 |
| Tailwind CSS / Storybook / Vitest | 共通UIの開発、状態別の確認、ロジックの検証 |
