<h2>■H2DB</h2>
<table class="wikitable">
    <caption>Score</caption>
    <tr>
        <th>列名</th><th>主キー</th><th>データ型</th><th>内容</th>
    </tr>
    <tr>
        <th>username</th><td>〇</td><td>文字列</td><td>ユーザ名</td>
    </tr>
    <tr>
        <th>committime</th><td>〇</td><td>日付</td><td>登録日時</td>
    </tr>
    <tr>
        <th>inputtime</th><td></td><td>数値</td><td>入力時間（秒）</td>
    </tr>
    <tr>
        <th>misstype</th><td></td><td>数値</td><td>ミスタイプ数</td>
    </tr>
    <tr>
        <th>point</th><td></td><td>数値</td><td>スコア</td>
    </tr>
</table>

<table class="wikitable">
    <caption>User</caption>
    <tr>
        <th>列名</th><th>主キー</th><th>データ型</th><th>内容</th>
    </tr>
    <tr>
        <th>username</th><td>〇</td><td>文字列</td><td>ユーザ名</td>
    </tr>
    <tr>
        <th>password</th><td></td><td>文字列</td><td>パスワード</td>
    </tr>
    <tr>
        <th>loginfailurecnt</th><td></td><td>数値</td><td>ログイン失敗回数</td>
    </tr>
    <tr>
        <th>accountNonLocked</th><td></td><td>boolean</td><td>非ロック情報</td>
    </tr>
    <tr>
        <th>role</th><td></td><td>文字列</td><td>権限（ROLE_ADMINまたはROLE_USER）</td>
    </tr>
</table>
■IBM Cloudant
