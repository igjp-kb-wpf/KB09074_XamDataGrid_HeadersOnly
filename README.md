# XamDataGrid にヘッダーのみを表示する方法

XamDataGrid にデータが 1 件もなくても、ヘッダーだけを表示するサンプルです。

詳しい解説は、KB 記事「[XamDataGrid にヘッダーのみを表示する方法](https://kb.jp.infragistics.com/?p=9074)」を参照してください。

`AutoGenerateFields` を `False` にして `Field` を XAML で明示的に定義し、空のコレクションを `DataContext` に割り当てることで、レコードがない状態でもヘッダーを表示しています。

## ポイント

- [MainWindow.xaml](XamDataGrid_HeadersOnly_CS/MainWindow.xaml): `AutoGenerateFields="False"` と、3 つの `Field` の定義です。
- [MainWindow.xaml.cs](XamDataGrid_HeadersOnly_CS/MainWindow.xaml.cs): 空の `ObservableCollection<Item>` を `DataContext` に割り当てています。

## 実行方法

Visual Studio でソリューション `XamDataGrid_HeadersOnly_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、InfragisticsWPF4.DataPresenter.v22.1.dll、InfragisticsWPF4.Editors.v22.1.dll、InfragisticsWPF4.v22.1.dll を参照しています。参照先の DLL は含まれていないため、Infragistics Ultimate UI for WPF をインストールしたうえで、参照を解決してください。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
