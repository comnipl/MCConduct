# MCConduct Node Plugin
MCConductによって管理されるマインクラフトサーバーや、プロキシに導入するプラグインです。
WebSocketサーバー (orchestrator) と[JSON-RPC 2.0](https://www.jsonrpc.org/specification)で通信をします。
本ドキュメント中の JSON 例では、メッセージの方向を以下の記号で表します。

- `-->` : ノードプラグイン → Orchestrator への送信
- `<--` : Orchestrator → ノードプラグインへの送信


## Config

| 項目 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `orchestrator` | string (URL) | ✓ | 接続先 Orchestrator の WebSocket URI |
| `node` | object | ✓ | このノード(サーバー/プロキシ)自身に関する設定です。下記の `node.*` を参照してください。 |
| `node.id` | string (ObjectId) |  | Orchestrator が管理するノードの ID です。既存ノードに紐付けたい場合のみ指定します。未指定の場合は `node.name` をキーに新規登録されます。 |
| `node.name` | string | ✓ | このノードを識別する一意の名前です。 |
| `node.labels` | map<string, string> |  | ノードに付与する任意のメタデータです。Orchestrator 側でのフィルタリングやルーティング、外部システム (k8s 等) との紐付けに利用します。キー・値ともに任意の文字列です。 |

例.
```yaml
orchestrator: ws://mcc.dan5.red
node:
  name: shigen
  labels:
    pod_name: mcserver-shigen
    env: prod
```

---


## Commmand

### /mcc help
ヘルプコマンドです。
ヘルプを出力します。

### /mcc status
このノードと Orchestrator との接続状況を表示します。
(restart にはWebSocketサーバーとの接続が切れた回数を表示します。他の表示項目は例の通りです。)

出力例:
```
=== MCConduct Node Status ===
Node:
  id     : 65f0a1b2c3d4e5f600000001
  name   : shigen
  kind   : paper
  labels : pod_name=mcserver-shigen, env=prod
Orchestrator:
  uri    : ws://mcc.dan5.red
  state  : connected (since 2026-05-12 10:23:45)
  restart: 0
Plugin:
  version: 0.1.0
  uptime : 1h 23m
```

### /mcc reload
Configを取得しなおし、新しいConfigで `node_up` Notification (後述) を送信します。

### /mcc shutdown
Orchestrator に対して手動シャットダウンを要求します。

```json
--> {
  "jsonrpc": "2.0",
  "id": "req-20",
  "method": "request_manual_shutdown"
}
```

**受理された場合**
「シャットダウン要求を受理しました」というメッセージを返します。

```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-20",
  "result": {}
}
```

**既にシャットダウン中の場合**
「既にシャットダウン中です」というメッセージを返します。

```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-20",
  "error": {
    "code": -32010,
    "message": "shutdown already in progress"
  }
}
```

---

## Event

### `command_dispatch`
*実装対象: Paperプラグイン, Velocityプラグイン*

受け取ったコマンドを**コンソール権限 (ConsoleCommandSender 相当)** で実行します。
コマンド文字列は先頭の `/` を付けずに送られます。

```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-10",
  "method": "command_dispatch",
  "params": {
    "command": "give @a minecraft:diamond 64"
  }
}
```


### `shutdown`
*実装対象: Paperプラグイン, Velocityプラグイン*

Orchestrator からノードに対してシャットダウンを指示します。

`params.grace` の有無で挙動が変わります。

- **`grace` が `null` または省略された場合**: 即時シャットダウン。事前警告やプレイヤーの kick は行わず、すぐにサーバープロセスを停止します。
- **`grace` が指定されている場合**: `grace.period_ms` の間プレイヤーへ告知を行い、その後シャットダウンします。

```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-12",
  "method": "shutdown",
  "params": {
    "grace": {
      "period_ms": 60000,
      "reason": "定期メンテナンスのため、サーバーを{}秒後にシャットダウンします……"
    },
  }
}
```

### `acl`
**対象: Paperプラグイン, Velocityプラグイン**

Orchestrator からノードに対して、どんなプレイヤーがノードに入れるかを指定します。
**逆に、`acl` Eventを受信するまでは、どんなプレイヤーもノードに入れてはいけません。**
OnPlayerJoinのようなイベントを拾って、`message`の値をメッセージとして返却してJoinを却下します。

`params.acl.whitelist`によって、どのプレイヤーがノードに入れるかが変わります。

- **`whitelist` が `null` または省略された場合**: 全てのプレイヤーがノードに入ることができます。
- **`whitelist` が `[]` の場合**: どのプレイヤーもノードに入ることはできません。
- **`whitelist` が プレイヤー名の配列の場合**: 指定されたプレイヤーのみがノードに入ること。

`params.grace` の有無で挙動が変わります。

- **`grace` が `null` または省略された場合**: 即時にアクセス制限が変更されます。
- **`grace` が指定されている場合**: `grace.period_ms` の間プレイヤーへ告知を行い、その後アクセス制限が変更されます。


```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-13",
  "method": "acl",
  "params": {
    "grace": {
      "period_ms": 60000,
      "reason": "定期メンテナンスのため、サーバーを{}秒後に封鎖します……"
    },
    "acl": {
      whitelist: [
        "AsPulse"
      ]
    },
    "message": "定期メンテナンスのため、サーバーを封鎖しています。"
  }
}
```

**`grace` ありの場合のプラグイン動作**

1. **ActionBar**: `grace.reason` を**1秒間隔**で更新表示します (`{}` を残り秒数に置換)。
2. **チャット欄**: 以下のタイミングで `grace.reason` (置換後) をチャット欄に表示し、同時に音を鳴らします。
    - 初回 (grace 受信直後)
    - 残り 60秒 / 30秒 / 10秒 / 5秒 / 4秒 / 3秒 / 2秒 / 1秒
    - (`grace.period_ms` が短く該当タイミングを通り過ぎている場合はそのタイミングはスキップ)
3. 残り時間が 0 になったら、**新ACLにて入れなくなっているプレイヤーを** `grace.reason` (置換後) で kick し、設定を変更します。
4. kick のペースは "サーバー閉鎖" と同様、1秒に3人を超えないようにします。


### `command_completion`
*実装対象: Paperプラグイン, Velocityプラグイン*

入力中のコマンドに対する補完候補を返します。
**コンソール権限 (ConsoleCommandSender 相当)** での補完結果を返します。
`command` には先頭の `/` を付けずに、カーソル位置までの文字列を送られます。

```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-11",
  "method": "command_completion",
  "params": {
    "command": "give @a diamo"
  }
}

--> {
  "jsonrpc": "2.0",
  "id": "req-11",
  "result": {
    "completions": [
      "minecraft:diamond",
      "minecraft:diamond_axe",
      "minecraft:diamond_block",
      "minecraft:diamond_boots",
      "minecraft:diamond_chestplate",
      "minecraft:diamond_helmet",
      "minecraft:diamond_hoe",
      "minecraft:diamond_horse_armor",
      "minecraft:diamond_leggings",
      "minecraft:diamond_ore",
      "minecraft:diamond_pickaxe",
      "minecraft:diamond_shovel",
      "minecraft:diamond_sword"
    ]
  }
}
```

---

## Notification

### `node_up`
*実装対象: Paperプラグイン, Velocityプラグイン*

ノードが起動していることを告知します。
`params` には config の `node.name` と `node.labels` を載せて送ります。

```json
--> {
  "jsonrpc": "2.0",
  "method": "node_up",
  "params": {
    "name": "shigen",
    "labels": {
      "pod_name": "mcserver-shigen",
      "env": "prod"
    }
  }
}
```

`labels` が空の場合は `{}` を送ります (省略しない)。


### `log`
*実装対象: Paperプラグイン, Velocityプラグイン*
ログが発生した際に送信します。

```json
--> {
  "jsonrpc": "2.0",
  "method": "log",
  "params": {
    "level": "info",
    "timestamp": "2026-05-12T10:23:45.123Z",
    "message": "[21:38:46] [Server thread/INFO]: AsPulse issued server command: /gwarp lobby",
  }
}
```

### `ready`
*実装対象: Paperプラグイン, Velocityプラグイン*
サーバーのスタートアップが完了した際に送信します。

```json
--> {
  "jsonrpc": "2.0",
  "method": "ready",
}
```
---

## WebSocketの接続について
*実装対象: Paperプラグイン, Velocityプラグイン*


### WebSocket接続時の手順
**1. configの`node.id`が空の場合のみ: `node_register`**
新規ノードとして登録し、払い出された `id` を受け取ります。
プラグインは受け取った `id` を config の `node.id` に書き戻します。

`params.kind` には自身のノード種別 (`paper` / `velocity` 等) を指定します。

```json
--> {
  "jsonrpc": "2.0",
  "id": "req-1",
  "method": "node_register",
  "params": {
    "kind": "paper" // Paperプラグインは`paper`, Velocityプラグインは`velocity`
  }
}

<-- {
  "jsonrpc": "2.0",
  "id": "req-1",
  "result": {
    "id": "65f0a1b2c3d4e5f600000001"
  }
}
```

**2. `node_attach` を送信します**

```json
--> {
  "jsonrpc": "2.0",
  "id": "req-2",
  "method": "node_attach",
  "params": {
    "id": "65f0a1b2c3d4e5f600000001"
  }
}

<-- {
  "jsonrpc": "2.0",
  "id": "req-2",
  "result": {
    "id": "65f0a1b2c3d4e5f600000001"
  }
}
```

**3. `node_up` Notificationを送信します**

**エラーハンドリング**
`node_attach` で「該当 `id` が存在しない」エラーが返ってきた場合:
```json
<-- {
  "jsonrpc": "2.0",
  "id": "req-2",
  "error": {
    "code": -32001,
    "message": "node not found",
  }
}
```
 → "サーバー閉鎖" (後述) を直ちに実行します。

### WebSocketとの通信に失敗した場合

1. 通信のエラーは確実にコンソールに出力してください。
2. Exponential Backoffを実施します。
3. 再接続が成功すれば、restartカウントを増やして(/mcc statusで出力されるもの)、"WebSocket接続時の手順"を実行します。
4. **5回以内に再接続が成功しない場合、"サーバー閉鎖" (後述) を実行します。**
5. その後もExponential Backoffによって再接続を試行しつづけ、再接続と "WebSocket接続時の手順" が正常に終了すれば、サーバー閉鎖を解除します。
6. Exponential Backoffの再接続間隔は最大で1分にして、そこからは1分ずつ再接続してください。

---

## サーバー閉鎖
Orchestratorとの通信が取れないときや不整合が起きたとき、「サーバー閉鎖」フラグをたてます。

- 「サーバーが不安定なため、サーバーを一時的に停止します」という文章を、ActionBarとチャット欄に音とともに分かりやすいように警告します。
- 10秒後に:
    - **`mcc.bypass_closure`権限を持った人と、OP以外** 誰も入れないようにします。 (OnPlayerJoinみたいなイベントで「サーバーが不安定なため、サーバーを一時的に停止しています」というメッセージで拒否してください)
    - 全プレイヤーを、「サーバーが不安定なため、サーバーを一時的に停止しています」というメッセージで。kickします。このとき、負荷がかかりすぎないように、1秒に3人を越えないペースでkickしてください。

