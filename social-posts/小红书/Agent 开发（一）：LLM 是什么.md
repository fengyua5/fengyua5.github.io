LLM 的本质只有一句话：猜下一个 token 🤖

接受这句话之后，我对大模型的期待才落地。

1️⃣ 它其实就是一个函数

输入一段 token，输出词表上的概率分布，挑一个吐出来，再拼回输入，重复。对话、翻译、写代码、推理，全是这一个动作的涌现。

2️⃣ 一次推理里发生了什么

tokenizer 切词 → embedding 查表 → N 层 Transformer（attention 从上下文取信息，FFN 存知识）→ LM head 投影回词表 → 采样。

prefill 决定首字延迟，decode 决定出字速度，输出比输入贵 3~5 倍；KV cache 8K 上下文约 1GB 显存，上下文不是免费的。

3️⃣ 幻觉不是 bug，是目标函数的必然

交叉熵只奖励「像」，不奖励「真」。再加上长尾知识被压成模糊统计、自回归会把小错滚成大雪球、RLHF 又奖励了「自信」，它就只能用陈述句说出一个猜测。

⚠️ 所以降温度只能减少发散，消不掉幻觉。

4️⃣ 光靠 prompt 压不住幻觉

解法是三层：

不让它猜：上下文、工具、schema

测出它多确定：logprob、多次采样一致性、验证器

把分数变成动作：校准 + 阈值 + 弃权转人工

logprob 只能说明它犹豫不犹豫；验证器最强，给的是布尔值不是概率。

✨ 阈值不是拍脑袋定的：错误代价是弃权的 33 倍时，你得做到 97% 正确才敢自动放行。阈值是业务问题，不是模型问题。

5️⃣ 协议其实只干三件事

把历史编码成 messages 数组、看 finish_reason、决定要不要再来一轮。Agent Loop 就这三步在循环。

6️⃣ OpenAI 和 Anthropic 到底差在哪

system 是 messages 里的一条还是顶层参数、工具参数是 JSON 字符串还是对象、角色必须交替、max_tokens 必填、stop_reason 枚举完全不同。写一层 adapter 收敛，别在业务代码里到处 if。

一句话总结：它只负责「像」，负责「真」的永远是你的工程 ✅

原文：https://github.com/fengyua5/fengyua5.github.io

#AI编程 #Agent开发 #LLM #大模型 #OpenAI #Claude #程序员
