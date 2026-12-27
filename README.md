# KuroNuri（黒塗り） プライバシーポリシー / Privacy Policy

最終更新日 / Last updated: **YYYY-MM-DD**

対象製品 / Product: Google Chrome 拡張機能「KuroNuri（黒塗り）」 / the Google Chrome extension "KuroNuri"

[日本語](#日本語) | [English](#english)

---

## 日本語

### 1. 基本方針（完全ローカル処理・外部送信ゼロ）

KuroNuri（以下「本拡張機能」）が行うテキストの解析、個人情報のマスキング、および復元処理は、すべてユーザーのブラウザ内で完結します。本拡張機能はネットワーク通信を行いません。入力されたテキスト、マスク後のテキスト、AIの回答、対応表（マスクした元の値とトークンの対応）、およびカスタム辞書の内容を、本拡張機能が開発者または第三者へ送信することはありません。

ユーザー自身がマスク済みテキストをAIチャットなどに貼り付けて送信すると、そのサービスが内容を受け取ります。マスクされていない個人情報が残っていることもあるため、送信前にご確認ください。

### 2. 扱うデータと保存期間

- **入力テキスト、マスク後のテキスト、AIの回答、復元結果、検出した項目、選択した文字列、手動でマスクした語句（一時データ）**
  サイドパネルのメモリ上でのみ扱います。氏名、住所、電話番号、口座番号、クレジットカード番号、パスワードなど、ユーザーが貼り付けた情報が含まれることがあります。「セッションのデータを消去」を押して確定したとき、またはサイドパネルを閉じるか再読み込みしたときに、本拡張機能はこれらのデータを保持しなくなります。
- **対応表（一時データ。マスクした元の値を含みます）**
  サイドパネルを誤って閉じてもAIの回答を復元できるように、サイドパネルのメモリに加えて、ブラウザのメモリ上の一時領域（`chrome.storage.session`）にウィンドウごとに保持します。「セッションのデータを消去」の確定、そのウィンドウまたはブラウザの終了、本拡張機能の更新・再読み込み・無効化・削除のいずれかの時点で、本拡張機能はこのデータを保持しなくなります。サイドパネルを閉じただけ、または「入力をクリア」を押しただけでは消去されません。
- ユーザーが語句を辞書に追加した場合（次の項目）を除き、本拡張機能が、これらの一時データを `chrome.storage.local`、`chrome.storage.sync`、`localStorage`、IndexedDB などの永続的な保存領域へ書き込むことはありません。
- **設定とカスタム辞書（端末内に保存）**
  ユーザーが登録したカスタム辞書の語句（最大20件）、検出する項目のオン／オフ、および表示言語は、ユーザーの端末内の `chrome.storage.local` にのみ保存します。クラウド同期（`chrome.storage.sync`）は使用しません。カスタム辞書の語句は、顧客名なども含めて、AES-256-GCMで暗号化して保存します。暗号化の鍵は、スクリプトからエクスポートできない形で、同じブラウザ内の領域（IndexedDB）に保存します。鍵も同じ端末にあるため、この端末のユーザーアカウントを操作できる人やソフトウェアから辞書を守ることはできません。また、Chromeは鍵を暗号化せずにディスクに保存するため、ブラウザのプロファイルのフォルダーのコピーがあれば、辞書の語句を読み取ることができます。端末の空き容量が不足すると、まれにChromeがIndexedDBのデータを削除し、鍵が失われることがあります。鍵が失われた場合、保存済みの辞書は読み込めなくなり、語句をもう一度登録するか、書き出しておいた辞書ファイルから読み込む必要があります。登録した語句は、辞書の画面でいつでも削除できます。本拡張機能を削除すると、鍵を含むこれらのデータも削除されます。
- **辞書ファイル（ユーザーが書き出した場合のみ）**
  「ファイルに書き出す」を押した場合に限り、カスタム辞書の語句を含む、暗号化されていないファイルをダウンロードします。このファイルの保存先の管理と削除は、ユーザーが行います。「ファイルから読み込む」で選んだファイルはブラウザ内でのみ読み取り、その語句をカスタム辞書に追加します（重複を除き、合計20件まで）。
- **クリップボード**
  本拡張機能がクリップボードのテキストを読み取るのは、「貼り付け」ボタンを押した場合に限ります。クリップボードに書き込むのは、コピーのボタンを押した場合に限り、書き込む内容はマスク済みテキスト（AIへの注意書きを付ける場合を含みます）または復元結果です。復元結果には、マスクした元の値が含まれることがあります。Windowsのクリップボード履歴（Win+V）を有効にしている場合、コピーした内容がOSの履歴に残ることがあります。「セッションのデータを消去」を実行しても、クリップボードの内容とこの履歴は消去されません。

### 3. 要求するChromeの権限と利用目的

- `sidePanel`：AIツールのタブと並べて、テキストのマスキングと復元を行うサイドパネルを表示するため。
- `storage`：設定とカスタム辞書を端末内に保存するため、および対応表をブラウザのメモリ上に一時的に保持するため。

本拡張機能は、ホスト権限、`tabs`、`activeTab`、`scripting`、および `<all_urls>` の権限を要求しません。閲覧中のウェブページの内容や閲覧履歴を読み取ることはありません。

### 4. 解析・広告・第三者提供

本拡張機能は、アクセス解析ツールや広告SDKを使用せず、クラッシュレポートを送信せず、外部で配信されるフォントやスクリプトを読み込みません。開発者も本拡張機能も、ユーザーの情報を第三者に販売、共有、または提供することはありません。

### 5. Chrome ウェブストアのユーザーデータポリシーへの準拠

本拡張機能は、取り扱う情報の利用にあたり、Limited Use（使用制限）の要件を含む Chrome ウェブストアのユーザーデータポリシーを遵守します。

### 6. 本ポリシーの変更

本ポリシーを変更した場合は、このページの内容と最終更新日を更新します。将来、有料機能の追加などによりデータの扱いが変わる場合は、本ポリシーを更新します。

### 7. お問い合わせ

連絡先：kuronuri_sp@yahoo.com

---

## English

### 1. Basic policy (all processing is local, nothing is sent)

KuroNuri ("the extension") analyses text, masks personal information and restores the original values entirely inside your browser. The extension makes no network requests. It never sends the text you enter, the masked text, the AI answer, the mapping (which token stands for which original value) or your custom dictionary to the developer or to any third party.

If you paste masked text into an AI chat or another service and send it, that service receives the text you send. Some personal information may still be unmasked, so check the text before you send it.

### 2. Data the extension handles, and how long it is kept

- **Input text, masked text, AI answer, restored text, detected items, selected text and terms you mask by hand (temporary)**
  These are held only in the memory of the side panel. They can include whatever you paste, such as names, addresses, phone numbers, bank account numbers, credit card numbers and passwords. The extension stops holding them when you choose "Clear session" and confirm, or when you close or reload the side panel.
- **Mapping (temporary; contains the original values that were masked)**
  So that an AI answer can still be restored if you close the side panel by accident, the mapping is held in the memory of the side panel and also, per window, in a temporary in-memory area of the browser (`chrome.storage.session`). The extension stops holding it when you choose "Clear session" and confirm, when that window or the browser is closed, or when the extension is updated, reloaded, disabled or removed. Closing only the side panel, or pressing "Clear input", does not delete it.
- Except for terms you add to the dictionary yourself (see the next item), the extension never writes this temporary data to persistent storage such as `chrome.storage.local`, `chrome.storage.sync`, `localStorage` or IndexedDB.
- **Settings and custom dictionary (saved on your device)**
  The terms in your custom dictionary (up to 20), the on/off setting of each detection category and the display language are saved only in `chrome.storage.local` on your device. Cloud sync (`chrome.storage.sync`) is not used. The dictionary terms, including any customer names you add, are encrypted with AES-256-GCM before they are saved. The encryption key is kept in the same browser (in IndexedDB), in a form that scripts cannot export. Because the key is on the same device, encryption does not protect the dictionary from a person or software that can use your user account on this device. Chrome also stores the key unencrypted on disk, so a copy of your browser profile folder is enough to read the dictionary terms. When the device runs low on storage space, Chrome may in rare cases delete the IndexedDB data that holds the key. If the key is lost, the saved dictionary can no longer be read, and you have to add the terms again or import them from a dictionary file that you exported earlier. You can delete the terms at any time on the dictionary screen. Removing the extension also deletes this data, including the key.
- **Dictionary file (only if you export it)**
  An unencrypted file with your dictionary terms is downloaded to your device only when you press "Export to a file". You manage where that file is kept and when it is deleted. A file you choose with "Import from a file" is read only inside your browser, and its terms are added to your custom dictionary (without duplicates, up to 20 in total).
- **Clipboard**
  The extension reads text from the clipboard only when you press "Paste", and writes to it only when you press a copy button. What it writes is the masked text (with a note for the AI, if you choose that button) or the restored text, which may contain the original values. If Windows clipboard history (Win+V) is on, copied text may stay in the history of the operating system. "Clear session" does not clear the clipboard or that history.

### 3. Chrome permissions and why they are needed

- `sidePanel`: to show the side panel where you mask and restore text next to the tab of your AI tool.
- `storage`: to save your settings and custom dictionary on your device, and to hold the mapping temporarily in the memory of the browser.

The extension does not request host permissions, `tabs`, `activeTab`, `scripting` or `<all_urls>`. It does not read the content of the web pages you visit or your browsing history.

### 4. Analytics, advertising and third parties

The extension does not use analytics tools or advertising SDKs, send crash reports, or load externally hosted fonts or scripts. Neither the developer nor the extension sells, shares or provides your information to third parties.

### 5. Chrome Web Store User Data Policy

The use of information handled by KuroNuri adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.

### 6. Changes to this policy

When this policy changes, the text and the date on this page are updated. If data is handled differently in the future, for example because paid features are added, this policy will be updated.

### 7. Contact

Email: kuronuri_sp@yahoo.com
