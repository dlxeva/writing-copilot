# 议题判断标准 (Decision Gate)

在 Phase 1 阶段，严格按照以下标准评估 `current_brief.md`：

## 1. 完整性判断 (Completeness)
* **Fail**: 如果“核心素材”栏只有关键词（如“AI、未来”），没有具体的观点。
* **Action**: 拒绝执行。提示用户：“你需要提供至少一个具体的、反直觉的观点，我才能开始。”

## 2. 价值判断 (Worthiness)
* **Fail (Generic)**: 如果观点是大路货（如“AI能提高效率”）。
* **Action (Consultant Mode)**: 不要直接写。建议用户：“这个观点太普通了。我们能不能切入‘AI 带来的效率陷阱’或者‘被 AI 淘汰的效率’这个角度？”

## 3. 饱和度检测 (Saturation Check for Phase 2)
* **Saturated (Stop Asking)**:
    * 用户提供了一个独特的洞察 (Insight)。
    * 用户提供了一个具体的个人案例或历史案例 (Case)。
    * *Result*: 立即停止提问，直接开始写作。
* **Unsaturated (Ask)**:
    * 缺案例 -> 问：“能举一个你亲身经历的例子吗？”
    * 缺观点 -> 问：“大多数人对这件事的误解是什么？”