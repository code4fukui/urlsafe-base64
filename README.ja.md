Here is the Japanese translation of the provided README markdown chunk:

# URLSafe Base64
The Japanese README is available here: [README.ja.md](README.ja.md)

URLSafeなBase64エンコーディングユーティリティモジュールはDenoアプリケーションに使用できます。

## 使用方法

```js
import URLSafeBase64 from "https://code4fukui.github.io/urlsafe-base64/index.js";
```

### .encode(buffer)

bufferをURL安全なBase64文字列にエンコードします。この関数は RFC 4648 仕様に従ってエンコードを行い、'+' は '-' に、'/' は '_' にエンコードされ、パディング文字 '=' は削除されます。

```javascript
let randomURLSafeBase64;
crypto.randomBytes(32, function(err, buf) {
  if (err) {
    throw err;
    return;
  };
  randomURLSafeBase64 = URLSafeBase64.encode(buf);
});
```

### .decode(string)

URL安全なBase64文字列をバッファーにデコードします。

```js
const someURLSafeBase64 = '';
URLSafeBase64.decode(someURLSafeBase64); // バッファーを返す
```

### .validate(string)

文字列がURL安全なBase64でエンコードされているかどうかを検証します。

```js
const validURLSafeBase64 = '';
URLSafeBase64.validate(validURLSafeBase64); // true を返す

const invalidURLSafeBase64 = '/+=='
URLSafeBase64.validate(invalidURLSafeBase64); // false を返す
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
