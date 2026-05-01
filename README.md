# DialectiX-Type0 Releases

[DialectiX-Type0](https://dialectix.jp/type0/) — macOS 向け音声入力支援アプリ — の **公証済みバイナリ配布専用** リポジトリです。

ソースコードは別管理 (Private リポジトリ)。本リポジトリにはビルド済み DMG とリリースノートのみが置かれます。

---

## ダウンロード

### 最新版を直接ダウンロード

```
https://github.com/Kakip7777/Type0-Releases/releases/latest/download/Type0-1.0.0.dmg
```

このリンクは常に最新リリースの DMG にリダイレクトします。LP / 広告 / ブログ等の固定リンクとして使ってください。

### 過去バージョンを含む全リリース一覧

[Releases ページ](https://github.com/Kakip7777/Type0-Releases/releases)

---

## インストール手順

1. 上記リンクから DMG をダウンロード
2. ダウンロードした **Type0-1.0.0.dmg** をダブルクリックしてマウント
3. **Type0.app** を `/Applications/` フォルダにドラッグ
4. 初回起動時:
   - macOS のアクセシビリティ権限の許可を求められます (fn キー監視 + テキスト流し込みに必要)
   - マイク権限の許可
   - 14 日間の無料トライアルが自動で開始

公証済み (Notarized Apple Developer ID) のため、Gatekeeper の警告なしで開けます。

---

## 動作環境

| 項目 | 値 |
|---|---|
| **macOS** | 15.0 (Sequoia) 以降 |
| **CPU** | Apple Silicon (M1 / M2 / M3 / M4) |
| **権限** | アクセシビリティ + マイク (画面収録は任意) |
| **ストレージ** | 約 100MB (アプリ本体) + 任意で Moonshine モデル ~200MB |
| **Apple Intelligence** | 使用時はシステム要件あり (Mac で Apple Intelligence が有効化済み) |
| **Gemini API** | BYOK (任意、Google AI Studio で無料 API キー取得) |

---

## DMG の検証 (オプション)

公開している DMG が改竄されていないかを SHA256 で検証できます。

各リリースの **Release Notes** に SHA256 ハッシュが記載されています。ダウンロード後にローカルで検証:

```bash
shasum -a 256 ~/Downloads/Type0-1.0.0.dmg
# → 表示されたハッシュと Release Notes の値が一致することを確認
```

公証検証も可能:

```bash
spctl -a -vv -t install ~/Downloads/Type0-1.0.0.dmg
# → "accepted" が返れば公証済み
```

または DMG をマウントしてアプリ自体を検証:

```bash
hdiutil attach ~/Downloads/Type0-1.0.0.dmg
spctl --assess --verbose=2 /Volumes/Type0\ 1.0.0/Type0.app
# → "accepted, source=Notarized Developer ID"
hdiutil detach /Volumes/Type0\ 1.0.0
```

---

## このリポジトリについて

- バイナリ配布専用 (ソースは別 Private リポジトリで管理)
- 各 Release は **タグ + DMG** のみで構成
- リリースノートは [Releases](https://github.com/Kakip7777/Type0-Releases/releases) から閲覧可能

### CHANGELOG (リリースノート)

各バージョンの変更内容は GitHub Releases のリリースノートに記載されています。
v1.0.0 以降の累積変更履歴は購入者向け公式 LP の更新情報にも掲載予定。

---

## ライセンス

DialectiX-Type0 は **買い切り型の商用ソフトウェア** です (¥1,800 税込)。

- 詳細・購入: <https://dialectix.jp/type0/>
- 利用規約: <https://dialectix.jp/type0/terms.html>
- 返金ポリシー: <https://dialectix.jp/type0/refund.html>
- プライバシーポリシー: <https://dialectix.jp/type0/privacy.html>
- 特定商取引法に基づく表記: <https://dialectix.jp/type0/tokushoho.html>

14 日間の無料トライアル + 14 日間の全額返金保証付き。

---

## サポート

- メール: support@dialectix.jp
- サポートページ: <https://dialectix.jp/type0/support.html>
- 不具合報告: 上記メール宛に画面のスクリーンショット付きで送付ください

返信は 2 営業日以内 (土日祝を除く)。

---

## セキュリティ脆弱性の報告

ソースコードには直接アクセスできませんが、本ソフトウェアに関するセキュリティ脆弱性を発見された場合は、公開ではなく以下に報告してください:

**security@dialectix.jp** (準備中、当面は support@dialectix.jp で受付)

責任ある開示にご協力いただける研究者の方には、可能な範囲で謝辞を表明します。

---

## 関連リンク

- 公式サイト: <https://dialectix.jp/type0/>
- DialectiX (運営事業者): <https://dialectix.jp/>

---

🚀 Type0 をご利用いただきありがとうございます。
