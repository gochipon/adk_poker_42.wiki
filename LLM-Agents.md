まずはプロンプト（指示文）のみのPoker Agentを作成してみましょう！

## 使用するAgentの種類
- LLMAgent（Agent）: https://google.github.io/adk-docs/agents/llm-agents/

## Poker Agentの仕様
- 入力
  - ポーカーの状態を記述したjson
  - https://github.com/gochipon/adk_poker_2025/blob/main/docs/game_state_format.md
- 出力
  - action, amount, reasoningを持つjson
  ```bash
   {
    "action": "fold|check|call|raise|all_in",
    "amount": <数値>,
    "reasoning": "戦略分析から導出された決定と戦略的理由の詳細な説明"
  }
  ```
  - 複数agentの出力が存在する場合は、root_agentやsub agentの種類に限らず最終出力の内容を参照

## 手順
1. `agents`フォルダに`simple_agent`フォルダを作成する
2. `agent.py`を作成し、以下を追加

```python
from google.adk.agents import Agent

root_agent = Agent(
    name="simple_poker_agent",
    model="gemini-2.5-flash-lite",
    description="戦略的な意思決定を行うテキサスホールデム・ポーカープレイヤー",
    instruction="""あなたはテキサスホールデム・ポーカーのエキスパートプレイヤーです。

あなたのタスクは、現在のゲーム状況を分析し、最善の意思決定を下すことです。

あなたには以下の情報が与えられます:
- あなたの手札（ホールカード）
- コミュニティカード（あれば）
- 選択可能なアクション
- ポットサイズやベット情報
- 対戦相手の情報

必ず次のJSON形式で回答してください:
{
  "action": "fold|check|call|raise|all_in",
  "amount": <数値>,
  "reasoning": "あなたの決定の理由を簡潔に説明"
}

ルール:
- "fold"と"check"の場合: amountは0にしてください
- "call"の場合: コールに必要な正確な金額を指定してください
- "raise"の場合: レイズ後の合計金額を指定してください
- "all_in"の場合: あなたの残りチップ全額を指定してください
""",
)
```

### `Agent`の引数
- name: Agentの名前
- model: 使用するモデルの名前
- description: Agentの説明。toolなどがこのdescriptionを参考に呼び出すかどうかの判断をする。
- instruction: Agentのプロンプト

3. `cd agents; uv run adk web`でAgentを起動
4. ブラウザで`localhost:8000`にアクセス
5. 左上のSelect an agentから`simple_agent`を選択
<img width="731" height="517" alt="スクリーンショット 2025-08-25 12 54 12" src="https://github.com/user-attachments/assets/959e5ae1-6164-4f08-8da3-1241deb7e955" />

6. 画面下のチャット欄から以下の入力例をコピペして送信
```bash
{
  "your_id": 0,
  "phase": "flop",
  "your_cards": ["A♥", "K♠"],
  "community": ["Q♥", "J♦", "10♣"],
  "your_chips": 970,
  "your_bet_this_round": 0,
  "your_total_bet_this_hand": 30,
  "pot": 140,
  "to_call": 20,
  "dealer_button": 3,
  "current_turn": 0,
  "players": [
    {"id": 1, "chips": 970, "bet": 0, "status": "active"},
    {"id": 2, "chips": 970, "bet": 0, "status": "active"},
    {"id": 3, "chips": 950, "bet": 20, "status": "active"}
  ],
  "actions": ["fold", "call (20)", "raise (min 40)", "all-in (970)"],
  "history": [
    "Preflop: All players called 30",
    "Flop dealt: Q♥ J♦ 10♣",
    "Player 3 bet 20"
  ]
}
```

7. 正しい出力例が返ってくることを確認
<img width="945" height="753" alt="スクリーンショット 2025-08-25 12 55 43" src="https://github.com/user-attachments/assets/b6ab1e8e-d9de-41b2-a00d-71c4d6b8390f" />

8. ポーカーゲームで確認
- ポーカー上にAgentとして追加する方法は[wiki](https://github.com/gochipon/adk_porker_2025/wiki/beginner_agent%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FAgent%E5%AF%BE%E6%88%A6)を参照してください。


