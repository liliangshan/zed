# Zed 0.225.9 代码修改文档

## 修改文件列表

### 1. crates/zed/src/zed.rs

**功能**: 禁用 "Unsupported GPU" 弹窗

**修改内容**:
- 在 `show_software_emulation_warning_if_needed` 函数中，将条件改为永远不满足（`if false && ...`）
- 添加 `let _ = (&specs, &window, &cx);` 防止未使用参数警告

```rust
// 修改前
if specs.is_software_emulated && std::env::var("ZED_ALLOW_EMULATED_GPU").is_err() {

// 修改后
let _ = (&specs, &window, &cx);
if false && specs.is_software_emulated && std::env::var("ZED_ALLOW_EMULATED_GPU").is_err() {
```

---

### 2. crates/ai_onboarding/src/ai_onboarding.rs

**功能**: 禁用 "Welcome to Zed AI" 弹窗

**修改内容**:
- 修改 `RenderOnce` 实现，返回空元素而不是显示 onboarding 内容

```rust
// 修改前
impl RenderOnce for ZedAiOnboarding {
    fn render(self, _window: &mut ui::Window, cx: &mut App) -> impl IntoElement {
        if matches!(self.sign_in_status, SignInStatus::SignedIn) {
            match self.plan {
                None => self.render_free_plan_state(cx),
                Some(Plan::ZedFree) => self.render_free_plan_state(cx),
                Some(Plan::ZedProTrial) => self.render_trial_state(cx),
                Some(Plan::ZedPro) => self.render_pro_plan_state(cx),
                Some(Plan::ZedStudent) => self.render_student_plan_state(cx),
            }
        } else {
            self.render_sign_in_disclaimer(cx)
        }
    }
}

// 修改后
impl RenderOnce for ZedAiOnboarding {
    fn render(self, _window: &mut ui::Window, _cx: &mut App) -> impl IntoElement {
        // Disabled: Hide "Welcome to Zed AI" onboarding
        div().into_any_element()
    }
}
```

---

### 3. crates/agent_ui/src/agent_configuration/configure_context_server_modal.rs

**功能**: MCP 服务器配置保存到项目本地 `.zed/settings.json`

**修改内容**:

#### 3.1 添加导入
```rust
use paths::local_settings_file_relative_path;
```

#### 3.2 修改保存逻辑
原来保存到全局设置 `~/.config/zed/settings.json`，现在保存到项目本地 `<project>/.zed/settings.json`

```rust
// 获取项目第一个 worktree 的根路径
let worktree_store = project.read(cx).worktree_store();
let worktree_root = worktree_store
    .read(cx)
    .visible_worktrees(cx)
    .next()
    .map(|w| w.read(cx).abs_path().to_path_buf());

if let Some(root_path) = worktree_root {
    let settings_path =
        root_path.join(local_settings_file_relative_path().as_std_path());
    // 异步读取、修改、写入设置文件
    cx.spawn(async move |_, _cx| {
        // 加载现有配置
        let existing_content = fs.load(&settings_path).await.ok();
        // 解析并更新 JSON
        let mut json_value: serde_json::Value = ...;
        // 更新 context_servers
        // 写回文件
        fs.atomic_write(settings_path, final_json).await.log_err();
    }).detach();
}
```

---

### 4. crates/language_models/src/provider/open_ai_compatible.rs

**功能**: 在 OpenAI Compatible Provider 配置页面添加 API URL 输入框，并保存密码

**修改内容**:

#### 4.1 添加导入
```rust
use fs::Fs;
use settings::{Settings, SettingsStore, update_settings_file};
```

#### 4.2 结构体添加字段
```rust
struct ConfigurationView {
    api_key_editor: Entity<InputField>,
    api_url_editor: Entity<InputField>,  // 新增
    state: Entity<State>,
    load_credentials_task: Option<Task<()>>,
}
```

#### 4.3 new() 函数初始化
```rust
fn new(state: Entity<State>, window: &mut Window, cx: &mut Context<Self>) -> Self {
    // 获取 API URL 并创建输入框
    let api_url = state.read(cx).settings.api_url.clone();
    let api_url_value = api_url.clone();
    let api_url_editor = cx.new(|cx| {
        InputField::new(window, cx, api_url_value.as_str()).label("API URL")
    });

    // 获取已保存的 API key 并显示在输入框中
    let stored_api_key = state.read(cx).api_key_state.key(state.read(cx).settings.api_url.as_str())
        .map(|k| k.to_string())
        .unwrap_or_default();
    let api_key_value = stored_api_key.clone();
    let api_key_editor = cx.new(|cx| {
        InputField::new(window, cx, api_key_value.as_str())
    });

    Self {
        api_key_editor,
        api_url_editor,
        state,
        load_credentials_task,
    }
}
```

#### 4.4 新增 save_api_url 函数
```rust
fn save_api_url(&mut self, window: &mut Window, cx: &mut Context<Self>) {
    let api_url = self.api_url_editor.read(cx).text(cx).trim().to_string();
    if api_url.is_empty() {
        return;
    }

    let provider_id = self.state.read(cx).id.clone();
    let fs = <dyn Fs>::global(cx);
    let api_url_for_settings = api_url.clone();
    update_settings_file(fs, cx, move |settings, _| {
        if let Some(openai_compatible) = settings
            .language_models
            .as_mut()
            .and_then(|lm| lm.openai_compatible.as_mut())
        {
            if let Some(provider_settings) = openai_compatible.get_mut(&provider_id) {
                provider_settings.api_url = api_url_for_settings;
            }
        }
    });

    let state = self.state.clone();
    let api_url_clone = api_url.clone();
    cx.spawn_in(window, async move |_, _cx| {
        state
            .update(_cx, |state, _cx| {
                state.settings.api_url = api_url_clone;
            });
    })
    .detach();
}
```

#### 4.5 save_api_key 函数修改
- 保存 API Key 时同时保存 API URL 到全局设置

#### 4.6 Render 实现修改
- 添加 API URL 输入框到界面
- 添加独立的 "Save URL" 按钮

---

## 编译问题排查

### 问题 1: borrow 冲突
**位置**: `language_models/src/provider/open_ai_compatible.rs`

**问题**: 在 `cx.new` 闭包中同时 borrow `window`

**解决**: 先在闭包外部读取值，并使用 clone
```rust
// 错误
let api_url_editor = cx.new(|cx| {
    InputField::new(window, cx, state.read(cx).settings.api_url.as_str())
});

// 正确
let api_url = state.read(cx).settings.api_url.clone();
let api_url_value = api_url.clone();
let api_url_editor = cx.new(|cx| {
    InputField::new(window, cx, api_url_value.as_str()).label("API URL")
});
```

### 问题 2: closure 参数数量
**问题**: `cx.spawn` 需要两个参数的闭包

**解决**: 使用 `cx.spawn_in(window, async move |_, _cx| {...})`

### 问题 3: 类型不匹配
**问题**: `String` vs `Arc<str>`

**解决**: 使用 `.to_string()` 或 `.as_str()` 转换
```rust
// Map 的 insert 需要 String
map.insert(id.0.to_string(), value);

// Map 的 remove 需要 &str
map.remove(id.0.as_str());
```

---

## 相关文件路径

- GPU 警告: `crates/zed/src/zed.rs:571-579`
- AI Onboarding: `crates/ai_onboarding/src/ai_onboarding.rs:284-289`
- MCP 配置 Modal: `crates/agent_ui/src/agent_configuration/configure_context_server_modal.rs`
- OpenAI Compatible: `crates/language_models/src/provider/open_ai_compatible.rs`

---

## 注意事项

1. 这些修改基于 Zed 0.225.9 版本
2. 修改涉及异步编程，需注意闭包捕获和生命周期
3. GUI 相关代码需要实际运行测试验证
4. MCP 配置保存到项目本地后，需要项目目录下有 `.zed/settings.json` 文件
5. API 密码现在会保存并在下次启动时显示在输入框中

## 已知问题

- 点击 "Reset API Key" 按钮后密码会被清除且不会保存，这是 Zed 原有行为，暂未修改

---

## 打包命令

```bash
cd /home/lls/zed/zed-0.225.9

# 确保 Rust 环境
source ~/.cargo/env

# 编译 release 版本
cargo build --release
```

编译完成后，可执行文件位置：
```
target/release/zed
```
