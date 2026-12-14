# マスツー Ride Together — セットアップ手順

ライドを作って招待リンクを送ると、メンバー全員が **共通のルート** を走りながら、お互いの位置（「470m 前」「350m 後ろ」）や状況（給油・休憩・SOS）をリアルタイムに共有できる Web アプリです。

- 地図・ルート：Google Maps Platform（Maps JavaScript API / Routes API / Geocoding API）
- リアルタイム共有：Firebase（Realtime Database + 匿名ログイン）
- 公開：GitHub Pages

作業はPCでやるのがおすすめです（所要 30〜40 分）。

---

## 1. Firebase（位置の共有先）

1. https://console.firebase.google.com で「プロジェクトを追加」（Googleアナリティクスはオフでよい）
2. **Authentication** → 始める → ログイン方法 → **匿名** を有効にする
3. **Realtime Database** → データベースを作成
   - ロケーション：**シンガポール（asia-southeast1）**
   - 「ロックモードで開始」を選ぶ
4. Realtime Database の **ルール** タブに以下を貼り付けて「公開」

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "groups": {
      "$gid": {
        ".read": "auth != null",
        "meta": {
          ".write": "auth != null && (!data.exists() || data.child('createdBy').val() === auth.uid)"
        },
        "ride": { ".write": "auth != null" },
        "members": {
          "$uid": { ".write": "auth != null && auth.uid === $uid" }
        }
      }
    }
  }
}
```

   → グループ一覧は誰も取得できず、招待リンク（12桁のランダムID）を知っている人だけが読めます。自分の位置は自分しか書き換えられません。

5. プロジェクトの設定（⚙︎）→ マイアプリ → **ウェブアプリ（</>）を追加**
   表示される `firebaseConfig` の値を控える
6. Authentication → 設定 → **承認済みドメイン** に `あなたのユーザー名.github.io` を追加

> Firebase の無料プラン（Spark）で十分です。カード登録は不要。

---

## 2. Google Maps のAPIキー

1. https://console.cloud.google.com で、上で作った Firebase と **同じプロジェクト** を選ぶ（別でもOK）
2. 「お支払い」でクレジットカードを登録（無料枠内なら請求は0円）
3. 「APIとサービス」→「ライブラリ」で次の3つを **有効化**
   - Maps JavaScript API
   - Routes API
   - Geocoding API
4. 「認証情報」→「認証情報を作成」→ **APIキー**
5. 作ったキーの編集画面で制限をかける（必須）
   - アプリケーションの制限：**ウェブサイト** → `https://あなたのユーザー名.github.io/*`
   - API の制限：上の **3つだけ** を選ぶ

### 課金を防ぐ設定（強くおすすめ）

- 「APIとサービス」→ 各API →「割り当て（Quotas）」で **1日あたりのリクエスト上限** を下げる
  例：Routes API 300/日、Geocoding API 200/日、Maps JavaScript API（マップの読み込み）300/日
- 「お支払い」→「予算とアラート」で **予算 100円・アラート50%/90%/100%** を作る

無料枠は各機能ごとに月 1万回。5人で1日走っても合計 数百回程度です。

---

## 3. キーを `index.html` に入れる

`index.html` の `<script>` の先頭にある `CONFIG` を書き換えます。

```js
const CONFIG = {
  GOOGLE_MAPS_API_KEY: "AIza...（手順2のキー）",
  GOOGLE_MAP_ID: "DEMO_MAP_ID",       // そのままでOK
  FIREBASE: {
    apiKey: "...",                      // 手順1-5の firebaseConfig から
    authDomain: "xxxx.firebaseapp.com",
    databaseURL: "https://xxxx-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "xxxx",
    appId: "1:...:web:..."
  }
};
```

> Firebase の apiKey は公開されても問題ない設計です（守りは上のルールが担当）。Googleマップのキーは手順2-5の制限で守ります。

---

## 4. GitHub Pages で公開

1. GitHub で新しいリポジトリを作る（例：`mastsu-share`、Public）
2. `index.html` をアップロード（Add file → Upload files）
3. Settings → Pages → Branch を `main` / `(root)` にして Save
4. 数分後 `https://あなたのユーザー名.github.io/mastsu-share/` で開ける

---

## 使い方

1. 開いて「ライド名・名前・電話番号（任意）・色」を入れて作成
2. 目的地を検索 or 地図タップで設定 → 自分の現在地を出発地として **共通ルート** が引かれる
   - 「＋ 経由地を追加」で道の駅などを途中に挟める（最大8か所。ルート上の順番に自動で並ぶ）
   - 「↻ 現在地から引き直す」で、今いる場所からルートを作り直せる
3. 右上 ＋👤 で招待リンクを LINE などに送る → 仲間はリンクを開いて名前を入れるだけ
4. 走行中の画面
   - 下のバー：目的地までの残り時間・距離・到着予定時刻
   - 地図上：各メンバーに「たろう +470m」「じろう −350m」（ルート上で自分より前/後ろ）
   - 👥：隊列の順にメンバー一覧。📞で電話、➤でその人の場所へGoogleマップで向かう
   - 📣：「トイレ休憩・給油・食事休憩・小休憩・助けて！」を送信 → 全員の画面上部に通知が出る
     （休憩系は 500m 走り出すと自動で解除。助けては手動で解除）
   - ➤（青）：共通ルートを Google マップアプリに渡してターンバイターンのナビを開始
     （まだ通過していない経由地だけを渡します）
   - メンバーのマーカーをタップ：状況・いる場所の名前・更新時刻・向かう/電話

### 走行中のコツ
- スマホは画面をつけたまま使ってください。**右上の ☀︎ で画面が消えなくなります**。
  ブラウザの仕様で、画面を消したりほかのアプリに切り替えると位置の送信が止まります。
- 2分以上更新がないメンバーは薄く表示され「電波なし?」になります。
- iPhone は Safari の「ホーム画面に追加」から開くとアプリっぽく使えます。

### 仕様メモ
- 位置の送信：5秒以上かつ20m以上動いたとき（停車中は30秒ごと）
- ルート計算（Routes API）は目的地・経由地・オプションを変えたときだけ。走行中に勝手に呼ばれないので無料枠をほぼ消費しません
- ルートから 400m 以上離れたメンバーは「ルート外」表示
- ルートは自動車ルート（Google の二輪ルートは日本未対応のため）。ルート編集で有料道路・高速を避けられます
- 電話番号はライドのメンバーにだけ見えます。入れなくても使えます
