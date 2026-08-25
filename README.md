# 背景
大学の教員向けSaaSの企画から実装まで担当しました。
担当教員の業務に関する不満を耳にしたことをきっかけに、自ら解決案を提示しプロジェクトが始動しました。
クライアントから提供される表層的な不満から根本的問題点を導き出し、それを解決するためのUIUXを設計し、実装まで行いました。

# ソフトウェア
主に学生と授業に関わる業務の効率化を行うソフトウェア<br>
Nextjs/typescript/tailwindcss/zustand/tanstack Query/Dexie/IndexedDb/storybook <br>
firesbase/ <br>
docker/node.js <br>

## 機能
- role権限
- local first
- 独自検索エンジン
- 独自同期エンジン
- グラフィカルでインタラクティブなデータ表示と操作

## 技術選定
OS差や配布障壁が小さいすぐ導入可能なwebアプリ形式に決定。
業務アプリでは極端な高パフォーマンスが求められず、後続開発も視野に入れたエコシステムの大きさを考慮した結果、Nextjsを採用。

## アーキテクチャ
featureで切り分け、feature内部はclean archtecture x MVVMを組み合わせた。
feature同士を独立させるために、
- port/
- internal/ 

を持たせ、feature外部からはport/以下のみ依存できるようにした。
また、featureの上位層としてintegration層を作り、workflowなどを実装した。

server actionやロジックが散乱しないように、
- container層
- presenter層
- hooks/logic層

に分離し、 <br>
containerで必要なデータやhooks,handlerを用意 -> presenterに委譲 -> presenterは描画のみを行う  <br>
という流れを作ることで、ロジックとUIを完全に分離する。
また、server actionsを1つのフォルダにまとめ、`server only`を付与することでクライアント側への流出も防ぐ。

## こだわり

