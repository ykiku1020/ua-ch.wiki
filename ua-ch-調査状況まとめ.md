# User-Agentの凍結と代替手法について
## UA-CHとは
- ChromeがUser-Agentの凍結を計画(2021年予定)したことにより、  
近い将来、User-Agentから、ブラウザバージョンやデバイスなどの情報が取得出来なくなる事が想定されます。  
Googleは代替手段として、User-Agent Client Hints(UA-CH)を提唱しており、  
VRのプロダクトにおいても、対応が必要になることが想定されます。  
UA-CHは現時点(2020年12月)ではドラフト版であり、細かい動作や実装方法については今後もアップデートされていくことが想定されます。   
とはいえ、取得できる項目には恐らく大きな変更は無いと思われるので、一度目を通していただけますと幸いです。   
(何か動きがあったり、正式な実装方法が固まり次第、こちらの資料も随時更新していきます)

## 旧来のユーザーエージェントのおさらい
- 従来のユーザーエージェント文字列には、ユーザーの使用デバイス・ブラウザーなど様々な情報が含まれており、ここから必要な情報を抽出することでPC/SDなどの単位で処理を分けられます
```js
const ua = navigator.userAgent;
// 以下はmacOS Catalina Google Chrome 87でユーザーエージェント文字列を取得した場合
// "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_5)  <- OS情報
// AppleWebKit/537.36 (KHTML, like Gecko)            <- レンダリングエンジンの情報
// Chrome/87.0.4280.88 Safari/537.36                 <- ブラウザとバージョン情報
```

## UA-CHで取得可能な項目
- UA-CHで取得可能な項目は以下の通りです。デフォルトで取得できるのは、`UA`(ブラウザ種別と基本バージョン)と`UA-Mobile`(モバイル端末か否か)のみです。

| ⬇️Response `Accept-CH` | ⬆️Request header              | ⬆️ Request Example value                       | Description                                                                  | JavaScriptでの取得 | レスポンスヘッダでの取得                     |
| --------------------- | ---------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------ | ---------- | -------------------------- |
| `UA`                  | `Sec-CH-UA`                  | `"Chromium";v="84",` `"Google Chrome";v="84"` | ブラウザのブランドとその重要なバージョンのリスト                                       |  navigator.userAgentData    | Default                    |
| `UA-Mobile`           | `Sec-CH-UA-Mobile`           | `?1`                                          | モバイル端末のブラウザかどうかを示すブール値 (`?1` for true) or not (`?0` for false)   | navigator.userAgentData    | Default                    |
| `UA-Full-Version`     | `Sec-CH-UA-Full-Version`     | `"84.0.4143.2"`                               | ブラウザのフルバージョン名                                                          | navigator.userAgentData.getHighEntropyValues  | Accept-CH (+ Feature Policy) |
| `UA-Platform`         | `Sec-CH-UA-Platform`         | `"Android"`                                   | デバイスのプラットフォーム、通常はオペレーティングシステム（OS）                          | navigator.userAgentData.getHighEntropyValues  | Accept-CH (+ Feature Policy) |
| `UA-Platform-Version` | `Sec-CH-UA-Platform-Version` | `"10"`                                        | プラットフォームまたはOSのバージョン                                                 | navigator.userAgentData.getHighEntropyValues  | Accept-CH (+ Feature Policy) |       |
| `UA-Arch`             | `Sec-CH-UA-Arch`             | `"ARM64"`                                     | デバイスの基盤となるアーキテクチャ                                                   | navigator.userAgentData.getHighEntropyValues  | Accept-CH (+ Feature Policy) |
| `UA-Model`            | `Sec-CH-UA-Model`            | `"Pixel 3"`                                   | デバイスのモデル種別                                                               | navigator.userAgentData.getHighEntropyValues  | Accept-CH (+ Feature Policy) |

## UA-CHの取得方法
- サーバーサイド(リクエストヘッダ)での取得、フロントエンド(JavaScript API)を介しての取得の2パターンが有ります

### サーバーサイド(リクエストヘッダ)での対応
- デフォルトでは以下の2フィールドが送られます
  - Sec-CH-UA
  - Sec-CH-UA-Mobile
- レスポンスヘッダのAccept-CHでオプトインすることで以下のフィールドが送られます(※デフォルトでは送られない)
  - Sec-CH-UA-Full-Version
  - Sec-CH-UA-Platform
  - Sec-CH-UA-Platform-Version
  - Sec-CH-UA-Arch
  - Sec-CH-UA-Model

- つまり、User-Agentが廃止された場合には、この「Sec-Ch-Ua」および、「Sec-Ch-Ua-Mobile」だけが、取得可能な情報となります。
- それで困る場合は、追加で欲しいフィールドをレスポンスヘッダに指定し、クライアントに返す必要があります。  

**以下にデフォルト2種以外を取得する場合のフローを示します**
#### 同一オリジンの場合

![](https://gitlab.com/ykiku/free/uploads/af91dd01e149a3adf19ee57c7327e58a/ua-ch1.png)

#### Cross-Origin(RequestとResponse先のオリジンが異なる)の場合
- Cross-Originでデフォルト以外のHintを取得するにはOrigin側のResponseヘッダにPermissions-Policyヘッダの指定が必要
  - Permissions-Policyヘッダでどのオリジンに対してどのClient-Hintを送っていいのかを指定する

![](https://gitlab.com/ykiku/free/uploads/11c87cd422876ccff223fadf515b4fce/ua-ch2.png)

## フロントエンド(JavaScript API)での取得
- **navigator.userAgentData**: `navigator.userAgentData.brands`と`navigator.userAgentData.mobile`
  - リクエストヘッダでの取得時のデフォルトの2フィールドに相当

![](https://gitlab.com/ykiku/free/uploads/501df170b37abc8d9038716f7efecb71/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_2020-12-24_5.04.22.png)
  
- **navigator.userAgentData.getHighEntropyValues**: `navigator.userAgentData.getHighEntropyValues()`(Promise)
  - リクエストヘッダでの取得時のAccept-CHでオプトインすることで追加取得できるフィールドに相当
  - Promise(非同期)を介す。おそらく、ユーザー側に許諾を求めたり等の処理を挟むことを想定している気がします。

![](https://gitlab.com/ykiku/free/uploads/430f97b7a03dd69b6db7b354cb096c29/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_2020-12-24_5.05.53.png)

## 動作確認
- デモサイト：https://user-agent-client-hints.glitch.me/
- ※UA-CH有効にする必要あり
  - chrome://flags
    - 「Experimental Web Platform features」をEnabledに

## 参考
- https://web.dev/user-agent-client-hints/
- https://wicg.github.io/ua-client-hints/
- https://mpulp.mobi/2020/05/20/client-hints-and-feature-policies/
