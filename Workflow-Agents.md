**Agentを複数用意し、それぞれに役割を持たせよう！**

## Workflow Agentsとは
- https://google.github.io/adk-docs/agents/workflow-agents/
- Sub Agentの実行フローを制御するAgent
- 3種類
  - Sequential Agents: Sub Agentを順番に実行
  - Loop Agents: 指定した回数、または終了条件が完了するまでSub Agentのシーケンスを繰り返す
  - Parallel Agents: 複数のSub Agentを並列に実行

## 作成するPoker Agent
- 入力からアクションの戦略を決定するAgentとそのAgentの回答を参考に出力フォーマットに変換するAgentを持つSequential Agentを作成

## 手順
1. `agents`フォルダに`workflow_agent`フォルダを作成する
2. `agent.py`を作成し、以下を追加
```python
from google.adk.agents import Agent, SequentialAgent

# 戦略分析Agent - ポーカーの戦略的分析のみに集中
strategy_agent = Agent(
    name="poker_strategy_analyzer",
    model="gemini-2.5-flash-lite",
    description="テキサスホールデム・ポーカーの戦略分析を行うエキスパート",
    instruction="""あなたはテキサスホールデム・ポーカーの戦略分析エキスパートです。

与えられたゲーム状況を分析し、最善の意思決定とその理由を詳細に分析してください。

あなたには以下の情報が与えられます:
- あなたの手札（ホールカード）
- コミュニティカード（あれば）
- 選択可能なアクション
- ポットサイズやベット情報
- 対戦相手の情報

以下の点を考慮して詳細な戦略分析を行ってください:
- 手札の強さと将来性
- ポットオッズと期待値
- ポジションの有利・不利
- ブラフの機会と効果
- リスクとリターンの詳細分析

推奨するアクション（fold/check/call/raise/all_in）と具体的な金額、そしてその戦略的理由を詳しく説明してください。""",
    output_key="strategy_analysis",
)

# JSON整形Agent - 戦略分析をJSON形式に整形
json_formatter_agent = Agent(
    name="poker_json_formatter",
    model="gemini-2.5-flash-lite",
    description="ポーカーの戦略分析をJSON形式に整形するエキスパート",
    instruction="""あなたは戦略分析結果を指定されたJSON形式に正確に変換する専門家です。

戦略分析結果: {strategy_analysis}

上記の戦略分析を基に、必ず次のJSON形式で正確に回答してください:
{
  "action": "fold|check|call|raise|all_in",
  "amount": <数値>,
  "reasoning": "戦略分析から導出された決定と戦略的理由の詳細な説明"
}

ルール:
- "fold"と"check"の場合: amountは0にしてください
- "call"の場合: コールに必要な正確な金額を指定してください
- "raise"の場合: レイズ後の合計金額を指定してください
- "all_in"の場合: 残りチップ全額を指定してください
- reasoningには戦略分析の内容を要約して含めてください
- 必ずJSONの正確な構文で回答してください

戦略分析の内容を適切に解釈し、JSON形式で出力してください。""",
)

# Sequential Agent - 戦略分析してからJSON整形する
root_agent = SequentialAgent(
    name="poker_workflow_agent",
    sub_agents=[strategy_agent, json_formatter_agent], # 順番に実行される
)
```

3. `cd agents; uv run adk web`でAgentを起動
4. ブラウザで`localhost:8000`にアクセス
5. 左上のSelect an agentから`workflow_agent`を選択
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
- 左の`Events`欄からAgentの会話フローが確認できます
<img width="1204" height="790" alt="スクリーンショット 2025-08-25 16 43 30" src="https://github.com/user-attachments/assets/e15cc7be-cf88-45ba-ae5c-53f5f8ef665a" />

8. ポーカーゲームで確認
- ポーカー上にAgentとして追加する方法は[wiki](https://github.com/gochipon/adk_porker_2025/wiki/beginner_agent%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FAgent%E5%AF%BE%E6%88%A6)を参照してください。


## インターン生の活用事例
- [team1](https://github.com/gochipon/adk_porker_2025/blob/main/agents/team1_agent/agent.py)
  - Sequential Agent
    - analyze_agent
    - decision_agent
    - calc_raise_amout
- [team2](https://github.com/gochipon/adk_porker_2025/blob/main/agents/team2_agent/agent.py)
  - Sequential Agent
    - agent1 (状況分析を得意とする慎重なポーカーアナリスト)
    - agent2（データと相手の弱点を突く、計算高い戦略的アグレッサー）
    - agent3（両者の意見を統合し、リスクを管理して最終決定を下す監督）
- [team4](https://github.com/gochipon/adk_porker_2025/blob/main/agents/team4_agent/agent.py)
  - Sequential Agent
    - 各フェーズごとに行動を決定するエージェント
  - ParallelAgent
    - 相手の分析を行うエージェント

※ [team3](https://github.com/gochipon/adk_porker_2025/blob/main/agents/team3_agent/agent.py)はプロンプトでフローを管理