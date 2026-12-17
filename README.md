# UltraTimelineViewで特定の時間帯の色を変える

UltraTimelineView で、特定の時間帯 (このサンプルでは現在時刻の 1 分間) の背景色を変えるサンプルです。
各オーナーの `OwnerDateSettings` を追加して、その `TimeRangeAppearances` に時間帯 (`TimeRange`) と `Appearance` を登録します。

詳しい解説は、KB 記事「[UltraTimelineViewで特定の時間帯の色を変える](https://kb.jp.infragistics.com/?p=1218)」を参照してください。

## ポイント

- [Form1.cs](KB1218_UltraTimelineView_TimeSlotBackColor/Form1.cs): 各オーナーに `DateSettings.Add` で日付ごとの設定を作り、現在時刻から 1 分間の `TimeRange` に赤い `Appearance` を `TimeRangeAppearances.Add` で登録しています。

## 実行方法

Visual Studio でソリューション `KB1218_UltraTimelineView_TimeSlotBackColor.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 です。
Infragistics Windows Forms v19.1 のアセンブリ (`Infragistics4.*.v19.1`) への参照が必要です。サンプルには含まれていないため、該当する版の製品をインストールするか、参照を設定し直してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
