# Foreign Exchange
外汇

API典型功能包括：
- 获取实时汇率（如 USD/HKD）
- 创建 FX 报价（Quote）
- 执行兑换交易（Spot 或 Forward）
- 返回交易结果和确认信息

# Forward 远期合约
- 和Future的不同
  - 它一般是OTC，而不是在交易所标准化的，因此有对手方违约风险
  - 到期一次性结算，而非每日结算（Mark-To-Market）
  - 通常不需要保证金（初始和维持）
