---
title: Log Analytics の Auxiliary / Lake テーブルプランについて
date: 2026/12/28 00:00:00
tags:
  - Log Analytics
  - Log Analytics
  - HowTo
---
[更新履歴]
- 2026/12/28 : ブログ公開


こんにちは！ Azure Monitoring サポート チームの 塚本・大間知 です。

今回は Log Analytics のテーブルプランの Auxiliary / Lake についてご紹介します。


## 目次

- Auxiliary / Lake プランとは
- Auxiliary / Lake の設定方法
- 制限事項と注意点
- まとめ

## Auxiliary / Lake プランとは

Auxiliary / Lake は、大量のログを低コストで長期保存し、必要に応じて分析する用途に適したプランです。
例えば、詳細な診断ログや監査ログなど、日常的に検索する頻度は低いものの、必要に応じて調査や分析を行いたいログの保存に適しています。

Log Analytics ワークスペースでは、収集したログの用途や利用頻度に応じて、テーブルごとに異なるプランを設定できます。
テーブルプランには、以下の 3 種類があります。

- Analytics
- Basic
- Auxiliary / Lake

それぞれのテーブルプランについては、以下の公開情報をご参照ください。

- [テーブル機能の比較](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/data-platform-logs#table-feature-comparison)

なお、Basic プランについては、以下の記事でも紹介しています。

- [Log Analytics の新機能 Basic Logs と Archived Logs について](https://jpazmon-integ.github.io/blog/LogAnalytics/BasicLogsAndArchivedLogs/)


## Auxiliary / Lake プランの設定方法

まず、対象のテーブルが Auxiliary / Lake プランに対応しているか確認します。
Azure テーブルの対応状況は、以下の公開情報をご参照ください。

- [Azure Monitor ログ テーブル機能のサポート](https://learn.microsoft.com/ja-jp/azure/azure-monitor/reference/tables-features)

### カスタム テーブルの場合

カスタム テーブルは Auxiliary / Lake プランをサポートしています。
カスタム テーブルを作成する際に Auxiliary / Lake プランを選択します。

- [カスタム テーブルを作成する](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/create-custom-table?tabs=portal%2Cportal-1#create-a-custom-table)

### Azure テーブルの場合

Azure テーブルは既定で Analytics プランが設定されています。
サポートされている Azure テーブルであれば、Auxiliary / Lake プランへ変更可能です。

テーブルプランの変更方法は、以下の公開情報をご参照ください。

- [テーブル プランを変更する](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/logs-table-plans?tabs=portal#change-the-table-plan)


## 制限事項と注意点

Analytics プランとは利用できる機能や料金体系が異なります。
利用する際の注意点を以下にいくつかご紹介いたします。

### 1. ログ検索アラートには利用できない

Auxiliary / Lake プランのテーブルは、ログ検索アラートに対応していません。
そのため、ログの内容を定期的に監視し、特定の条件を満たした場合にアラートを発報する用途には利用できません。
ログ検索アラートによる監視が必要な場合は、Analytics プランなど、アラートに対応したテーブルプランの利用を検討してください。

各プランのアラートへの対応状況は、前述の「Auxiliary / Lake プランとは」で紹介した「テーブル機能の比較」の公開情報をご参照ください。


### 2. クエリのスキャン量に応じて料金が発生する

Auxiliary / Lake プランでは、データの取り込み料金とは別に、クエリの実行時にも料金が発生します。
クエリの料金はスキャンしたデータ量に応じて計算されるため、クエリの実行頻度や検索対象となるデータ量によっては、追加のコストが発生する点に注意が必要です。
特に、大量のログに対して頻繁にクエリを実行する場合は、取り込み料金だけでなく、クエリ実行時の料金も考慮してテーブルプランを選択してください。

詳細は、以下の公開情報をご参照ください。

- [Basic および Auxiliary テーブルのクエリの価格モデル](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/basic-logs-query#pricing-model)


### 3. リソースをスコープとしたクエリには対応していない

Auxiliary / Lake プランでは、Azure リソースをスコープとしたクエリはサポートされていません。
仮想マシンなど、個々のリソースの［ログ］画面ではなく、**Log Analytics ワークスペースの［ログ］画面から検索してください**。

また、ログと Azure リソースを関連付ける標準列 `_ResourceId` に値は格納されません。
そのため、既存のテーブルを Auxiliary / Lake プランに変更する場合は、既存のクエリで _ResourceId を使用していないか確認し、必要に応じてクエリを見直してください。

以下は、ワークスペースから検索した結果の例です。このレコードには `_ResourceId` が表示されていません。

![Auxiliary / Lake テーブルのレコードを展開した結果](./AuxiliaryAndLakeLogs/resourceId.png)

詳細は、以下の公開情報をご参照ください。

- [クエリ スコープ](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/basic-logs-query?tabs=portal#query-scope)


### 4. クエリ実行時の注意点

Auxiliary / Lake プランのテーブルを含むクエリでは、対象テーブルの合計保持期間内のデータを、最大 12 年前まで検索できます。
クエリの検索期間は、KQL の時間条件だけでなく、Log Analytics ワークスペースのクエリ実行画面で、［実行］ボタンの横にある［時間範囲］から指定する必要があります。


![Log Analytics のクエリ実行画面で時間範囲を指定する方法](./AuxiliaryAndLakeLogs/image.png)


<div style="background: #fff; color: #424b70; border: 1px solid #e0e0e0; border-top: 8px solid #e1d9ef; box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2); padding: 12px 16px; margin: 16px 0;">
<strong>ⓘ Note</strong>
<p>画面で指定した時間範囲が検索対象となり、その範囲内で KQL の時間条件も適用されます。</p>
<table>
<thead><tr><th>画面の時間範囲</th><th>KQL の時間条件</th><th>検索結果の範囲</th></tr></thead>
<tbody>
<tr><td>過去 1 時間</td><td><code>TimeGenerated &gt; ago(1d)</code></td><td>過去 1 時間</td></tr>
<tr><td>過去 1 日間</td><td><code>TimeGenerated &gt; ago(1h)</code></td><td>過去 1 時間</td></tr>
</tbody>
</table>
</div>

クエリ料金はスキャンしたデータ量に基づくため、画面の時間範囲は必要な範囲に設定することをおすすめします。
料金の詳細は、前述の「2. クエリのスキャン量に応じて料金が発生する」をご参照ください。

なお、Auxiliary / Lake プランのテーブルは、Analytics や Basic プランのテーブルに比べて結果が返されるまでに時間がかかる場合があります。

詳細は、以下の公開情報をご参照ください。

- [Basic および Auxiliary テーブルのデータのクエリ](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/basic-logs-query#time-range)


### 5. プラン変更前後でデータの検索方法が異なる

プランを変更しても、変更前に収集したデータは保持期間内であれば保存されます。
ただし、変更方向によって検索方法が異なります。

| 変更方向 | 変更前に収集したログの検索方法 |
| --- | --- |
| Analytics → Auxiliary / Lake | Analytics プランの期間中に収集したデータも対話型クエリで検索できます。ただし、プラン変更前後の期間をまとめて検索すると、対象のログがすべて検索結果に表示されない場合があります。プラン変更前と変更後で期間を分けて検索してください。 |
| Auxiliary / Lake → Analytics | Auxiliary / Lake プランの期間中に収集したデータは、Analytics プランへの変更後、通常の対話型クエリでは検索できない場合があります。対象のデータが検索結果に表示されない場合は、検索ジョブまたは `search` REST API を利用してください。 |

詳細は、以下の公開情報をご参照ください。

- [テーブル プラン変更時のデータの継続性](https://learn.microsoft.com/ja-jp/azure/azure-monitor/logs/logs-table-plans#data-continuity-for-table-plan-changes)

## まとめ

今回は、Log Analytics の Auxiliary / Lake テーブルプランについて、特徴や設定方法、利用時の注意点をご紹介しました。

Auxiliary / Lake プランは、大量のログを低コストで長期保存し、必要なときに調査・分析する用途に適しています。
一方で、Analytics プランとは利用できる機能や料金体系が異なるため、取り込み料金だけでなく、検索の頻度やクエリ料金、監視要件も踏まえて選択することが重要です。

日常的な監視には Analytics、検索頻度の低いログの保存には Auxiliary / Lake など、ログの用途に応じた使い分けをご検討ください。