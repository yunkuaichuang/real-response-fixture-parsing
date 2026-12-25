# Real Response Fixture Parsing

Test parsers against captured real responses instead of hand-written mocks: capture one real response per endpoint, build the fixture from it, and test offline.

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

An API returns human-readable text on error instead of JSON. Capture that real error body as a fixture and add a parser test for the non-JSON shape before shipping.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/real-response-fixture-parsing.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Real Response Fixture Parsing（中文说明）

用捕获的真实响应而非手写 mock 测试解析器：每个端点先抓一份真实响应，由它生成 fixture，再离线测试。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

某 API 出错时返回纯文本而非 JSON。把这份真实错误响应存为 fixture，上线前为非 JSON 形态补一条解析器测试。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/real-response-fixture-parsing.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=real-response-fixture-parsing).
