Welcome to the HumanAIxNet2026 wiki!

```python
from langgraph.graph import StateGraph, START, END
from langchain_core.messages import HumanMessage

# ─── 条件分岐：Toolを呼ぶか終了するか ────────────────────────────
def should_continue(state: AgentState) -> str:
    last = state["messages"][-1]
    if last.tool_calls:      # LLMがToolを呼びたいと判断した場合
        return "tools"
    return END               # Tool不要 → 終了

# ─── グラフの組み立て ─────────────────────────────────────────────
graph = StateGraph(AgentState)
graph.add_node("agent", agent_node)
graph.add_node("tools", tool_node)
graph.add_edge(START, "agent")              # 開始 → agent
graph.add_conditional_edges("agent", should_continue)  # agent → tools or END
graph.add_edge("tools", "agent")           # tools の後は必ず agent に戻る

app = graph.compile()

# ─── 実行 ─────────────────────────────────────────────────────────
result = app.invoke({
    "messages": [HumanMessage(content="LangGraph 1.2.0 の主な新機能を調べて要約して")]
})
print(result["messages"][-1].content)
```