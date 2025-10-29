## beginner_agentの立ち上げ手順
- 作成したAgentをADK公式の[api_server](https://google.github.io/adk-docs/get-started/testing/)でローカルホストに公開します。

```bash
cd agents
uv run adk api_server
```

## ADK Pokerを起動（GUI版）
### 1. ゲーム画面とviewer画面の起動

新しくterminalを起動して、以下のコマンドを実行します
```bash
uv run main.py --with-viewer
```

二つの画面が表示されます。
port番号が8551がゲーム画面で、8552がviewer画面です。

### 2. Agentの接続テスト
画面下部にあるAgent接続テストの右にあるテストをクリックして、接続が成功することを確認してください。

<img width="801" height="162" alt="スクリーンショット 2025-08-22 14 22 54" src="https://github.com/user-attachments/assets/173a9301-5910-4208-bf8b-866bdc620c60" />

<img width="783" height="155" alt="スクリーンショット 2025-08-22 14 23 01" src="https://github.com/user-attachments/assets/4ba34c17-38a6-4c57-a56a-75626b541956" />

### 3. プレイヤー設定
画面上部にあるCPUプレイヤーの設定から`beginner_agent`を選択

<img width="792" height="189" alt="スクリーンショット 2025-08-22 14 23 18" src="https://github.com/user-attachments/assets/32eeb02e-5616-4ae0-85ba-ccb5607bbfd4" />

### 4. プレイ！
- ゲーム画面からアクションが選択できるようになります。

<img width="747" height="443" alt="スクリーンショット 2025-08-22 18 22 29" src="https://github.com/user-attachments/assets/4f14e04e-63b9-471a-b662-081fc022956a" />


***

- viewer画面からは全プレイヤーのカードとAgentの判断基準を確認することができます。

<img width="743" height="457" alt="スクリーンショット 2025-08-22 18 25 16" src="https://github.com/user-attachments/assets/72651567-5106-4a64-884b-55ad8cc516cc" />


***

- 各エージェントの全ての判断記述を確認する方法は二つあります。
1. 起動している`uv run adk api_server`のログを確認する
<img width="778" height="446" alt="スクリーンショット 2025-08-22 18 29 00" src="https://github.com/user-attachments/assets/12f261dc-c966-4ce0-b262-01e2b04bedea" />



2. `logs`フォルダに出力されるログファイルを確認する
<img width="737" height="418" alt="スクリーンショット 2025-08-22 18 36 59" src="https://github.com/user-attachments/assets/7769b314-9b0b-4a37-8172-69e696206850" />


## よくあるエラー
### No agents availableの場合

<img width="758" height="203" alt="スクリーンショット 2025-08-22 14 23 47" src="https://github.com/user-attachments/assets/afd37028-150f-44bf-8780-9391f8718883" />


Agentが正しく起動できていません。`uv run adk api_server`を実行する際は`adk_porker_42/agents`に移動していることを改めて確認してください。

