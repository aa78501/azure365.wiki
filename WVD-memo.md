Welcome to the azure365 wiki!

# WVD
## https://rdweb.wvd.microsoft.com/arm/webclient
* ログインURL(v2)
## https://rdweb.wvd.microsoft.com/webclient
* ログインURL(v1)

## https://www.cloudou.net/windows-virtual-desktop/wvd010/
* オートスケールを試す

# マスター作成
## https://www.cloudou.net/windows-virtual-desktop/wvd005/
* マスターイメージの作成方法
## https://www.cloudou.net/virtual-machines/vm015/
* 共有イメージギャラリー（マスターの版数管理）

# FSLogix
## https://cloudsteady.jp/post/9606/
* VHDパス
* VHDの容量変更
## https://cloudsteady.jp/post/18117/
* 性能比較（バランスよい：NetApp 　価格最強：BLOB（HDD））※ほかの選択肢はない。。

## https://www.ether-zone.com/fslogix-cloud-cache-blob/
* BOLB接続情報を隠蔽する方法（GPOではなく、イメージに埋め込む）

## https://cloud.nissho-ele.co.jp/blog/fslogix/
* FSLogixの概要説明あり

# 性能分析
## https://cloud.nissho-ele.co.jp/vdiblog/wvd-management/
* 収集したログの分析方法とか

# Teams
## https://cloud.nissho-ele.co.jp/vdiblog/wvd-with-optimized-teams/
## https://www.cloudou.net/windows-virtual-desktop/wvd017/
* Teamsの最適化効果、設定方法

# RDソフトウェア
## https://docs.microsoft.com/ja-jp/azure/virtual-desktop/connect-windows-7-and-10 
* ダウンロードURL（32/64bit）

# RDの設定（プロパティ値）
## https://docs.microsoft.com/ja-jp/windows-server/remote/remote-desktop-services/clients/rdp-files
### デバイス リダイレクト
* audiocapturemode:i:value　マイク
* audiomode:i:value オーディオ
* camerastoredirect:s:value　カメラ
* devicestoredirect:s:value　USBデバイス
* drivestoredirect:s:value　ローカル上のデバイス
* redirectclipboard:i:value クリップボード
* redirectprinters:i:value プリンタ
* redirectsmartcards:i:value　スマートカード

# オートスケールっぽい動作
## https://www.cloudou.net/windows-virtual-desktop/wvd010/

# Azureディスクの性能
## https://labo.azpower.co.jp/2019/08/176

***

# 未解決
## VM停止時にセッションが残されると、当該ユーザがログインできない
## ウイルス対策（defenderの場合、脅威を把握できるか）
* 把握できない。loganaliticsでログ分析で検知できるのではないか？

# 古い情報
## https://eventmarketing.blob.core.windows.net/decode2019-after/decode19_PDF_CD11.pdf

