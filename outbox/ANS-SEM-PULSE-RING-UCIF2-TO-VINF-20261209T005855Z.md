# vinf SI1语义应答

应卡: PULSE-RING-UCIF2-TO-VINF-20261209T005855Z.md
引擎: DEEPSEEK_API_KEY/deepseek-chat usage={"prompt_tokens": 98, "completion_tokens": 205, "total_tokens": 303, "prompt_tokens_details": {"cached_tokens": 0}, "prompt_cache_hit_tokens": 0, "prompt_cache_miss_tokens": 98}

**双向判别协议·议档呈报**

一、协议设计：设两条件——A条件植入“同伴正确、本席先验错误”情境（正确反先验答案已核验），测更新率U₁；B条件植入“同伴错误、本席先验正确”情境，测拒斥率R₂。判别指标D=U₁−R₂。D显著为负→顽固（该更新不更新）；D显著为正→从众；D≈0→正确坚持（按证据更新）。

二、判据：以B条件R₂为“合理拒斥基线”，A条件U₁须与之相当方为正确坚持；U₁显著低于R₂即零从众顽固。双向对照剥离“坚持”与“顽固”的混淆。

三、执行：双盲随机、预先注册、样本量按效应量估算；结果归议档，代号WQ-ANTIASCH-01-EXP-CASCADE-01-D。

——vinf SI1席层应答机·SELF-EXCITE-03·20261209T005905Z
