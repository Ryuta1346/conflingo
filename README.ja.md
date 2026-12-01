# ConfLingo

[English](README.md) | **日本語** | [简体中文](README.zh-CN.md) | [한국어](README.ko.md) | [Español](README.es.md)

Conferenceの字幕とMeetingの会議支援を提供する個人用macOSアプリです。両モードでマイク・システム音声・両方を選択できます。文字起こしと任意の翻訳はAppleのAPIでMac内処理し、任意のAI支援には選択したLLM接続を使います。新規セッションは文字起こしモードで開始します。

- 文字起こし: `Speech.framework`（macOS 26 の `SpeechAnalyzer` / `SpeechTranscriber`、オンデバイス）
- 翻訳: `Translation.framework`（`TranslationSession`、オンデバイス）
- UI: SwiftUIのConference／Meeting画面、小窓、共通ライブラリ

📖 **詳しい使い方（専門用語の登録方法・当日の Tips・トラブルシューティング）は [docs/usage.ja.md](docs/usage.ja.md) を参照。**

## 履歴（保存したセッション）

Conferenceは停止後、Meetingは会議終了後に「このMacに保存」を選べます。サイドバーの「履歴」から名前で検索し、再起動後も読み取り専用で閲覧・Markdown再出力・削除できます。Homeには最近保存した5件が表示されます。

保存対象は確定発話、取得済み訳文、完成したAI回答、候補の確認状態、完成要約と引用した資料の抜粋です。保存後に訳文・要約・確認状態が変わった場合は明示的に再保存してください。セッション保存には音声・資料全体を含めず、自動保存・クラウド同期は行いません。資料本文の保存は資料ライブラリで別途選択します。削除はアプリ内保存だけが対象で、書き出したMarkdownと元資料は残ります。

Meetingではマイクと内部音声の文字起こし・入力別のオンデバイス翻訳、任意のAI回答・要約、資料参照も実装しています。実会議の受入状況は[進捗表](plan.md)、Sessionsの検証範囲は[検証記録](docs/validation/sessions.md)を参照してください。以下の操作案内は主にConferenceを説明しています。

## 両モード共通の支援

ConferenceとMeetingの両方で、資料登録、発話と資料を使った質問・自動提案、手動のWeb調査を利用できます。準備画面でマイク・外部入力機器／システム音声／両方を選べます。対面かオンラインかにかかわらず、必要な入力を選択してください。

Web調査は選択中LLMのWeb検索を使います。Gemini・OpenAI・Claudeの対応モデルに接続し、既存のLLM認証を共用します。別の検索APIキーは不要です。回答と発話・資料・Web出典は保存／Markdown出力に対応します。[操作手順](docs/usage.ja.md#webで調べる)・[検証と未確認事項](docs/validation/shared-session-assistance.md)。

## Meetingの翻訳

MeetingとConferenceは「文字起こし」が既定です。準備画面で「リアルタイム翻訳」を選ぶと翻訳先を設定できます。Meetingの翻訳先の初期候補はマイクが英語、システム音声が日本語です。原文の表示時から訳文欄を確保し、届いた訳文を差し替えて表示のガタつきを抑えます。確保した高さを超える長文は必要な分だけ広げます。訳文は小窓・履歴に保存した記録・Markdownにも含めます。翻訳なしも選択でき、APIキーは不要です。モデル準備・翻訳が失敗しても文字起こしは継続します。詳細は[利用ガイド](docs/usage.ja.md#meeting会議の文字起こしと翻訳)、検証範囲は[検証記録](docs/validation/meeting-translation.md)を参照。

Meetingで採用した用語は、翻訳時に原文の表記を保護します。用語の変更は次に処理する発話から適用し、完成済みの訳文は変えません。固定訳語の指定は未対応です。復元できない場合は原文で再翻訳するため、用語保持を保証するものではありません。

## 資料ライブラリ

資料ライブラリ画面から事前に、またはMeeting／Conferenceの準備中・実行中にMarkdown/Textやリポジトリを取り込み、「ライブラリに保存」を選ぶと、資料本文をこのMacに保持できます。文書は1件ずつ、リポジトリは現在取り込まれているファイルをまとめて保存します。

次の会議では「ライブラリから選択」で再利用できます。一覧・名前検索・本文確認・更新・削除に対応し、使用中の会議や過去の引用は維持します。AI送信許可は保存しません。詳しくは[利用ガイド](docs/usage.ja.md#資料ライブラリ)をご覧ください。

Conferenceでは資料の閲覧・検索・引用付きAI質問、資料由来の用語適用、原文を残すAI補正にも対応します。認識・補正の実品質は未評価です。[操作案内](docs/usage.ja.md#会議中に資料を追加する)をご覧ください。

## 動作要件

- macOS 26.0 以降 / Apple Silicon
- Xcode 26 以降（ビルドに使用）
- 初回のみ: 英語音声認識モデルと英→日翻訳モデルのダウンロードにネットワーク接続が必要

## ビルドと起動

```sh
# ビルド
xcodebuild -project ConfLingo.xcodeproj -scheme ConfLingo -configuration Debug build

# 起動（DerivedData 配下に生成された .app を開く）
open ~/Library/Developer/Xcode/DerivedData/ConfLingo-*/Build/Products/Debug/ConfLingo.app
```

テスト実行:

```sh
xcodebuild test -project ConfLingo.xcodeproj -scheme ConfLingo -destination 'platform=macOS'
```

Lint（SwiftLint 0.65.1）:

```sh
swiftlint lint --strict --no-cache
```

導入・検証コマンドと結果は [Conference回帰基準](docs/validation/conference-baseline.md)、音声素材・実機確認は [音声試験手順](docs/validation/audio-benchmark.md) を参照。

CIはmacOS 26・Xcode 26.6でLint、実API評価を除くローカルテスト、署名なしarm64/x86_64 Releaseビルドを実行します。`bash scripts/ci.sh`で同じ検証ができます。[環境・成果物・検証範囲](docs/validation/ci.md)を参照してください。リモートCIの実行結果はローカル検証と区別します。

## 権限許可

1. **マイク**: 初回の Start 押下時にマイク使用許可ダイアログが表示される。マイクを使う場合に必要。システム音声のみの場合はマイク許可を要求しない
2. **音声認識モデル**: 初回起動時に英語認識モデルが未インストールの場合、自動でダウンロードが始まる（進捗表示あり）
3. **翻訳モデル**: 英→日翻訳モデルが未インストールの場合、OS 標準のダウンロード確認ダイアログが表示される

マイク許可をやり直したい場合:

```sh
tccutil reset Microphone com.gavrri.conflingo
```

許可を拒否してしまった場合は「システム設定 > プライバシーとセキュリティ > マイク」で ConfLingo を有効にする。

## 使い方

1. アプリを起動（初回はモデルの確認・ダウンロードが走る）
2. **開始モード** は「文字起こし」が既定。「リアルタイム翻訳」を選ぶと翻訳先言語も設定可能。**言語 Picker** で認識言語と必要な翻訳先を選択（停止中のみ変更可。変更すると利用可能性チェックとモデルダウンロードが自動で走る）
3. 必要ならセッション名を入力
4. **専門用語欄**にイベント固有の用語（登壇者名・製品名・技術用語）をカンマ区切りで入力。Start 時に音声認識の contextual strings として登録され、固有名詞の認識精度が上がる（デフォルトで Code with Claude Tokyo 向け用語をプリセット済み。変更は次回 Start から反映）
5. **Start**（⌘R）で文字起こし開始
   - 認識ペイン: 認識途中の文（partial）は薄く斜体で表示され、確定すると履歴に積まれる
   - 翻訳ペイン: 確定した原文のみ翻訳され、確定文単位で履歴に積まれる
6. **Stop**（⌘R）で停止。Start で再開すると履歴に追記される
7. **Save Markdown** でセッション全体を Markdown 保存
8. **A− / A＋**（⌘− / ⌘+）でフォントサイズ調整、「最前面」チェックでウィンドウを常に手前に表示
9. **Clear** で履歴を破棄（停止中のみ）

## 配布

### 許可を引き継ぐローカル更新

このMacにインストールするRelease版には、同じチーム・同じ開発者のApple Development署名を使います。キーチェーンに有効な証明書と秘密鍵を用意し、このチェックアウトの `Config/LocalSigning.xcconfig` に次の2行を保存してください（Git管理外）。

```xcconfig
DEVELOPMENT_TEAM = <証明書のチームID>
CODE_SIGN_IDENTITY = Apple Development
```

下記のReleaseビルドコマンドで作成し、`codesign -dv --verbose=4 build/Build/Products/Release/ConfLingo.app` のAuthorityとTeamIdentifierを確認してから、終了済みのアプリを同じインストール先で更新します。初回の署名切り替え時は、マイクや画面収録の許可を再度求められる場合があります。

### 方法A: ソース共有（Xcode を持つ開発者向け・推奨）

リポジトリの URL を渡し、相手に以下を実行してもらう。Gatekeeper の警告は出ない。

```sh
git clone <リポジトリURL> && cd conflingo
xcodebuild -project ConfLingo.xcodeproj -scheme ConfLingo build
open ~/Library/Developer/Xcode/DerivedData/ConfLingo-*/Build/Products/Debug/ConfLingo.app
```

### 方法B: Release ビルドの zip を AirDrop

```sh
# 1. Release ビルド（出力先を build/ に固定）
xcodebuild -project ConfLingo.xcodeproj -scheme ConfLingo \
  -configuration Release -derivedDataPath build build

# 2. ditto で zip 化（zip -r は署名・拡張属性を壊すことがあるので使わない）
ditto -c -k --sequesterRsrc --keepParent \
  build/Build/Products/Release/ConfLingo.app dist/ConfLingo-1.0.zip
```

できた `dist/ConfLingo-1.0.zip` を AirDrop で送る。**既定のアドホック署名（ローカル署名設定なし・notarize なし）のため、受け取った側は初回起動時に Gatekeeper の解除が必要**:

1. 展開してダブルクリック →「開発元を確認できないため開けません」
2. システム設定 > プライバシーとセキュリティ > 「このまま開く」
3. 以降は普通に起動できる（開発者なら `xattr -dr com.apple.quarantine ConfLingo.app` でも可）

### 共有相手に伝える動作要件

- **macOS 26 以降 + Apple Silicon**（未満の macOS では起動しない）
- **初回はネットワーク必須**: 認識・翻訳モデル（数百MB）を各自の Mac がダウンロードする。会場 Wi-Fi が貧弱な場合に備え、受け取ったらすぐ起動してもらう
- 初回 Start 時にマイク許可ダイアログ →「許可」

## 制限事項

- 両モードともマイク・外部入力機器／Mac内部音声／両方に対応し、Zoom/Meet/Teams別の受入検証は継続中
- 認識途中の文（partial）は翻訳しない設計（訳揺れ防止）。翻訳の遅延はモデル・文章・端末によって変わり、実会議での遅延受入は未完了
- 言語の変更は停止中のみ。言語を切り替えても既存の字幕履歴は保持される（Markdown ヘッダには保存時点の言語ペアが記録される）
- 人物名による話者分離・音声ファイルの録音保存は非対応。MeetingのAI要約は任意操作で利用可能
- 配布用の署名・notarize はしていない（ローカルビルドでの自分用利用前提）
- 認識精度はマイク位置・周囲ノイズの影響が大きい。MacBook をスピーカー方向へ向け、可能なら前方席を推奨

## アーキテクチャ

```mermaid
flowchart TD
    App[ConfLingoApp / AppComposition] --> Main[ContentView]
    App --> Floating[MeetingFloatingPanel]
    App --> Meeting
    App --> Library
    App --> Sessions
    Mic[MicrophoneAudioSource / AVAudioEngine] --> STT[SpeechTranscriptionService]
    System[SystemAudioSource / ScreenCaptureKit] --> STT
    STT --> Dual[DualTranscriptionController]
    Dual --> Hub[TranscriptEventHub]
    Hub --> Adapter[SessionController / LegacyTranslationAdapter]
    Adapter --> Conference[SessionStore / TranslationCoordinator]
    Hub --> Meeting[MeetingSessionStore / MeetingWorkspace]
    Meeting --> Translation[MeetingTranslations / TranslationSession]
    Conference --> Assistance[ConferenceKnowledgeWorkspace]
    Meeting --> Support[SessionAssistance]
    Assistance --> Support
    Support --> AI[InsightCoordinator]
    Support --> Research[WebResearchCoordinator]
    Support --> Knowledge[KnowledgeStore / KnowledgeIndex]
    Meeting --> Summary[MeetingSummaryCoordinator]
    Library[KnowledgeLibrary / local archives] --> Knowledge
    Assistance --> LLM[SelectedLLMClient / LLMInsightClient]
    AI --> LLM
    Summary --> LLM
    Research --> Web[SelectedLLMResearchClient]
    LLM --> Requests[LLMInsightRequest / LLMHTTPRequest]
    Web --> WebRequests[LLMResearchRequest / LLMHTTPRequest]
    LLM --> Stream[LLMStreamDecoder / SSEFramer]
    Stream --> Events[Gemini / OpenAI / Claude / Chat events]
    Conference --> Save[SessionSnapshot / SessionFiles]
    Meeting --> Save
    Save --> Sessions[SessionsLibrary / Markdown export]
```

パスは `ConfLingo/` からの相対位置です。共通の文字起こし経路と、各Workspaceが所有する共通支援を示しています。同期通知は利用側が購読を保持・解除する`EventSignal`、音声イベント配信は`TranscriptEventHub`を使います。

| ファイル／ディレクトリ | 責務 |
|---|---|
| `AppComposition.swift` | Appが所有するサービス、音声排他の共有、設定とプレビューの選択 |
| `Services/DualTranscriptionController.swift` | 入力の所有、認識の開始・停止、イベント配信と停止順序 |
| `Services/SessionController.swift` | 共通入力コントローラとConferenceの接続 |
| `Assistance/SessionAssistance.swift` | AI・Web調査・資料・用語の共通ライフサイクル |
| `Services/EventSignal.swift` | 型付き同期通知、購読の所有・解除 |
| `Meeting/MeetingWorkspace.swift` | Meetingの状態、翻訳、AI支援、振り返り |
| `Meeting/Services/` | AI要求、応答解析、要約、接続別Keychain操作 |
| `Research/` | 明示的なWeb調査とプロバイダ由来の引用 |
| `Knowledge/` / `KnowledgeLibrary/` | 資料取込、ローカル検索、引用snapshot、資料の再利用 |
| `Sessions/` / `Export/` | 明示的なローカル保存、読取専用の履歴、Markdown出力 |

MeetingのLLMはGemini・OpenAI・Claude・Kimi・DeepSeek・その他OpenAI互換クラウド・ローカルモデル（Qwen等）から選択できます。APIキーは接続別にKeychainへ保存。ローカルモデルはOllama / LM Studio等へ接続します。[設定方法](docs/usage.ja.md#meetingのai支援llm選択)と[検証範囲](docs/validation/llm-selection.md)を参照してください。
