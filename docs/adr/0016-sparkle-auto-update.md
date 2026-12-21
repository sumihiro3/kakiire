# Mac 版の自動更新は Sparkle 2 で入れる

いまの Mac 版は、新しい版が出ても使う人が LP か Homebrew で入れ直すしかない。ADR 0013 の「見直す条件」に挙げた「自動更新を入れるとき」に当たるので、仕組みと配り方を決める。iPhone・iPad 版は App Store が更新するので対象外。CLI は今のまま Homebrew で更新する。

## 決定

| 項目 | 決定 |
|---|---|
| 仕組み | Sparkle 2(MIT)。Swift Package で `project.yml` の `packages` に足し、Mac の App ターゲットだけが使う。2.x の最新に固定する |
| サンドボックス | 外さない。Sparkle の Installer XPC サービス(`SUEnableInstallerLauncherService`)と Downloader XPC サービス(`SUEnableDownloaderService`)を使う。App の entitlements に、Sparkle の文書が指定する `mach-lookup` の一時例外(`$(PRODUCT_BUNDLE_IDENTIFIER)-spks`・`-spki`)を足す |
| ネットワークの権限 | App に `com.apple.security.network.client` を足さない。通信は Downloader XPC サービスだけが行う |
| 更新の情報(appcast) | `site/appcast.xml` に置き、LP と同じ Cloudflare Pages から `https://kakiire.tep-lab.com/appcast.xml` で出す。`SUFeedURL` はこの URL |
| 更新ファイル | 今と同じ `Kakiire.dmg`。appcast の `enclosure` は版付きの URL(`https://github.com/sumihiro3/kakiire/releases/download/v<版>/Kakiire.dmg`)を指す。`releases/latest` は使わない |
| 更新ファイルの署名 | Sparkle の EdDSA。`generate_keys` で鍵を作り、秘密鍵は手元のキーチェーンと 1Password に置く。公開鍵は `SUPublicEDKey` として Info.plist に入れる。Developer ID の署名・公証・staple は今の `package.sh` の流れに、Sparkle の中身の署名し直しを足す(下の「影響」) |
| 版の比べ方 | Mac の App と Quick Look 拡張 2 つの `CFBundleVersion` を `$(MARKETING_VERSION)` にする。今は全ターゲットが `CURRENT_PROJECT_VERSION: "1"` で、Sparkle が新旧を比べられない。iOS は TestFlight の都合で `CURRENT_PROJECT_VERSION` のまま |
| 確かめ方 | Sparkle の既定に従う。2 回目の起動で「自動で確かめるか」を使う人に聞く。入れ替えは毎回使う人が押す(`SUAutomaticallyUpdate` は既定の NO)。`SUEnableSystemProfiling` は NO(OS や機種の情報を送らない) |
| メニュー | アプリのメニューに「アップデートを確認…」を足す(`SPUStandardUpdaterController`)。文言は `Localizable.xcstrings` に入れ、英訳を付ける |
| 更新の説明 | appcast の各版に、`CHANGELOG.md` のその版の節を載せる。形(HTML を埋め込むか、リンクにするか)は作るときに決める |
| 最低 OS | appcast の `sparkle:minimumSystemVersion` は `MACOSX_DEPLOYMENT_TARGET`(15.0) |
| 差分更新 | 使わない。DMG が小さく、前の版の DMG を手元に残す手間に見合わない |
| Homebrew | `Casks/kakiire.rb` に `auto_updates true` を足す。Sparkle で更新した人に `brew upgrade` が古い版を上書きしないようにするため |

## 公開の順番

appcast は Release を公開して DMG がダウンロードできるようになってから更新する。LP は `main` に push するたびに出し直されるので、版上げの PR に appcast を入れると、DMG がまだない版を知らせてしまう。

1. 今までどおり、版上げの PR をマージ → 下書きの Release → `package.sh`・`package-cli.sh` → `gh release upload` → 公開(`docs/release.md` の 1〜8)
2. `sign_update dist/Kakiire.dmg` で EdDSA の署名と長さを出し、`site/appcast.xml` に新しい版の `item` を足す(スクリプトにする)
3. appcast だけのコミットを `main` に push する(PR 本文の「## 変更履歴」は「なし」)
4. Homebrew tap を更新する(今の手順 9)

## 理由

- Velopack を使わない:App Sandbox に対応していない(公式文書に `com.apple.security.app-sandbox` is not supported とある)。Kakiire の App と Quick Look 拡張はサンドボックスが有効で、外すと安全性が下がり、App Store 版を後から足す道(ADR 0013)も細くなる。Swift の SDK はなく(「予定」)、`vpk` は .NET のツールで、配布物も DMG ではなく `.pkg` になる
- 「新しい版があります」と知らせるだけにしない:それでも App にネットワークの権限が要り、入れ替えは手作業のまま残る。手間に比べて得るものが少ない
- Sparkle にした:Mac で Developer ID の配布をするアプリの標準で、サンドボックスのまま動く仕組み(XPC サービス)を持つ。更新ファイルに今の DMG と GitHub Releases をそのまま使える
- `network.client` を足さない:Kakiire は画像を扱うだけでネットにつながない。権限を足すと、App のどこからでも通信できるようになる。Downloader XPC サービスなら通信を Sparkle の中に閉じ込められる
- appcast を Cloudflare Pages に置く:公開の場所がもうあり、独自ドメインなので、リポジトリや配布先を移しても `SUFeedURL` を変えずに済む
- `enclosure` を版付きの URL にする:`releases/latest` は次の版を公開した瞬間に中身が変わり、appcast の署名・長さと合わなくなる
- `CFBundleVersion` を版と同じにする:版ごとに別の数を管理すると、`bump-version.sh` で書き換える所が増える。Mac は版を上げるたびにしか出さないので、版で足りる。拡張は App と同じ値にしないと Xcode が警告する

## 影響

- 0.11.x 以前を入れた人は、Sparkle の入った最初の版まで手で更新する必要がある。その版の LP や Release の説明で一度だけ案内する
- `package.sh` で Sparkle の中身を署名し直す。Sparkle の文書によると、Xcode の「Code Sign On Copy」は Sparkle.framework を署名し直すが XPC サービスはそのままで、署名し直すのはアーカイブと書き出し(`-exportArchive`)のときだけ。Kakiire は `xcodebuild build` の成果物を使う(ADR 0013)ので、`Installer.xpc` → `Downloader.xpc`(`--preserve-metadata=entitlements`)→ `Autoupdate` → `Updater.app` → `Sparkle.framework` の順に `codesign -f -s <Developer ID> -o runtime --timestamp` で署名し直す。`--deep` は使わない(Sparkle の文書が、サンドボックスで失敗するよくある原因に挙げている)
- Downloader XPC サービスを使うと、更新の説明の表示は古い WebView になり、外部のコンテンツを読めないことがある。更新の説明は短い HTML を appcast に埋め込む方向で作る
- `docs/release.md` に、EdDSA の鍵の準備(Mac ごとに 1 回)と appcast の手順を足す
- ダウンロード数(`download-stats.py`)には、Sparkle からの更新も同じ DMG の数として入る
- App Store 版を足すときは、その構成から Sparkle と `mach-lookup` の一時例外を外す

## 見直す条件

- Sparkle の XPC サービスの署名・公証が `package.sh` の流れで通らないとき
- App Store 版を足すとき
- GitHub Actions で署名・公証するとき(EdDSA の秘密鍵も Secrets に入れるかを決める)
- Velopack が App Sandbox に対応し、Swift から使えるようになったとき
