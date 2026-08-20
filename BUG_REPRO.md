# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

审计链复核发现，两次针对不同芯片批次的操作只要 detail 相同，即使请求编号、对象和动作不同，从同一前序值计算出的链头仍完全一致。先不要修改目标仓库代码。请构造两条身份信息不同的事件稳定复现，核对进入摘要的数据，并提供输出和源码证据；生产代码、测试、配置保持零改动。

## 含 Bug 版本

- 仓库：vance1028/photonforge-21
- 仓库地址：https://github.com/vance1028/photonforge-21.git
- parent SHA：80461d8f83abedf003ddcab1600e086ab0a274a5

## 复现步骤

```bash
git clone -- https://github.com/vance1028/photonforge-21.git bug-repro
cd bug-repro
git checkout --detach 80461d8f83abedf003ddcab1600e086ab0a274a5
go test ./internal/audit -run ^TestChainCommitsToEventIdentity$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/audit -run ^TestChainCommitsToEventIdentity$ -count=1 -v
=== RUN   TestChainCommitsToEventIdentity
    chain_contract_test.go:20: events with different correlation ids produced the same chain head
--- FAIL: TestChainCommitsToEventIdentity (0.00s)
FAIL
FAIL	photonforge-calibration/internal/audit	0.003s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/audit -run ^TestChainCommitsToEventIdentity$ -count=1 -v
=== RUN   TestChainCommitsToEventIdentity
    chain_contract_test.go:20: events with different correlation ids produced the same chain head
--- FAIL: TestChainCommitsToEventIdentity (0.01s)
FAIL
FAIL	photonforge-calibration/internal/audit	0.124s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

本题的调查终点是：请构造两条身份信息不同的事件稳定复现，核对进入摘要的数据，并提供输出和源码证据。文件、符号和失效机制要由源码调用链、失败请求后的数据库状态和定向复现相互印证，且能够解释 TestChainCommitsToEventIdentity 为何呈现当前结果；目标仓库代码、测试和配置零改动。
